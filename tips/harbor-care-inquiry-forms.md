## Verify provider inquiry forms in their rendered frames
**Date:** 2026-11-13
**Context:** Harbor care-location outreach research
**Tags:** harbor, contact-routes, playwright, iframe, admission, forms

### Problem / Observation

A static fetch of both BAYADA office pages returned no form or mailbox. Rendering in Chrome showed both a subscription form and a separate care callback form with an office identifier. On the Brighton Gardens of Florham Park page the published billing mailbox is unsuitable for tour inquiries. The catalog phone matched the resident line while the operator listed a different pricing line.

### Resolution / Insight

Read the field labels in every frame, classify the purpose and office scope, and save the exact source URL. A marketing subscription or a form asking for the visitor's email does not provide an inquiry inbox. Check phone numbers against the nearby purpose labels.

### Commands / Code

```js
const page = await browser.newPage();
await page.goto("https://www.bayada.com/office/nj/cranford/home-health/union-county-94176", {waitUntil:"domcontentloaded"});
await page.waitForTimeout(1500);
for (const frame of page.frames()) {
  console.log(await frame.evaluate(() => [...document.forms].map(form =>
    [...form.elements].map(field => field.name || field.placeholder)
  )));
}
```

Callback evidence included the field names `reason_for_call_back`, `officenumber`, and `service_type`. Record form availability and endpoint purpose separately from delivery, response or appointment confirmation.
