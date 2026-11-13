## Stop the delegate, not just its shell wrapper
**Date:** 2026-11-12
**Context:** Local Droid delegation through background Execute on macOS
**Tags:** factory, droid, delegation, processes, concurrency, file-ownership

### Problem / Observation

A background command launched `bash -c ... droid exec ...`. Killing only the returned shell PID left its Droid child running with PPID 1. A replacement delegate then shared the same files with the orphan. The orphan later overwrote the replacement's notification component with an incompatible API, breaking the lazy import.

### Resolution / Insight

Before replacing a coding delegate, stop its owned process tree, including the actual Droid process. A completion notice for the wrapper does not establish that the writer stopped. Verify file ownership when an unexpected API or unexplained rewrite appears.

Use the process IDs from your own launch. Never use broad `pkill -f`, and never kill another coordinator's delegates. If the wrapper has already exited, identify its orphan by the exact original task and PID ancestry before stopping it.

### Commands / Code

For an owned launch whose wrapper still exists, capture descendants before stopping the tree:

```python
import os
import signal
import subprocess

owned = {owned_launch_pid}
rows = [
    tuple(map(int, row.split()))
    for row in subprocess.check_output(
        ["ps", "-eo", "pid=,ppid="], text=True
    ).splitlines()
]
while True:
    descendants = {pid for pid, parent in rows if parent in owned}
    if descendants <= owned:
        break
    owned |= descendants
for pid in sorted(owned, reverse=True):
    try:
        os.kill(pid, signal.SIGKILL)
    except ProcessLookupError:
        pass
```

Use immediate termination only when an owned writer must stop before a replacement can safely edit. Preserve its files and review partial changes before transferring ownership.
