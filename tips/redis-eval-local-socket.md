## Exercise Upstash REST Lua locally
**Date:** 2026-11-13
**Context:** Harbor Voice Lab, Redis EVAL, Node integration testing
**Tags:** redis, lua, upstash, rate-limit, testing

### Problem / Observation

A mocked Upstash REST response verifies the request envelope but cannot detect incorrect Lua syntax, CJSON serialization, or quota arithmetic.

### Resolution / Insight

Run Redis on a private Unix socket, then send the application's actual EVAL command array to redis-cli. Keep tests isolated from development and production stores.

### Commands / Code

```sh
test_dir=$(mktemp -d)
redis-server --port 0 --unixsocket "$test_dir/test.sock" --unixsocketperm 700 --save '' --appendonly no --dir "$test_dir" --daemonize yes
redis-cli -s "$test_dir/test.sock" --raw EVAL 'return tonumber(ARGV[1])' 0 25
redis-cli -s "$test_dir/test.sock" shutdown nosave
```

In the injected fetch implementation, parse JSON from the request body. Pass each command element as a distinct argument to redis-cli and return its integer output in `Response.json({result: value})`. Exercise 25 accepted simultaneous timestamps, the 26th rejection, a calendar-hour boundary, and exactly 60 minutes later.
