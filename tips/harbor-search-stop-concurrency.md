## Verify dispatch races separately from workflow replay
**Date:** 2026-11-30
**Context:** Harbor first-week migrations, PostgreSQL 17, macOS arm64
**Tags:** postgres, concurrency, MCP, first-week, stop_search

### Problem / Observation

PGlite covers the real migrations and RPC behavior, but its single connection cannot reproduce transactions waiting on one another. Dispatch finishes lock a job before its case. A family mutation or late evidence insert can take the reverse order. The evidence foreign key can acquire a job lock even when the SELECT did not.

### Resolution / Insight

Use a throwaway PostgreSQL cluster on a Unix socket. Hold a job row in one transaction while issuing stop_search from a second connection. Expect 40001 promptly. Release the first transaction and retry with identical inputs. Hold the now-cancelled job again, submit a late record_response from a second connection, and assert that it returns search_stopped before releasing the lock. The first connection should then be able to lock the case.

### Commands / Code

Run in a new private temporary directory on macOS arm64. The postgres npm driver accepts the full socket file path and serializes a JavaScript object for a jsonb parameter.

```sh
npm pack @embedded-postgres/darwin-arm64@17.12.0-beta.19 --silent > archive-name
tar -xzf "$(cat archive-name)"
mkdir sock
package/native/bin/initdb -D cluster --no-locale --encoding=UTF8 -A trust -U harborqa
package/native/bin/pg_ctl -D cluster -o "-k $PWD/sock -c listen_addresses='' -p 55441" -l server.log -w start
# Load first-week QA's migration list first, then exercise the two connections.
package/native/bin/pg_ctl -D cluster -m fast -w stop
```

### Consumer catalog check

For a released tool, inspect Claude → Plugins → Harbor → Overview. If the saved connector tool list is stale, disconnect and reconnect that same server, select the required Harbor scopes, check the tool count and exact name, and start a fresh chat. The installed Claude connector changed from 48 to 50 tools during the stop-search rollout. Ask the same synthetic question before and after without giving the tool name. ChatGPT required reconnecting first to make its Refresh tools button available. A consumer's discovery response and its authenticated tool receipt are separate checks.
