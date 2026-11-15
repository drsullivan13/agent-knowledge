## Mailto drafts need encodeURIComponent and an own-key guard on ID registries
**Date:** 2026-11-14
**Context:** Harbor family-directed inquiry links over a reviewed office-route registry
**Tags:** harbor, mailto, json-registry, prototype-pollution, react, testing

### Problem / Observation

`new URLSearchParams({ subject, body })` encodes spaces as `+` in a `mailto:` href. Several desktop mail clients render the plus literally instead of decoding it, so the family sees a broken draft. Separately, indexing a JSON-imported route registry with `offices[providerId]` returns inherited Object members, so a `providerId` of `constructor` or `__proto__` crashes the component instead of returning the empty state.

### Resolution / Insight

Build the mailto query by hand: `mailto:${address}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`, join body lines with `\r\n`, and test the raw href for `%20` and `%0D%0A` plus the absence of `+`. Guard registry lookups with `Object.hasOwn(offices, providerId)` before indexing, and test fallback with `""`, `constructor`, `__proto__`, and `toString` as inputs, asserting both the null return and the empty rendered markup.

### Commands / Code

Verify rendered drafts through the component interface, not the builder:

```ts
const html = renderToStaticMarkup(createElement(AgencyInquiryLinks, { providerId, purpose }));
const [href] = [...html.matchAll(/href="([^"]*)"/g)].map((m) => m[1]);
assert.doesNotMatch(href, /\+/);
```
