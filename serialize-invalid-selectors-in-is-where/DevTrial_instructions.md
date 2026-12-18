# DevTrial instructions: Serialize invalid selectors in forgiving selector lists

## Summary

Chrome will keep invalid arguments of `:is()` and `:where()` when serializing selectors, instead of dropping them. This dev trial lets you test the new behavior before it ships and report anything it breaks.

`:is()` and `:where()` take a forgiving selector list. An argument that fails to parse is ignored for matching, and the rest of the selector stays valid. Chrome currently also drops those arguments from `selectorText` and `cssText`. Following the CSSWG resolution in [w3c/csswg-drafts#8356](https://github.com/w3c/csswg-drafts/issues/8356) and matching Firefox and Safari, with this change Chrome preserves invalid selectors when serializing selector text. Matching and specificity do not change.

## How to enable

The behavior is available in Chrome M153 and later, behind the experimental web platform features flag. You can test it after `chrome://flags/#enable-experimental-web-platform-features` is enabled.

To enable only this change, launch Chrome with the command line switch `--enable-blink-features=SerializeInvalidSelectorsInForgivingSelectorList`.

## What changes

Only the serialized text changes. This affects `CSSStyleRule.selectorText`, `CSSScopeRule.start`, and `CSSScopeRule.end`. It also affects the `cssText` of style rules and grouping rules like `@media` and `@supports`.

The following function inserts a style rule with the given selector and returns its `selectorText`. You can run it in the DevTools console.

```js
function serialize(selector) {
  const sheet = new CSSStyleSheet();
  sheet.insertRule(`${selector} {}`);
  return sheet.cssRules[0].selectorText;
}
```

The table shows what `serialize(selector)` returns for each selector, with the flag disabled (before) and enabled (after).

| `selector`                                        | Before                 | After                                             |
| ------------------------------------------------- | ---------------------- | ------------------------------------------------- |
| `:is(.a, 123)`                                    | `:is(.a)`              | `:is(.a, 123)`                                    |
| `:is(weird-token \|\| and-more-stuff, #test-div)` | `:is(#test-div)`       | `:is(weird-token \|\| and-more-stuff, #test-div)` |
| `:is(::before)`                                   | `:is()`                | `:is(::before)`                                   |
| `::part(foo):is(nav ul)`                          | `::part(foo):is()`     | `::part(foo):is(nav ul)`                          |
| `:host(:where(div .foo))`                         | `:host(:where())`      | `:host(:where(div .foo))`                         |
| `:where(::before:HOVER  )`                        | `:where()`             | `:where(::before:HOVER)`                          |
| `:where(,,,)`                                     | `:where()`             | `:where(, , , )`                                  |

## What to test

Try the change on scripts that compare serialized selectors with expected strings.

For example, a script might check whether a selector is supported by wrapping it in `:is()` and looking at the serialized result:

```js
// This breaks because the unsupported argument is now kept.
const sheet = new CSSStyleSheet();
sheet.insertRule(':is(:foo) {}');
const supported = sheet.cssRules[0].selectorText !== ':is()';
```

With this change, `selectorText` is `:is(:foo)` whether or not `:foo` is supported, so this check always reports support. Use `CSS.supports('selector(...)')` instead:

```js
const supported = CSS.supports('selector(:foo)');
```

## Feedback

Please report breakage or unexpected results at https://crbug.com/40277472.

## References

- CSSWG issue resolution: https://github.com/w3c/csswg-drafts/issues/8356
- ChromeStatus: https://chromestatus.com/feature/5119192056070144
- Web Platform Tests: [css/selectors/is-where-error-recovery.html](https://wpt.fyi/results/css/selectors/is-where-error-recovery.html), [css/selectors/parsing/parse-is-where.html](https://wpt.fyi/results/css/selectors/parsing/parse-is-where.html)
