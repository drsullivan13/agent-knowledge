## Compare incremental UI SDK imports
**Date:** 2026-11-12
**Context:** Harbor, React adapter 0.1.0-beta.1
**Tags:** ui-sdk, esbuild, bundle-size, lazy-loading

### Problem / Observation
The existing Tabs adapter is on the profile path. Shared dependencies only reduce incremental bytes once downloaded.

### Resolution / Insight
Measure the control alone and together with Tabs. Isolated gzip bytes are directional. Confirm route-level transfer before a rollout.

### Commands / Code
Run in Harbor. This prints the combined size plus the standalone size of each entry.
```js
const {buildSync}=require('esbuild'), {gzipSync}=require('node:zlib');
const tabs='export {Tabs,TabsList,TabsPanel,TabsTab} from "@ui-sdk/react/tabs";';
const toggle='export {SegmentedControl,SegmentedControlItem} from "@ui-sdk/react/segmented-control";';
for (const contents of [tabs, toggle, tabs+toggle]) {
  const result=buildSync({stdin:{contents,resolveDir:process.cwd()},bundle:true,minify:true,write:false,format:'esm',external:['react','react-dom','react/*','react-dom/*']});
  console.log(gzipSync(result.outputFiles[0].contents).length);
}
```
