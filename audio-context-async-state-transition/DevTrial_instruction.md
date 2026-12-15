# DevTrial instructions: AudioContext async state transitions

## Summary

In the [Web Audio API spec](https://webaudio.github.io/web-audio-api/#AudioContext), the `AudioContext` constructor, `suspend()`, and `resume()` update the context's state in a queued task rather than synchronously. So `AudioContext.state` keeps its old value until that task runs. Firefox and Safari follow the spec. Chrome updates the state asynchronously for `resume()`, but it updates `AudioContext.state` synchronously in the constructor and in `suspend()`. As a result, reading `AudioContext.state` right after construction or right after `suspend()` returns `running` or `suspended` respectively, instead of the old value.

With this change, Chrome updates `AudioContext.state` asynchronously after construction and after `suspend()`, matching the spec and the other browsers.

## What changes

| Code                                                  | Chrome today  | Spec, Firefox, Safari, and Chrome with this change            |
|-------------------------------------------------------|---------------|---------------------------------------------------------------|
| `new AudioContext().state` (context allowed to start) | `'running'`   | `'suspended'`, then `'running'` when rendering starts         |
| `ctx.suspend(); ctx.state` (on a running context)     | `'suspended'` | `'running'`, then `'suspended'` when the suspension completes |

In both cases, authors can get the changed state asynchronously from the `statechange` event or from the promise `suspend()` returns. The state observed this way is the same in all browsers, including Chrome before and after this change. Only the value read while the transition is still pending will be affected by this change.

```js
const ctx = new AudioContext();
console.log(ctx.state); // Chrome today: 'running'. With this change: 'suspended'.

ctx.addEventListener('statechange', () => {
  console.log(ctx.state); // 'running' once rendering has started.
}, { once: true });
```

```js
// ctx is running.
const p = ctx.suspend();
console.log(ctx.state); // Chrome today: 'suspended'. With this change: 'running'.

p.then(() => {
  console.log(ctx.state); // 'suspended'.
});
```

## Who is affected

Only code that reads `AudioContext.state` right after construction or right after `suspend()`, and relies on the immediately changed state.

The impact is expected to be limited, because content that works in Firefox and Safari already handles the asynchronous behavior, and code that relies on the `statechange` event or the promises (the recommended way to handle state changes) works the same before and after this change.

Code like this is affected:

```js
const ctx = new AudioContext();
if (ctx.state === 'running') {
  // Not reached when the feature is enabled.
}

// ...

// ctx is running.
ctx.suspend();
if (ctx.state === 'suspended') {
  // Not reached when the feature is enabled.
}
```

To get the same result in every browser, wait for the transition instead of reading the state synchronously:

```js
const ctx = new AudioContext();
ctx.addEventListener('statechange', () => {
  if (ctx.state === 'running') {
    // Handle the running state here.
  }
}, { once: true });

// ...

// ctx is running.
ctx.suspend().then(() => {
  if (ctx.state === 'suspended') {
    // Handle the suspended state here.
  }
});
```

## How to try it

Available behind an experimental flag in Chrome 159 and later.

1. Enable the feature in one of two ways:
   - Turn on **Experimental Web Platform features** in `chrome://flags/#enable-experimental-web-platform-features`.
   - Or, on desktop, start Chrome with `--enable-blink-features=AudioContextAsyncStateTransitions`.
2. Open the [demo page](https://codepen.io/editor/byung-woo/pen/01a27869-075f-7e82-bb35-37542ecd69ee?ui=preview), or test your own site, and check that `AudioContext.state` behaves as described above.

## Feedback

Please report problems, especially sites that break with the feature enabled, at https://crbug.com/40140417.

## References

- Spec: [AudioContext constructor](https://webaudio.github.io/web-audio-api/#AudioContext-constructors), [`suspend()`](https://webaudio.github.io/web-audio-api/#dom-audiocontext-suspend)
- Web Platform Tests: [audiocontext-state-after-creation-suspend-resume.html](https://wpt.fyi/results/webaudio/the-audio-api/the-audiocontext-interface/audiocontext-state-after-creation-suspend-resume.html), [constructor-allowed-to-start.html](https://wpt.fyi/results/webaudio/the-audio-api/the-audiocontext-interface/constructor-allowed-to-start.html), [audiocontext-suspend-resume.html](https://wpt.fyi/results/webaudio/the-audio-api/the-audiocontext-interface/audiocontext-suspend-resume.html)
- ChromeStatus: https://chromestatus.com/feature/5121097476472832
