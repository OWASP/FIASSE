# An out-of-process dependency behind an adapter

[Section 4.5](../../docs/securable_framework.md#45-dependency-stewardship) of
the framework says this about dependencies a team calls instead of builds in:

> Out-of-process dependencies introduce functional drift, threatening
> Trustworthiness and Reliability. Address this through architectural isolation
> and abstraction.

This example applies that direction to one integration. A checkout service
calls a remote tax service. The tax service returns the tax amount, the tax
jurisdiction, and whether the item may be sold into the destination. The
integration is written twice. The first version reads the response wherever it
needs a value. The second puts the tax service behind an interface the checkout
owns, with one adapter that knows the provider's vocabulary.

The second version uses established patterns: ports and adapters (also called
an anti-corruption layer), a tolerant reader for the response, and fail closed
on an unusable answer.

## Security acceptance criteria

The first version is code a competent engineer writes when the expectations
below were never stated. Section 4.1.2 places that gap in the requirements
process. The second version is written against these criteria, and each test
in this file names the criterion it verifies.

1. **AC1.** The order subtotal is derived from the checkout's own catalog. A
   subtotal supplied by the tax service is not used.
2. **AC2.** Only the declared fields of a tax service response are used. Each
   is checked for type, format, and range before checkout logic reads it. A
   response that fails a check creates no order.
3. **AC3.** When the tax service gives no usable answer, no order is created.
   The caller can tell this outcome apart from a sale the tax service refused.
4. **AC4.** Every unusable answer produces a structured log event with the
   correlation ID, the provider, and the reason. The message returned to the
   caller contains no provider field names and no input values.
5. **AC5.** Replacing the tax provider changes one adapter and no checkout
   code.
6. **AC6.** The checkout checks its own inputs for type, format, and range
   before it computes with them or sends them to the tax service.

AC3 is a product decision. Refusing orders during a tax service outage costs
Availability to protect Integrity. A product owner could choose otherwise, for
example by holding the order until a quote arrives. The criterion records the
choice so the code does not make it by default.

## Ground rules

These match the [SSEM attribute examples](../code_attributes/ssem-attribute-examples.md):
Python 3.10 or later, standard library only, and money in integer cents. The
HTTP transport is reduced to a function that takes a request body and returns
the decoded JSON response. The three code blocks are one file and run in
order.

## Before

```python
from collections.abc import Callable

CATALOG_CENTS = {"SKU-1": 2475}


class SaleRefused(Exception):
    """The tax service does not permit this sale."""


class CoupledCheckout:
    def __init__(self, post: Callable[[dict], dict]) -> None:
        self._post = post

    def place_order(self, sku: str, quantity: int, destination: str) -> dict:
        quote = self._quote(sku, quantity, destination)
        if not quote.get("sale_permitted", True):
            raise SaleRefused(f"not sold into {destination}")
        order = dict(quote)
        order["sku"] = sku
        order["quantity"] = quantity
        order["total_cents"] = quote["line_subtotal_cents"] + quote["tax_cents"]
        return order

    def _quote(self, sku: str, quantity: int, destination: str) -> dict:
        request = {"sku": sku, "quantity": quantity,
                   "unit_price_cents": CATALOG_CENTS[sku], "to": destination}
        try:
            return self._post(request)
        except Exception:
            # Keep checkout moving while the tax service is unavailable.
            return {"line_subtotal_cents": CATALOG_CENTS[sku] * quantity,
                    "tax_jurisdiction": "UNKNOWN", "tax_cents": 0}

    def receipt_line(self, order: dict) -> str:
        return f"tax {order['tax_cents']} in {order['tax_jurisdiction']}"
```

What this version does:

- **The response becomes the order.** Every field the provider sends, now or
  later, is carried into the order record. The provider's field names are read
  in `place_order`, `_quote`, and `receipt_line`, so a provider rename or a
  provider replacement touches all three.
- **The subtotal comes from the provider.** The checkout owns the catalog
  price and sends it in the request. It then charges whatever subtotal comes
  back.
- **Nothing states which fields the checkout relies on.** A reviewer learns
  that only by reading every method that touches the order. No field is
  checked for type, format, or range. If the provider starts sending
  `sale_permitted` as the text `"false"`, the sale completes.
- **The outage fallback decides two things nobody specified.** Charging no tax
  during an outage may be a legitimate product decision. The fallback goes
  further. It completes the sale without a permission answer, because the
  missing field defaults to permitted, and it writes a jurisdiction of
  `UNKNOWN` to the order and the receipt.
- **Nothing is logged.** An outage, a changed response, and a normal sale look
  the same from outside.

## After

```python
import json
import logging
import re
from dataclasses import dataclass
from typing import Protocol

_log = logging.getLogger(__name__)

# Formats this checkout accepts, for example "US-WA" and "WA-KING".
DESTINATION = re.compile(r"[A-Z]{2}-[A-Z]{2}")
JURISDICTION = re.compile(r"[A-Z]{2}-[A-Z]{1,20}")
MAX_QUANTITY = 1000
# A plausibility ceiling on tax as a share of the taxable amount.
MAX_TAX_PERCENT = 25


def log_event(level: int, event: str, **context: object) -> None:
    """Emit one structured event. The logging record supplies the timestamp."""
    _log.log(level, json.dumps({"event": event, **context}, sort_keys=True))


class InvalidOrder(Exception):
    """The order request failed one of the checkout's own input checks."""


class QuoteUnavailable(Exception):
    """No usable tax quote was obtained. A later attempt may succeed."""


# --- The checkout's own types -------------------------------------------------

@dataclass(frozen=True)
class TaxRequest:
    sku: str
    quantity: int
    unit_price_cents: int
    destination: str
    correlation_id: str

    @property
    def taxable_cents(self) -> int:
        return self.unit_price_cents * self.quantity


@dataclass(frozen=True)
class TaxQuote:
    """A checked tax answer. An instance cannot exist in an invalid state."""
    taxable_cents: int
    tax_cents: int
    jurisdiction: str
    sale_permitted: bool

    def __post_init__(self) -> None:
        # Exact types: in Python a bool is also an int.
        if type(self.tax_cents) is not int or self.tax_cents < 0:
            raise ValueError("tax amount is not a non-negative integer")
        if self.tax_cents * 100 > self.taxable_cents * MAX_TAX_PERCENT:
            raise ValueError("tax amount exceeds the plausibility ceiling")
        if (type(self.jurisdiction) is not str
                or not JURISDICTION.fullmatch(self.jurisdiction)):
            raise ValueError("jurisdiction is not in the accepted format")
        if type(self.sale_permitted) is not bool:
            raise ValueError("sale permission is not a boolean")


@dataclass(frozen=True)
class Order:
    sku: str
    quantity: int
    subtotal_cents: int
    tax_cents: int
    jurisdiction: str
    total_cents: int


class TaxQuoter(Protocol):
    """The interface the checkout depends on. Each provider gets one adapter."""

    def quote(self, request: TaxRequest) -> TaxQuote:
        """Return a checked quote or raise QuoteUnavailable."""
        ...


# --- The adapter: the only code that knows this provider's vocabulary --------

class AcmeTaxAdapter:
    PROVIDER = "acme-tax"
    API_VERSION = "2024-06"
    # The response fields this system relies on, and the JSON type of each.
    RELIED_ON = {"tax_cents": int, "tax_jurisdiction": str, "sale_permitted": bool}

    def __init__(self, post: Callable[[dict], object]) -> None:
        self._post = post
        self._reported_fields: set[str] = set()

    def quote(self, request: TaxRequest) -> TaxQuote:
        body = {"api_version": self.API_VERSION, "sku": request.sku,
                "quantity": request.quantity,
                "unit_price_cents": request.unit_price_cents,
                "to": request.destination}
        try:
            payload = self._post(body)
        except OSError as exc:
            # Transport failures only: timeouts and connection errors. A
            # programming error is not an outage and is left to propagate.
            raise self._unusable(request, "no_answer", type(exc).__name__) from exc
        fields = self._declared_fields(request, payload)
        try:
            return TaxQuote(taxable_cents=request.taxable_cents,
                            tax_cents=fields["tax_cents"],
                            jurisdiction=fields["tax_jurisdiction"],
                            sale_permitted=fields["sale_permitted"])
        except ValueError as exc:
            raise self._unusable(request, "invalid_value", str(exc)) from exc

    def _declared_fields(self, request: TaxRequest, payload: object) -> dict:
        if type(payload) is not dict:
            raise self._unusable(request, "not_an_object", type(payload).__name__)
        for name, expected in self.RELIED_ON.items():
            if name not in payload:
                raise self._unusable(request, "field_missing", name)
            if type(payload[name]) is not expected:
                raise self._unusable(
                    request, "field_type",
                    f"{name} arrived as {type(payload[name]).__name__}")
        # Tolerant reader: fields outside RELIED_ON are not used. Each new
        # name is reported once, because a new field is a sign of drift.
        new = sorted(str(k) for k in payload
                     if k not in self.RELIED_ON and str(k) not in self._reported_fields)
        if new:
            self._reported_fields.update(new)
            log_event(logging.INFO, "tax_quote.undeclared_fields",
                      provider=self.PROVIDER, api_version=self.API_VERSION,
                      fields=new)
        return {name: payload[name] for name in self.RELIED_ON}

    def _unusable(self, request: TaxRequest, reason: str,
                  detail: str) -> QuoteUnavailable:
        # The detail names fields and types. It never includes a value the
        # provider sent.
        log_event(logging.WARNING, "tax_quote.unusable",
                  provider=self.PROVIDER, api_version=self.API_VERSION,
                  correlation_id=request.correlation_id, sku=request.sku,
                  destination=request.destination, reason=reason, detail=detail)
        return QuoteUnavailable("no usable tax quote")


# --- The checkout: no provider vocabulary below this line ---------------------

class BoundedCheckout:
    def __init__(self, tax: TaxQuoter) -> None:
        self._tax = tax

    def place_order(self, sku: str, quantity: int, destination: str,
                    *, correlation_id: str) -> Order:
        if type(sku) is not str or sku not in CATALOG_CENTS:
            raise InvalidOrder("sku is not in the catalog")
        if type(quantity) is not int or not 1 <= quantity <= MAX_QUANTITY:
            raise InvalidOrder(f"quantity must be a whole number from 1 to {MAX_QUANTITY}")
        if type(destination) is not str or not DESTINATION.fullmatch(destination):
            raise InvalidOrder("destination is not in the accepted format")
        request = TaxRequest(sku=sku, quantity=quantity,
                             unit_price_cents=CATALOG_CENTS[sku],
                             destination=destination,
                             correlation_id=correlation_id)
        quote = self._tax.quote(request)
        if not quote.sale_permitted:
            log_event(logging.INFO, "order.sale_refused",
                      correlation_id=correlation_id, sku=sku,
                      destination=destination)
            raise SaleRefused("this item is not sold into the destination")
        subtotal_cents = request.taxable_cents
        return Order(sku=sku, quantity=quantity,
                     subtotal_cents=subtotal_cents,
                     tax_cents=quote.tax_cents,
                     jurisdiction=quote.jurisdiction,
                     total_cents=subtotal_cents + quote.tax_cents)

    def receipt_line(self, order: Order) -> str:
        return f"tax {order.tax_cents} in {order.jurisdiction}"
```

What changed, and why:

- **Isolation and abstraction (Section 4.5).** `BoundedCheckout` depends on
  `TaxQuoter` and on its own types. `AcmeTaxAdapter` is the only code that
  names a provider field, in either direction. The provider calls the field
  `tax_jurisdiction` and the checkout calls it `jurisdiction`. The adapter
  maps one to the other.
- **The reliance is declared.** `RELIED_ON` and `API_VERSION` state what this
  system assumes about the provider. A reviewer reads one class to learn it.
  Without a standard-library-only rule, a schema library would hold the same
  declaration.
- **The response is parsed at the boundary (Sections 4.3 and 4.4.1.1).** A
  service-to-service call crosses a trust boundary, so the response is
  external input. The adapter checks structure and JSON type. `TaxQuote`
  checks format and range in its constructor, so every adapter gets the same
  checks and a `TaxQuote` is proof that they passed. The adapter refuses a
  wrong type and does not convert it. A boolean that starts arriving as text
  is a change in the provider's behavior, and the team should see it.
- **Fields outside the declaration are ignored and reported.** Section 4.4.1.1
  asks that the choice between log-only and reject be deliberate. For a
  response from a known provider, this example chooses log-only. A provider
  adding a field is ordinary, and rejecting it would turn a compatible change
  into an outage.
- **The checkout derives what it owns.** The subtotal is an integrity-critical
  value the checkout has an authoritative source for, so it comes from the
  catalog (Section 4.4.1.2). The provider's copy is not declared and not read.
- **The checkout accepts what it has delegated, within bounds.** Tax amount,
  jurisdiction, and sale permission are the provider's to answer. Relying on
  them is a design decision about what is trusted (Section 4.3). The adapter
  keeps that trust to three fields. `MAX_TAX_PERCENT` bounds the one field
  that changes what the customer is charged.
- **Three outcomes have three types.** `InvalidOrder` means the request failed
  the checkout's own checks. `SaleRefused` means the provider answered and the
  answer was no. `QuoteUnavailable` means there was no usable answer, and a
  later attempt may succeed. The adapter catches transport errors only, so a
  programming error surfaces as itself.
- **Failure is graceful and secure (Section 4.4).** With no usable quote, no
  order is created. Exception messages are generic and contain no input values
  or provider field names. The diagnostic detail goes to the log.
- **Boundary events are structured (Section 2.6.3).** Each unusable answer is
  one JSON event with the correlation ID, provider, API version, reason, and
  detail. The correlation ID comes from the caller, so the event can be joined
  to the request that caused it. A refused sale is logged at a lower level,
  because it is a decision to record and needs no alert.

## The tests

```python
import unittest

ACME_ANSWER = {
    "line_subtotal_cents": 4950,
    "tax_cents": 408,
    "tax_jurisdiction": "WA-KING",
    "sale_permitted": True,
}
PURCHASE = ("SKU-1", 2, "US-WA")
EXPECTED_ORDER = Order(sku="SKU-1", quantity=2, subtotal_cents=4950,
                       tax_cents=408, jurisdiction="WA-KING", total_cents=5358)


def answering(payload: object) -> Callable[[dict], object]:
    """A transport stub that returns a copy of one fixed response."""
    def post(request: dict) -> object:
        return dict(payload) if isinstance(payload, dict) else payload
    return post


def silent(request: dict) -> dict:
    raise TimeoutError("the tax service did not answer")


def must_not_be_called(request: dict) -> dict:
    raise AssertionError("the tax service was called")


def acme(post: Callable[[dict], object]) -> BoundedCheckout:
    return BoundedCheckout(AcmeTaxAdapter(post))


def buy(checkout: BoundedCheckout, purchase: tuple = PURCHASE) -> Order:
    return checkout.place_order(*purchase, correlation_id="req-42")


class RegionalTaxAdapter:
    """A second provider with a different vocabulary and response structure.

    Kept short for the test. A production adapter logs as AcmeTaxAdapter does.
    """

    def __init__(self, post: Callable[[dict], object]) -> None:
        self._post = post

    def quote(self, request: TaxRequest) -> TaxQuote:
        try:
            answer = self._post({"item": request.sku, "units": request.quantity,
                                 "unit_cents": request.unit_price_cents,
                                 "ship_to": request.destination})
            return TaxQuote(taxable_cents=request.taxable_cents,
                            tax_cents=answer["levy"]["cents"],
                            jurisdiction=answer["levy"]["region"],
                            sale_permitted=answer["decision"] == "ALLOW")
        except (OSError, KeyError, TypeError, ValueError) as exc:
            raise QuoteUnavailable("no usable tax quote") from exc


class DependencyBoundary(unittest.TestCase):

    def test_ac1_subtotal_is_derived_from_the_catalog(self):
        disagreeing = dict(ACME_ANSWER, line_subtotal_cents=1)
        coupled = CoupledCheckout(answering(disagreeing)).place_order(*PURCHASE)
        self.assertEqual(coupled["total_cents"], 409)
        self.assertEqual(buy(acme(answering(disagreeing))), EXPECTED_ORDER)

    def test_ac2_only_declared_fields_are_used(self):
        widened = dict(ACME_ANSWER, promotion_campaign="SUMMER")
        coupled = CoupledCheckout(answering(widened)).place_order(*PURCHASE)
        self.assertIn("promotion_campaign", coupled)
        with self.assertLogs(_log.name, level="INFO") as logged:
            self.assertEqual(buy(acme(answering(widened))), EXPECTED_ORDER)
        event = json.loads(logged.records[0].getMessage())
        self.assertEqual(event["event"], "tax_quote.undeclared_fields")
        self.assertIn("promotion_campaign", event["fields"])

    def test_ac2_a_response_failing_a_check_creates_no_order(self):
        restyled = dict(ACME_ANSWER, sale_permitted="false")
        coupled = CoupledCheckout(answering(restyled)).place_order(*PURCHASE)
        self.assertEqual(coupled["total_cents"], 5358)
        without_tax = {k: v for k, v in ACME_ANSWER.items() if k != "tax_cents"}
        unusable = (
            restyled,
            without_tax,
            None,
            dict(ACME_ANSWER, tax_cents=True),
            dict(ACME_ANSWER, tax_cents=-500),
            dict(ACME_ANSWER, tax_cents=4950),
            dict(ACME_ANSWER, tax_jurisdiction=53033),
            dict(ACME_ANSWER, tax_jurisdiction=""),
            dict(ACME_ANSWER, tax_jurisdiction="<b>" + "X" * 5000),
        )
        for payload in unusable:
            with self.subTest(payload=payload), self.assertRaises(QuoteUnavailable):
                buy(acme(answering(payload)))
        # The checks belong to the type, so no adapter can skip them.
        with self.assertRaises(ValueError):
            TaxQuote(taxable_cents=4950, tax_cents=-5, jurisdiction="WA-KING",
                     sale_permitted=True)

    def test_ac3_no_answer_is_distinct_from_a_refused_sale(self):
        refusing = dict(ACME_ANSWER, sale_permitted=False)
        with self.assertRaises(SaleRefused):
            CoupledCheckout(answering(refusing)).place_order(*PURCHASE)
        with self.assertRaises(SaleRefused):
            buy(acme(answering(refusing)))
        # With no answer, the first version completes an unpermitted sale.
        coupled = CoupledCheckout(silent)
        completed = coupled.place_order(*PURCHASE)
        self.assertEqual(coupled.receipt_line(completed), "tax 0 in UNKNOWN")
        with self.assertRaises(QuoteUnavailable):
            buy(acme(silent))

        # A programming error is not reported as an outage.
        def broken(request: dict) -> dict:
            raise AttributeError("a bug in the transport")
        with self.assertRaises(AttributeError):
            buy(acme(broken))

    def test_ac4_an_unusable_answer_is_logged_with_context(self):
        retyped = dict(ACME_ANSWER, tax_jurisdiction=53033)
        with (self.assertLogs(_log.name, level="WARNING") as logged,
              self.assertRaises(QuoteUnavailable) as raised):
            buy(acme(answering(retyped)))
        event = json.loads(logged.records[0].getMessage())
        self.assertEqual(event["event"], "tax_quote.unusable")
        self.assertEqual(event["correlation_id"], "req-42")
        self.assertEqual(event["provider"], "acme-tax")
        self.assertEqual(event["reason"], "field_type")
        self.assertNotIn("53033", event["detail"])
        self.assertEqual(str(raised.exception), "no usable tax quote")

    def test_ac5_replacing_the_provider_changes_no_checkout_code(self):
        regional_answer = {"levy": {"cents": 408, "region": "WA-KING"},
                           "decision": "ALLOW"}
        regional = BoundedCheckout(RegionalTaxAdapter(answering(regional_answer)))
        order = buy(regional)
        self.assertEqual(order, EXPECTED_ORDER)
        self.assertEqual(regional.receipt_line(order), "tax 408 in WA-KING")
        with self.assertRaises(QuoteUnavailable):
            buy(BoundedCheckout(RegionalTaxAdapter(silent)))

    def test_ac6_the_checkout_checks_its_own_inputs(self):
        checkout = acme(must_not_be_called)
        invalid = (
            ("SKU-404", 2, "US-WA"),
            (["SKU-1"], 2, "US-WA"),
            ("SKU-1", 0, "US-WA"),
            ("SKU-1", 2.5, "US-WA"),
            ("SKU-1", True, "US-WA"),
            ("SKU-1", MAX_QUANTITY + 1, "US-WA"),
            ("SKU-1", 2, "Washington"),
            ("SKU-1", 2, None),
        )
        for purchase in invalid:
            with self.subTest(purchase=purchase), self.assertRaises(InvalidOrder):
                buy(checkout, purchase)


if __name__ == "__main__":
    unittest.main()
```

The tests for AC1 through AC3 also run the first version against the same
response, so each difference between the two versions is asserted. The AC5 test
is the Modifiability check from Appendix A.1.2, change impact size: a second
provider with different field names and a nested response is added as one
class, and `BoundedCheckout`, `Order`, and the receipt are unchanged.

## Read against Section 4.5

Section 4.5 lists the SSEM attributes to assess for each dependency. The
second version answers each one as follows.

- **Analyzability.** The scope of the dependency is one adapter. `RELIED_ON`
  and `API_VERSION` are the documented reliance. The first version spreads the
  same knowledge across every method that reads the order.
- **Modifiability.** The checkout is loosely coupled to the provider through
  `TaxQuoter`. A renamed field or a replaced provider changes one adapter
  (AC5).
- **Testability.** The transport is passed in, so the adapter is tested
  without a network. The checkout can also be tested with any object that
  satisfies `TaxQuoter`. The first version already had the injected transport,
  which is why both versions can be tested side by side.
- **Trustworthiness.** This example does not exercise it. Authenticity of the
  provider is established in the transport: TLS with certificate validation
  and credentials for the service. The transport is a stub here. The example
  contributes a narrow reliance: three fields are trusted, each is bounded,
  and each refused answer is recorded.
- **Reliability.** A provider failure is contained. It produces one typed
  outcome, no order, and one log event. That is secure failure, and Integrity
  was chosen over Availability under AC3. The example does not add mitigations
  that keep checkout available during an outage.

Observability is how drift becomes visible over the life of the relationship.
The `tax_quote.unusable` and `tax_quote.undeclared_fields` events are the
signals to count and alert on. They also support the Appendix A.1.4 log
coverage measure for this trust boundary.

## Out of scope

The transport stub leaves out concerns a production integration must address:

- Provider authentication, TLS, and credential handling.
- Timeouts, bounded retries, and a circuit breaker. `QuoteUnavailable` is the
  outcome those mechanisms would act on.
- HTTP status handling and content-type checks. They belong in the adapter,
  where each failure would map to `QuoteUnavailable` with its own reason.
- Negotiating or migrating API versions. The adapter only pins one.
- Semantic drift that stays within the declared types and ranges, such as a
  changed rounding rule. Reconciliation against provider statements and
  contract tests against the provider's sandbox address it.
- The dependency inventory and documented rationale that Section 4.5 asks for.

Section 4.5 refers to the OWASP Application Security Verification Standard
(ASVS) for requirements on out-of-process dependencies. Those requirements are
a starting point for the criteria a production version of this integration
needs.