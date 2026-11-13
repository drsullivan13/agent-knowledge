## Test private voice review across devices
**Date:** 2026-11-13
**Context:** Harbor Voice Lab, browser audio and transcript review
**Tags:** harbor, playwright, webaudio, private-storage, versioning

### Problem / Observation

The playback client receives cumulative transcripts for the same turn and can receive a final turn while stopping. Saving each delta to an append-only archive prevents correction of transcribed words. A round trip in a single browser can also pass by reading localStorage even when cloud writes fail.

### Resolution / Insight

Keep active turns on the device, upsert by turn id, and await stop before sending the finished transcript. Open a second isolated browser context against the same API instance to verify that the score, turn tags, comments and transcript came from the server. Check both a valid session and a signed-in session with voice disabled. The runnable frontend entry uses ordinary browser modules, so the transport alone can be replaced through Playwright routing for reproducible tests without paid audio.

### Commands / Code

```js
await page.route('**/voice.js', route => route.fulfill({
  contentType: 'text/javascript',
  body: `export async function startVoice({onTurn,onStatus}) {
    const at = new Date().toISOString();
    onStatus('Connected. Speak.');
    onTurn({id:'one', role:'assistant', at, text:'Tour'});
    onTurn({id:'one', role:'assistant', at, text:'Tour on Tuesday?'});
    return {stop: async () => onTurn({id:'two', role:'user', at, text:'Yes.'})};
  }`
}));
const phone = await browser.newContext({ viewport: {width:320, height:850} });
const desktop = await browser.newContext({ viewport: {width:1440, height:850} });
```
