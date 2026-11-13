## Vercel Blob conditional writes and transfer encoding
**Date:** 2026-11-13
**Context:** Harbor, @vercel/blob, private JSON records
**Tags:** vercel, blob, etag, concurrency, compression

### Problem / Observation

Small JSON records passed a create/read/delete smoke test. Two larger production browser QA records repeatedly returned 409 on updates and deletion despite using the current application version.

### Resolution / Insight

Request the identity representation on the same uncached GET that supplies the record and its ETag. Pass that ETag to the subsequent conditional write. Both larger transcripts then passed update, reload, intentional stale-revision rejection, and delete.

### Commands / Code

```js
const record = await get(path, {
  access: 'private', useCache: false, headers: { 'Accept-Encoding': 'identity' }
});
await put(path, nextJson, { access: 'private', allowOverwrite: true, ifMatch: record.blob.etag });
```
