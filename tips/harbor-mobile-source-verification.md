## Verify Harbor mobile layout against current source
**Date:** 2026-11-12
**Context:** Harbor, Next.js, agent-browser
**Tags:** harbor, nextjs, mobile, screenshots, agent-browser, verification

### Problem / Observation

A running production server on port 3000 served an older layout despite current component edits. A second `next dev` invocation reported an existing source-backed server on port 4318. Measuring the production page would have attributed stale behavior to the edited files.

### Resolution / Insight

Use the existing development server reported by Next rather than stopping another agent's server or rebuilding its shared output. Set the exact viewport and reset scroll before measuring the actual title buttons. `agent-browser find label ... select` is unsupported; use `agent-browser select` with a selector instead.

### Commands / Code

```sh
AGENT_BROWSER_SESSION=unique-mobile-run agent-browser open 'http://127.0.0.1:4318/dashboard?demo=1'
AGENT_BROWSER_SESSION=unique-mobile-run agent-browser set viewport 390 844
AGENT_BROWSER_SESSION=unique-mobile-run agent-browser select '[aria-label="Search radius"]' 10
AGENT_BROWSER_SESSION=unique-mobile-run agent-browser eval 'window.scrollTo(0,0); JSON.stringify([...document.querySelectorAll(".provider-title")].slice(0,2).map(e=>({name:e.textContent,y:e.getBoundingClientRect().y})))'
AGENT_BROWSER_SESSION=unique-mobile-run agent-browser screenshot /tmp/unique-mobile-results.png
AGENT_BROWSER_SESSION=unique-mobile-run agent-browser close
```
