## Avoid persistent lexical bindings in agent-browser eval
**Date:** 2026-11-12
**Context:** Browser layout verification with agent-browser
**Tags:** agent-browser, javascript, eval, browser, screenshots

### Problem / Observation

Repeated `agent-browser eval` commands in one browser page can retain top-level lexical declarations. A second command declaring `const r` failed with `SyntaxError: Identifier 'r' has already been declared`.

### Resolution / Insight

Wrap multi-statement inspection code in an immediately invoked function. Its variables remain local to that evaluation.

### Commands / Code

```sh
agent-browser eval '(()=>{const r=document.querySelector("dialog");return {width:r.clientWidth,scrollWidth:r.scrollWidth}})()'
```

For phone comparisons, verify the actual scroll container as well as the dialog. Equal `clientWidth` and `scrollWidth` establishes that the element has no horizontal overflow at the current viewport.
