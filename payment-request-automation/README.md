# Explainer: Payment Request automation

## Authors

- Stalgia Grigg <stalgiag@igalia.com>

## Table of Contents

- [Introduction & Motivation](#introduction--motivation)
- [Goals](#goals)
- [Non-goals](#non-goals)
- [Proposed Approach](#proposed-approach)
- [Implementation](#implementation)
- [Alternatives Considered](#alternatives-considered)
- [Accessibility, Internationalization, Privacy & Security](#accessibility-internationalization-privacy--security)
- [Process & Stakeholder Feedback](#process--stakeholder-feedback)
- [Future Work](#future-work)
- [References & Acknowledgements](#references--acknowledgements)

## Introduction & Motivation

[Payment Request](https://w3c.github.io/payment-request/) leaves the user's part of a payment to the browser's payment UI. Once a request is showing, "the user agent will trigger the following algorithms based on user interaction" ([Algorithms](https://w3c.github.io/payment-request/#algorithms)): the user accepts or aborts, changes the shipping address or shipping option, changes payment method, or corrects payer details during a retry. Testing what a page observes during these steps requires something that can act in the user's place.

wpt has 35 manual tests in `payment-request/` for these flows ([wpt#15349](https://github.com/web-platform-tests/wpt/issues/15349)). All of them request `basic-card`, which no current engine supports: Chrome rejects `show()` for it, Firefox does not expose `PaymentRequest`, and WebKit handles only Apple Pay. None of them run in automation, so the specification's [implementation report](https://w3c.github.io/test-results/payment-request/all.html), last generated in 2021 from 23 automated test files, has no results for these flows. Engines test these flows with their own internal hooks, such as WebKit's `MockPaymentCoordinator` ([payment-request#799](https://github.com/w3c/payment-request/issues/799)), which the shared tests can't use.

The same gap applies to new algorithms. The pull request that added "payment handler indicates an internal error" ([payment-request#1050](https://github.com/w3c/payment-request/pull/1050)) said the change was "not possible to test, as a test cannot make an app throw an internal error", and floated "some sort of WebDriver API to install a fake payment app, similar to how WebAuthn works".

This proposal introduces such an API: a virtual payment handler and one WebDriver extension command per algorithm the user or the payment handler triggers, plus a command that reads back the request's details, all surfaced as testdriver.js methods. With a Chromium prototype of these commands, 30 of the 35 manual tests run in automation ([Implementation](#implementation)).

---

## Goals

* Make both the user-interaction algorithms and the payment handler's internal error testable on release browsers in CI.
* Mirror the specification closely with one command per algorithm, taking that algorithm's own inputs.

## Non-Goals

* Testing what the payment UI displays, which `show()` leaves to the user agent.
* Testing real payment methods or payment apps.
* Exposing anything to page content.

---

## Proposed Approach

### A virtual payment handler

Payment Request leaves room for a test handler: "Mechanisms to register a payment handler are outside the scope of this specification." A command registers a virtual handler, in the current tab, for a URL-based payment method identifier that the test chooses. Its steps to check if a payment can be made return true, its steps to respond to a payment request return the `details` object the test passes when it accepts, and its steps for when a user changes payment method pass on the `methodDetails` the test supplies.

When a request lists an identifier that has a virtual handler, that handler is "the payment handler selected by the end-user", so `show()` reaches it without a selection step. Commands act only on a request whose handler is virtual. Tests use an identifier on the wpt origin. A registration lasts until it is cleared or the session ends.

### Commands

Each command is a WebDriver extension command defined in Payment Request, as Secure Payment Confirmation defines [Set SPC Transaction Mode](https://w3c.github.io/secure-payment-confirmation/#sctn-automation-set-spc-transaction-mode). Names are provisional.

```js
// Register or clear a virtual payment handler for a URL-based identifier
await test_driver.set_virtual_payment_handler(identifier);
await test_driver.clear_virtual_payment_handler(identifier);

// Act on the payment request showing in this tab.
// Each runs the named algorithm with that algorithm's inputs.
await test_driver.accept_payment_request(                                     // user accepts the payment request
  { details, payerName, payerEmail, payerPhone });
await test_driver.abort_payment_request();                                    // user aborts the payment request
await test_driver.change_shipping_address(address);                           // shipping address changed
await test_driver.change_shipping_option(shippingOptionId);                   // shipping option changed
await test_driver.change_payment_method(methodDetails);                       // payment method changed
await test_driver.change_payer_detail({ payerName, payerEmail, payerPhone }); // payer detail changed, during retry()
await test_driver.indicate_payment_handler_internal_error();                  // payment handler indicates an internal error

// Read back the request's [[details]]
const requestDetails = await test_driver.get_payment_request_details();
```

For example, the manual `payerName` test becomes:

```js
promise_test(async t => {
  const method = `${location.origin}/payment-request/virtual-method`;
  await test_driver.set_virtual_payment_handler(method);
  t.add_cleanup(() => test_driver.clear_virtual_payment_handler(method));

  const request = new PaymentRequest(
      [{ supportedMethods: method }],
      { total: { label: "Total", amount: { currency: "USD", value: "1.00" } } },
      { requestPayerName: true });
  const [acceptPromise] = await test_driver.bless("show payment request",
                                                  () => [request.show()]);
  // A wpt helper that retries the command on "no such alert" until the request
  // reaches the virtual handler.
  await whenShowing(t, acceptPromise, () =>
      test_driver.accept_payment_request({ details: {}, payerName: "Alice" }));
  const response = await acceptPromise;
  assert_equals(response.payerName, "Alice");
  await response.complete("success");
});
```

**Note:** Until the request has reached the virtual handler, commands return `no such alert`, and tests retry, as [FedCM's commands](https://w3c-fedid.github.io/FedCM/#automation) and [wpt helpers](https://github.com/web-platform-tests/wpt/blob/master/fedcm/support/fedcm-helper.sub.js) do. Commands other than abort and the internal error also return `no such alert` while the page's update is pending, so the next command acts on the updated request. A command returns `invalid argument` for an interaction the payment UI would not offer, such as choosing a shipping option the request does not have.

**Note:** `accept_payment_request`'s payer fields are the details the user provided; one left out is null, as in the user accepts algorithm. It takes no address. The response gets the address from the last `change_shipping_address`.

**Note:** While a virtual handler is in use, the user agent shows no UI that only a person could dismiss, such as a failure message after `complete("fail")`.

**Note:** The read-back returns the request's `[[details]]`, the state the specification keeps after merging each `updateWith()`.

---

## Implementation

As background research, a Chromium prototype was made that implements the commands as Chrome DevTools Protocol commands. With wptrunner connected to this, 22 of the 30 converted tests pass in full, as well as a new test for the internal error. Building it showed:

- Chromium already skips its payment sheet when a single payment handler can supply everything a request asks for. The virtual handler is a handler of that kind, and each change command enters through a call that web-based payment handlers or the payment sheet already make. The payments code grew by about 500 lines.
- Chromium's own flow changes in two places when a virtual handler is in use: it skips the error message after `complete("fail")` or an internal error, and the editors that `retry()` opens. Each engine would need to find such places in its UI.
- When there are two virtual identifiers in one request, Chromium showed its sheet and the test hung. The prototype was made to use the first one listed. Chromium looks up a request's handlers when the request is constructed, while the specification does so in `show()`, so a handler registered in between works in one and not the other.
- Five manual tests needed fixes. Two, for example, call `updateWith()` after the event has been dispatched, which the specification makes throw. The eight failing tests each hit one of four places where Chromium differs from the specification, such as having no `ContactAddress` on desktop.

---

## Alternatives Considered

### 1. Set the outcome before `show()`

This is the Secure Payment Confirmation and Digital Credentials model: configure a response, then call `show()`. Fifteen of these tests change the shipping address, shipping option, payment method or payer details while the sheet is up, with the page's `updateWith()` running between steps, so covering them would need a script of steps rather than a primitive. Secure Payment Confirmation took this model because acting on its open dialog "led to flake as the web-page is not able to tell exactly when the dialog has been displayed" ([RFC](https://github.com/web-platform-tests/rfcs/blob/master/rfcs/testdriver_set_spc_transaction_mode.md)). Here tests retry on `no such alert` until the request has reached the virtual handler.

### 2. A reserved test payment method

A standardized identifier present whenever the browser is automated ([an unofficial 2017 draft](https://marcoscaceres.github.io/payment-method-web-platform-test/) sketched one). It needs a registry entry for a method that exists only for testing, and `canMakePayment()` results would change in every automated session.

### 3. A web-based payment handler served by wpt

This needs the [Web-based Payment Handler API](https://w3c.github.io/web-based-payment-handler/), which only Chromium implements, and the handler's own window would need automating too.

### 4. A WebDriver BiDi module

Digital Credentials defines its virtual wallet as a BiDi module. These commands follow Secure Payment Confirmation and FedCM in using WebDriver Classic. A BiDi equivalent could follow.

---

## Accessibility, Internationalization, Privacy & Security

**Privacy & security.** The commands are automation-only and add no capability to page content, which avoids the [concern raised in #799](https://github.com/w3c/payment-request/issues/799#issuecomment-460448050) about exposing a test API to pages. The virtual handler's responses, and the payer details and shipping address the commands supply, come from the automation client, never from the user's stored payment, address or contact data. The read-back returns only data the page itself passed in.

**Internationalization.** No direct impact.

**Accessibility.** No direct impact.

---

## Process & Stakeholder Feedback

The request goes back to [payment-request#799](https://github.com/w3c/payment-request/issues/799) (2018), where WebKit proposed specifying its mock payment UI and a Chromium engineer supported it, to [wpt#15349](https://github.com/web-platform-tests/wpt/issues/15349), and to [payment-request#1050](https://github.com/w3c/payment-request/pull/1050). This document exists to aid in seeking consensus.

- **Chromium**: No position yet on this proposal.
- **WebKit**: No position yet on this proposal.
- **Gecko**: Does not expose `PaymentRequest`.

*(This section will be updated as feedback arrives)*

---

## Future Work

- **Specification**: a new automation section in Payment Request defining these commands, the way Secure Payment Confirmation and Digital Credentials define theirs in their own specifications.
- **Error read-back**: `retry()`'s `errorFields` and the errors passed to `updateWith()` are not kept in the request's state today, so reading them back needs new specification state. It would cover 3 more of the manual tests.

---

## References & Acknowledgements

- The mock payment UI this builds on was posted by WebKit in [payment-request#799](https://github.com/w3c/payment-request/issues/799), which also has Chromium's implementation notes and the suggestion of something like [Permissions automation](https://github.com/w3c/payment-request/issues/799#issuecomment-462698194).
- Automation in related specifications: [Secure Payment Confirmation](https://w3c.github.io/secure-payment-confirmation/#sctn-automation), [Digital Credentials](https://w3c-fedid.github.io/digital-credentials/), [FedCM](https://w3c-fedid.github.io/FedCM/#automation), [WebAuthn](https://w3c.github.io/webauthn/#sctn-automation).
