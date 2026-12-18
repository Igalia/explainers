# DevTrial instructions: Dispatch error event instead of throwing for cross-origin worker script URLs

## What is changing

Chrome currently throws a `SecurityError` from `new Worker()` and `new SharedWorker()` when the script URL fails the cross-origin check.

With this feature enabled, Chrome follows the HTML and Fetch specs as resolved in the WHATWG, like Firefox and Safari:

- The constructor doesn't throw. It returns a worker object.
- An `error` event is dispatched at the worker object asynchronously.
- An error message with the script URL and the creator's origin is logged in the DevTools console.

The cross-origin check fails, for example, when:

- the script URL has a different origin from the page, e.g. `new Worker('https://other.example/worker.js')`.
- a dedicated worker is created in an opaque-origin context, such as a sandboxed iframe without `allow-same-origin` or a `data:` URL document.
- the script URL has a scheme that can't be fetched, e.g. `chrome://` or `edge://`.

Other errors thrown from the constructor don't change. As the spec defines, an invalid URL still throws a `SyntaxError`. `new SharedWorker()` in an opaque-origin context also still throws a `SecurityError`, because this feature doesn't cover that case.

## How to enable

Use Chrome 156 or later, and do one of the following:

- Enable `chrome://flags/#enable-experimental-web-platform-features` and restart Chrome.
- Start Chrome with `--enable-blink-features=NoSynchronousThrowForCrossOriginBlockedWorker`.

## How to try it

Open DevTools on any `https://` page and run in the console:

```js
let worker;
try {
  worker = new Worker('https://cross-origin.example/worker.js');
  console.log('Constructor returned a worker');
  worker.onerror = (e) => console.log('error event:', e.type);
} catch (e) {
  console.log('Constructor threw:', e.name, e.message);
}
```

- Feature disabled: `Constructor threw: SecurityError ...`
- Feature enabled: `Constructor returned a worker`, then `error event: error`, and a console error "Script at '...' cannot be accessed from origin '...'."

## What to check in your code

If your code catches the `SecurityError` from the constructor, the catch block no longer runs for this failure. Handle it with the worker's error handler instead. You can handle the failure in both places (a try/catch block and an error event listener), so that the code works whether the feature is enabled or not:

```js
function startWorker(url) {
  let worker;
  try {
    worker = new Worker(url);
  } catch (e) {
    handleFailure(e);  // Chrome without this feature (and other synchronous errors).
    return;
  }
  worker.addEventListener('error', (e) => handleFailure(e));  // Chrome with this feature, Firefox, Safari.
}
```

If your code identifies the browser by checking whether the constructor throws, it gets a different result with this feature enabled:

```js
function isChromeLike() {
  try {
    new Worker('https://cross-origin.example/worker.js');
  } catch (e) {
    return true;   // Chrome without this feature.
  }
  return false;    // Chrome with this feature, Firefox, Safari.
}
```

Notes:

- The dispatched `error` event carries no details about the failure (it is a plain `Event`). Use the DevTools console message to find out which URL failed and why.
- Without this feature, if your code doesn't catch the exception thrown by the constructor, the rest of the script after the constructor call doesn't run. With this feature enabled, the constructor doesn't throw, so the rest of the script runs.

## Feedback

Please report problems or feedback on the tracking bug: https://crbug.com/40676421

## References

- HTML spec: https://html.spec.whatwg.org/#dom-worker
- Fetch spec: https://fetch.spec.whatwg.org/#fetching
- WHATWG issue resolution: https://github.com/whatwg/html/issues/337
- ChromeStatus: https://chromestatus.com/feature/5174660823121920
- Web Platform Tests: [workers/Worker_cross_origin_security_err.htm](https://wpt.fyi/results/workers/Worker_cross_origin_security_err.htm), [workers/constructors/Worker/same-origin.html](https://wpt.fyi/results/workers/constructors/Worker/same-origin.html), [workers/constructors/SharedWorker/same-origin.html](https://wpt.fyi/results/workers/constructors/SharedWorker/same-origin.html)
