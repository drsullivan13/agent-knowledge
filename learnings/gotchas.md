# Gotchas & Edge Cases

Entries are appended by agents as they encounter footguns and edge cases.

---

## Core Data inferred migration can erase unknown entities
**Date:** 2026-09-21
**Context:** Swift/Core Data programmatic model compatibility
**Tags:** swift, core-data, migration, schema, persistence, data-loss

### Problem / Observation

Opening a SQLite store created by an unrelated model with both automatic
migration and inferred mapping enabled succeeded instead of rejecting the
unknown schema. Core Data inferred a migration to the current model and removed
the unknown entity and its rows.

### Resolution / Insight

If an app ships only one model version and has no reviewed migration path,
disable automatic and inferred migrations. An incompatible store then fails
with Cocoa error 134100 and remains unchanged. Re-enable migration only after
shipping retained versioned models and an explicit mapping strategy.

### Commands / Code

```swift
description.setOption(
    false as NSNumber,
    forKey: NSMigratePersistentStoresAutomaticallyOption
)
description.setOption(
    false as NSNumber,
    forKey: NSInferMappingModelAutomaticallyOption
)
```

Test this by creating a temporary store with a different entity, asserting that
the production container fails to open it, then reopening it with the original
model and verifying the sentinel row remains.

---

## Droid reports duplicate skills when `.factory` links back to `.agents`
**Date:** 2026-09-05
**Context:** Factory Droid 0.213.0 personal skill discovery
**Tags:** factory, droid, skills, diagnostics, symlinks, configuration

### Problem / Observation

`/diagnostics` showed 50 configuration issues, and `droid doctor --config`
reported `configuration.skill-collision` for personal skills. The same skills
were discoverable under `~/.agents/skills` and `~/.factory/skills`. Most
Factory entries were symlinks back into `~/.agents/skills`; the remaining
entries were duplicate directories. Droid treats these as same-level
collisions even when the files are identical.

### Resolution / Insight

Keep one personal installation of each skill. When `~/.agents/skills` is the
cross-agent canonical location, archive the colliding `~/.factory/skills`
entries and leave Factory-only skills in place. Moving entries to a timestamped
backup is reversible and does not alter the canonical skills.

### Commands / Code

```bash
droid doctor --config --json

python3 - <<'PY'
from pathlib import Path
from datetime import datetime, timezone
import shutil

factory = Path.home() / ".factory/skills"
agents = Path.home() / ".agents/skills"
backup = Path.home() / ".factory/skill-backups" / (
    datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%SZ")
    + "-duplicate-personal-skills"
)
collisions = [
    path for path in factory.iterdir()
    if (agents / path.name / "SKILL.md").exists()
    and (path / "SKILL.md").exists()
]
backup.mkdir(parents=True)
for path in collisions:
    shutil.move(str(path), str(backup / path.name))
PY

droid doctor --config
```

## Skills must live in global skill dirs
**Date:** 2026-02-07
**Context:** Factory skills configuration
**Tags:** skills, factory, configuration, droids, agents

### Problem / Observation
Skills were mistakenly created inside a project repo under `.factory/droids` or `.claude/agents`, which are for droids/agents rather than skills.

### Resolution / Insight
Create skills only in the global root skill directories (e.g., `~/.factory/skills` and `~/.claude/skills`) so they are discoverable and loaded correctly.

---

## macOS tempfile paths can flip between /var and /private/var
**Date:** 2026-03-15
**Context:** Python pathlib + macOS temp dirs
**Tags:** macos, pathlib, tempfile, symlink, tests

### Problem / Observation
On macOS, `tempfile.TemporaryDirectory()` often returns a `/var/...` path, but calling `Path.resolve()` converts it to `/private/var/...` because `/var` is a symlink. String-equality assertions then fail even when both paths reference the same location.

### Resolution / Insight
Avoid forcing `resolve()` on caller-provided temp paths when exact string preservation matters (for env vars/log outputs), or normalize both sides with `os.path.realpath()`/`Path.resolve()` in tests before asserting.

### Commands / Code
```python
def apply_live_defaults(secret_dir: Path = _project_root() / ".secrets") -> dict[str, Any]:
    # Keep caller-provided path form (don't call secret_dir.resolve())
    private_key_path = secret_dir / "kalshi_private_key.key"
```

---

## Kalshi event lookups nest gas markets under `event.markets`
**Date:** 2026-05-16
**Context:** kalshi-agent gas market diagnostics
**Tags:** kalshi, gas, api, events, diagnostics, lambda

### Problem / Observation

`get_event(event_ticker, with_nested_markets=True)` can return a successful payload while the market list is nested under `payload["event"]["markets"]` rather than top-level `payload["markets"]`. A probe that only reads the top-level key will report `count=0` even though the event has active markets.

### Resolution / Insight

When building diagnostics, extract markets from both shapes. Also infer the event ticker from a returned market ticker (for example `KXAAAGASW-26MAY18-4.520` → `KXAAAGASW-26MAY18`) before event lookup; date-derived tickers can be wrong on non-release days.

### Commands / Code

```python
def _extract_markets(payload):
    raw = []
    if isinstance(payload, Mapping):
        raw = payload.get("markets", [])
        if not raw and isinstance(payload.get("event"), Mapping):
            raw = payload["event"].get("markets", [])
    return [market for market in raw if isinstance(market, Mapping)] if isinstance(raw, list) else []
```

```bash
python3 -m kalshi_agent.gas_market_probe
KALSHI_LAMBDA_GAS_MODE=market_probe python3 -m kalshi_agent.lambda_gas_runner
```

---

## Latest AMI data sources can force unrelated EC2 replacement in Lambda-only Terraform plans
**Date:** 2026-05-16
**Context:** Terraform AWS EC2 + Lambda migration
**Tags:** terraform, aws, ec2, ami, lambda, plan, deployment

### Problem / Observation

Adding opt-in Lambda resources and running `terraform plan -var='enable_lambda_gas_runner=true'` unexpectedly proposed `-/+` replacement of an existing EC2 instance because `data.aws_ami.amazon_linux_2023` had drifted to a newer AMI. This can mask otherwise safe Lambda-only plans and risks replacing an unrelated long-running host.

### Resolution / Insight

For existing singleton EC2 hosts whose AMI should not roll on unrelated applies, add `lifecycle { ignore_changes = [ami] }` or pin the AMI explicitly. Re-run both default and feature-enabled plans; the expected safe shape is no changes by default and only Lambda/IAM/Scheduler resources added when enabled.

### Commands / Code

```hcl
resource "aws_instance" "trading_agent" {
  ami = data.aws_ami.amazon_linux_2023.id

  lifecycle {
    ignore_changes = [ami]
  }
}
```

```bash
terraform -chdir=infra plan -no-color
terraform -chdir=infra plan -no-color \
  -var='enable_lambda_gas_runner=true' \
  -var='lambda_image_tag=dummy-lambda-gas-runner'
```

```python
self.assertEqual(os.path.realpath(actual), os.path.realpath(expected))
```

---

## Multi-city walk-forward probes can hit Kalshi historical read timeouts
**Date:** 2026-03-15
**Context:** kalshi-agent backtest tuning probes
**Tags:** kalshi, backtest, walkforward, timeout, diagnostics

### Problem / Observation
`python -m kalshi_agent.backtest_walkforward_probe` with long date ranges and multiple cities can fail with `TimeoutError: The read operation timed out` while fetching historical event payloads from Kalshi.

### Resolution / Insight
For tuning and regression comparisons, run a stable single-city baseline command (e.g., `NYC`) first, then use explicit strict-vs-tuned risk overrides to prove throughput deltas. Use multi-city backtest diagnostics on the lighter `backtest_probe` command for blocker analysis.

### Commands / Code
```bash
# Stable tuning baseline (single city)
KALSHI_MOCK_MODE=true python3 -m kalshi_agent.backtest_walkforward_probe \
  --start-date 2025-01-01 --end-date 2025-06-01 --cities NYC --compact

# Strict-vs-tuned comparison without editing config files
KALSHI_MOCK_MODE=true python3 -m kalshi_agent.backtest_walkforward_probe \
  --start-date 2025-01-01 --end-date 2025-06-01 --cities NYC --compact \
  --risk-min-entry-price-probability 0.05 --risk-max-entry-price-probability 0.90 \
  --risk-min-model-probability 0.52 --risk-max-model-probability 0.98 \
  --risk-max-bid-ask-spread-probability 0.08 --risk-min-book-depth-contracts 20

# Multi-city blocker analysis with diagnostics (faster than walk-forward)
KALSHI_MOCK_MODE=true python3 -m kalshi_agent.backtest_probe \
  --start-date 2025-01-01 --end-date 2025-04-01 \
  --cities NYC,CHI,LAX,MIA,AUS --max-events-per-city 35 \
  --target-modeled-events-per-city 8 --max-markets-to-price 4 --diagnostics
```

---

## Short single-city backtest probes can be blocked by entry price bounds
**Date:** 2026-03-15
**Context:** kalshi-agent backtest probe diagnostics
**Tags:** kalshi, backtest, diagnostics, risk-gates, entry-price

### Problem / Observation
On `python3 -m kalshi_agent.backtest_probe --start-date 2025-03-01 --end-date 2025-04-01 --cities NYC --diagnostics`, changing `TemperatureForecaster` EWMA/trend weights and `RollingErrorCalibrator` sigma behavior did not move trade count off zero. Diagnostics stayed dominated by `entry_price_out_of_bounds` and `rank_cutoff`.

### Resolution / Insight
If diagnostics are dominated by entry bounds, forecast tuning alone is often insufficient. Check entry snapshot sourcing and entry-price risk bounds before iterating on forecaster parameters.

### Commands / Code
```bash
python3 -m kalshi_agent.backtest_probe \
  --start-date 2025-03-01 --end-date 2025-04-01 --cities NYC --diagnostics
```

---

## Backtest entry snapshots should use ask (not midpoint) for YES taker fills
**Date:** 2026-03-15
**Context:** kalshi-agent weather backtest pricing accuracy
**Tags:** kalshi, backtest, entry-price, bid-ask, taker, pnl

### Problem / Observation
`_extract_entry_snapshot_from_candles()` used `(bid + ask) / 2` when both quotes existed. But `PaperTrader.place_yes_order()` models a taker YES buy, so executable cost should be the ask side. Midpoint pricing can admit unrealistic candidates (especially very wide spreads) and distort short-window autotune outcomes.

### Resolution / Insight
Use ask as `entry_probability` when bid+ask are present, still recording spread/depth for risk filters. Also avoid truthy `or` fallback for numeric fields (`0.0` is falsy) by selecting the first non-`None` parsed value.

### Commands / Code
```python
def _first_non_none(*values: float | None) -> float | None:
    for value in values:
        if value is not None:
            return value
    return None

bid = _first_non_none(_quote_value(yes_bid, "open"), _quote_value(yes_bid, "close"))
ask = _first_non_none(_quote_value(yes_ask, "open"), _quote_value(yes_ask, "close"))

if bid is not None and ask is not None and bid > 0.0 and ask > 0.0:
    return MarketPricingSnapshot(
        entry_probability=_clamp_probability(ask),
        bid_ask_spread_probability=max(0.0, ask - bid),
        available_depth_contracts=depth,
        source=source,
    )
```

---

## NCEI daily summary fetches should be batched per year
**Date:** 2026-03-15
**Context:** kalshi-agent NCEI historical backtest integration
**Tags:** ncei, noaa, backtest, pagination, limits, historical-data

### Problem / Observation
NOAA NCEI `cdo-web/api/v2/data` can return only up to `limit=1000` rows per request. Pulling 5-10 years of `TMAX/TMIN` in one request can silently underfetch historical temperature rows.

### Resolution / Insight
Batch `get_daily_summaries()` calls by calendar year, merge rows, then dedupe by observed date. This keeps each request under the row cap and consistently retrieves month-matched history for empirical distributions.

### Commands / Code
```python
for year in range(history_start.year, history_end.year + 1):
    year_start = max(history_start, date(year, 1, 1))
    year_end = min(history_end, date(year, 12, 31))
    payload = ncei.get_daily_summaries(
        station_id=station_id,
        start_date=year_start.isoformat(),
        end_date=year_end.isoformat(),
        data_types=("TMAX", "TMIN"),
        units="standard",
        limit=1000,
    )
```

---

## Kalshi `get_markets` can reject `status=active` on some environments
**Date:** 2026-03-15
**Context:** kalshi-agent live trading loop market scan
**Tags:** kalshi, api, markets, live-execution, error-handling

### Problem / Observation
Calling `GET /markets` with `status=active` may return HTTP 400 (`invalid status filter`) depending on API environment/cluster behavior.

### Resolution / Insight
Treat this as a recoverable API error in the trading loop: log the failure for that cycle and continue to the next poll interval without crashing or committing partial trade state.

### Commands / Code
```bash
KALSHI_MOCK_MODE=true POLL_INTERVAL_SECONDS=1 KALSHI_MAX_CYCLES=2 python3 -m kalshi_agent
```

```python
try:
    active_markets = kalshi.get_markets(status="active", limit=1000)
except TransportError as exc:
    # Log and continue next cycle
    print({"api_error": str(exc)})
```

---

## Kalshi order placement/cancel endpoints are portfolio-scoped
**Date:** 2026-03-15
**Context:** kalshi-agent live execution + monitoring milestone
**Tags:** kalshi, api, orders, transport, delete, compatibility

### Problem / Observation
Older client code used `POST /markets/{ticker}/orders` for placement and `POST /portfolio/orders/{id}/cancel` for cancel. Current Kalshi docs use portfolio-scoped endpoints and DELETE for cancel.

### Resolution / Insight
Use `POST /trade-api/v2/portfolio/orders` with `ticker` in body for placement, and `DELETE /trade-api/v2/portfolio/orders/{order_id}` for cancel. Add a `delete()` method to the shared transport protocol/implementation and normalize `status="active"` to `"open"` for market listing with a 400 fallback retry that omits status.

### Commands / Code
```python
# placement
url = f"{base_url}/portfolio/orders"
headers = signer.headers_for("POST", url)
transport.post(url, headers=headers, body={"ticker": ticker, ...})

# cancel
url = f"{base_url}/portfolio/orders/{order_id}"
headers = signer.headers_for("DELETE", url)
transport.delete(url, headers=headers)
```

```python
def _normalize_market_status(status: str) -> str:
    return "open" if status.strip().lower() == "active" else status.strip().lower()

try:
    return transport.get(".../markets", params={"status": _normalize_market_status(status)})
except TransportError as exc:
    if status and "HTTP 400" in str(exc):
        return transport.get(".../markets", params={"limit": limit})
    raise
```

---

## BLS release schedule times must be converted from US/Eastern with DST awareness
**Date:** 2026-03-22
**Context:** CPI release scheduler activation windows
**Tags:** bls, scheduler, timezone, dst, utc, polling

### Problem / Observation
BLS schedule rows are published in Eastern Time, and treating parsed `8:30 AM` as fixed UTC-5 caused wrong activation windows after the DST switch (e.g., March releases should map to 12:30 UTC, not 13:30 UTC).

### Resolution / Insight
Interpret parsed BLS schedule datetimes as `America/New_York` and convert to UTC with `zoneinfo`. Compute active windows from that UTC instant (`release - offset` to `release + edge_decay`) so polling cadence stays correct year-round.

### Commands / Code
```python
from datetime import UTC
from zoneinfo import ZoneInfo

eastern = ZoneInfo("America/New_York")
release_et = parsed_release_naive.replace(tzinfo=eastern)
release_utc = release_et.astimezone(UTC)
```

---

## Python signal handlers + long `time.sleep()` can delay shutdown indefinitely
**Date:** 2026-03-15
**Context:** kalshi-agent trading loop graceful shutdown
**Tags:** python, signals, sleep, graceful-shutdown, sigint, sigterm

### Problem / Observation
Installing SIGINT/SIGTERM handlers that only set a shutdown flag does not guarantee an immediate exit when the loop is in a long `time.sleep()` call. The process can remain blocked for the full poll interval.

### Resolution / Insight
Use chunked sleep (`<=1s`) and re-check the shutdown flag between chunks. This lets signal handlers request shutdown while preserving "finish current cycle" semantics and exiting promptly after the cycle or current sleep chunk.

### Commands / Code
```python
def _sleep_until_next_cycle(self) -> None:
    remaining = max(0.0, float(self.poll_interval_seconds))
    while remaining > 0.0 and not self.shutdown_requested:
        chunk = min(remaining, 1.0)
        self.sleep_fn(chunk)
        remaining -= chunk
```

```python
def _handle_shutdown(signum: int, _frame: Any) -> None:
    runner.request_shutdown(signal.Signals(signum).name)
```

---

## Terraform `templatefile` needs `$${VAR}` for literal shell expansion
**Date:** 2026-03-15
**Context:** Terraform EC2 user_data templates (`.tftpl`)
**Tags:** terraform, templatefile, user-data, bash, escaping

### Problem / Observation
In a Terraform `templatefile`, plain `${...}` is parsed as Terraform interpolation. Shell expressions like `${SECRET_JSON}` or `${ECR_REPOSITORY_URL%%/*}` inside user data can break rendering or resolve unexpectedly.

### Resolution / Insight
Use Terraform placeholders only for values you want injected from HCL (for example `${aws_region}`), and escape runtime shell expansion as `$${...}` so the rendered script keeps `${...}` for bash.

### Commands / Code
```hcl
user_data = templatefile("${path.module}/user_data.sh.tftpl", {
  aws_region = "us-east-1"
})
```

---

## Walk-forward probes can appear hung when each backtest run re-fetches uncached data
**Date:** 2026-03-21
**Context:** kalshi-agent comprehensive walk-forward validation
**Tags:** kalshi, walkforward, backtest, cache, runtime, ncei

### Problem / Observation
`backtest_walkforward_probe` over a 6+ month range repeatedly timed out (>5 minutes) even for tiny windows because each window executes multiple backtests, and uncached event/candle lookups (plus NCEI history fetches) made each run very slow.

### Resolution / Insight
Use a dedicated walk-forward cache DB with a stable cache namespace, run walk-forward in cache-only mode (skip live fetches on cache miss), and disable NCEI history inside walk-forward train/validation configs. This made full 180-day walk-forward runs complete within the command budget and allowed threshold verification.

### Commands / Code
```python
# walkforward.py
backtest_cache = BacktestCache(
    db_path=_project_root() / "data" / "walkforward_backtest_cache.db",
    schema_version=BACKTEST_CACHE_SCHEMA_VERSION,
    config_hash="walkforward-replay-v1",
)

# pass cache_only=True into sweep/holdout weather backtests
```

```bash
python3 -m kalshi_agent.backtest_walkforward_probe \
  --start-date 2025-09-17 --end-date 2026-03-15 \
  --dimension-sweep --max-markets-options 1 --confidence-bounds 0.10-0.12 \
  --disable-rank-cutoff-deep-sweep --disable-rank-cutoff-targeted-band-sweep \
  --disable-rank-cutoff-auto-promote-deep --top-candidates 1 --leaderboard-size 1 \
  --holdout-min-train-trades 1 --holdout-min-validation-trades 1 \
  --allow-negative-validation-pnl --compact --with-ci
```

```bash
AWS_REGION="${aws_region}"              # Terraform variable replacement
SECRET_JSON="$(aws ... --region "$${AWS_REGION}")"  # Literal bash expansion
ECR_REGISTRY="$(echo "$${ECR_REPOSITORY_URL}" | cut -d/ -f1)"
```

---

## Default VPC subnet ordering can pick an AZ that rejects `t3.micro`
**Date:** 2026-03-17
**Context:** Terraform EC2 deployment in fresh AWS accounts
**Tags:** terraform, aws, ec2, subnet, availability-zone, instance-type

### Problem / Observation
Using `subnet_id = sort(data.aws_subnets.default_vpc.ids)[0]` selected `us-east-1e` in one account. `terraform apply` then failed with EC2 `RunInstances` 400: `Unsupported: Your requested instance type (t3.micro) is not supported in your requested Availability Zone`.

### Resolution / Insight
Select the subnet from AZs that currently offer the desired instance type. In Terraform, query `aws_ec2_instance_type_offerings` for `t3.micro`, filter default VPC subnets by those AZs, and pick from that filtered list.

### Commands / Code
```hcl
data "aws_ec2_instance_type_offerings" "t3_micro" {
  location_type = "availability-zone"
  filter {
    name   = "instance-type"
    values = ["t3.micro"]
  }
}

data "aws_subnets" "default_vpc_t3_supported" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
  filter {
    name   = "availability-zone"
    values = sort(data.aws_ec2_instance_type_offerings.t3_micro.locations)
  }
}

resource "aws_instance" "trading_agent" {
  instance_type = "t3.micro"
  subnet_id     = sort(data.aws_subnets.default_vpc_t3_supported.ids)[0]
}
```

---

## Apple Silicon ECR image can crash on EC2 amd64 with `exec format error`
**Date:** 2026-03-17
**Context:** Docker/ECR deployment for kalshi-agent on EC2 Amazon Linux 2023
**Tags:** docker, ecr, ec2, arm64, amd64, buildx, exec-format

### Problem / Observation
After deploy, `docker ps` on EC2 showed container repeatedly restarting. `docker logs` showed `exec /usr/local/bin/python: exec format error`. The image had been pushed from a macOS Apple Silicon host as `linux/arm64`, but EC2 host architecture was `linux/amd64`.

### Resolution / Insight
Rebuild and push explicitly for `linux/amd64` using `docker buildx`, then rerun the EC2 bootstrap/user-data script (or recreate container) so EC2 pulls the corrected image.

### Commands / Code
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 319025930540.dkr.ecr.us-east-1.amazonaws.com
docker buildx build --platform linux/amd64 \
  -t 319025930540.dkr.ecr.us-east-1.amazonaws.com/kalshi-agent:latest \
  --push /Users/dansullivan/workspace/kalshi-agent

ssh -i /Users/dansullivan/workspace/kalshi-agent/.secrets/ec2_key ec2-user@<ec2-ip> \
  'sudo bash /var/lib/cloud/instance/scripts/part-001'

ssh -i /Users/dansullivan/workspace/kalshi-agent/.secrets/ec2_key ec2-user@<ec2-ip> \
  "docker ps --format 'table {{.Names}}\t{{.Status}}'"
```

---

## EC2 `describe-instances` may not expose EBS encryption field reliably
**Date:** 2026-03-18
**Context:** AWS CLI verification after Terraform EC2 replacement
**Tags:** aws, ec2, ebs, encryption, verification, cli

### Problem / Observation
After replacing an EC2 instance with an encrypted root volume, `aws ec2 describe-instances --query 'Reservations[].Instances[].BlockDeviceMappings[].Ebs.Encrypted'` returned `[]` even though the volume was attached and encrypted.

### Resolution / Insight
Use `describe-instances` to get the root `VolumeId`, then verify encryption via `aws ec2 describe-volumes --query 'Volumes[].Encrypted'`.

### Commands / Code
```bash
VOL_ID=$(aws ec2 describe-instances --region us-east-1 \
  --filters Name=tag:Project,Values=kalshi-agent Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].BlockDeviceMappings[].Ebs.VolumeId' --output text)

aws ec2 describe-volumes --region us-east-1 --volume-ids "$VOL_ID" \
  --query 'Volumes[].Encrypted' --output text
```

---

## Terraform EC2 `user_data` updates may not recreate instances
**Date:** 2026-03-18
**Context:** Terraform AWS EC2 deploys with bootstrap scripts
**Tags:** terraform, aws, ec2, user-data, replacement, deployment

### Problem / Observation
Changing `aws_instance.user_data` updated the instance in-place and did not recreate it. The running container kept using old bootstrap behavior (old image tag/env values), even though Terraform apply succeeded.

### Resolution / Insight
Set `user_data_replace_on_change = true` on `aws_instance` so future `user_data` diffs force replacement. If user_data already changed before this flag was enabled, make one more user_data edit and apply again to trigger replacement.

### Commands / Code
```hcl
resource "aws_instance" "trading_agent" {
  # ...
  user_data_replace_on_change = true
  user_data = templatefile("${path.module}/user_data.sh.tftpl", {
    # ...
  })
}
```

```bash
cd /Users/dansullivan/workspace/kalshi-agent/infra
terraform apply -auto-approve
```

---

## Slack webhooks can return plain-text `ok`, which breaks strict JSON transport parsing
**Date:** 2026-03-18
**Context:** kalshi-agent monitoring alerts on EC2
**Tags:** slack, webhook, json, urllib, transport, monitoring, ec2

### Problem / Observation

Triggering `AlertDispatcher.send_daily_summary()` from the running EC2 container returned `{"channel":"file","sent":false,...}` with `Invalid JSON response ...` even though the webhook endpoint accepted the request.

### Resolution / Insight

Slack incoming webhooks commonly return HTTP 200 with plain-text `ok`, not JSON. A transport layer that always JSON-decodes response bodies can raise false failures for successful Slack sends. For live validation, verify by issuing a direct POST from inside the EC2 container and checking `200` + `ok`.

### Commands / Code

```bash
ssh -i /Users/dansullivan/workspace/kalshi-agent/.secrets/ec2_key ec2-user@<ec2-ip> \
  "docker exec kalshi-agent python -c 'import json; from kalshi_agent.monitoring.alerts import AlertDispatcher; print(AlertDispatcher().send_daily_summary({\"source\":\"manual\"}))'"

ssh -i /Users/dansullivan/workspace/kalshi-agent/.secrets/ec2_key ec2-user@<ec2-ip> \
  "docker exec kalshi-agent python -c 'import json, os, urllib.request; u=os.environ[\"SLACK_WEBHOOK_URL\"]; d=json.dumps({\"text\":\"ec2 webhook validation\"}).encode(); r=urllib.request.urlopen(urllib.request.Request(u,data=d,headers={\"Content-Type\":\"application/json\"},method=\"POST\"),timeout=10); print(r.status); print(r.read().decode())'"
```

---

## Terraform destroy can fail on non-empty ECR repositories
**Date:** 2026-03-17
**Context:** Terraform AWS teardown for kalshi-agent live-validation cleanup
**Tags:** terraform, aws, ecr, destroy, teardown, repository-not-empty

### Problem / Observation

`terraform destroy -auto-approve` failed after tearing down most resources with `RepositoryNotEmptyException` on `aws_ecr_repository` because the repo still contained tagged images.

### Resolution / Insight

When `force_delete` is not enabled on the ECR repository resource, explicitly delete all image digests first (`aws ecr batch-delete-image`) and rerun `terraform destroy`.

### Commands / Code

```bash
# 1) Remove all image digests from the repo
for digest in $(aws ecr list-images --repository-name kalshi-agent --query 'imageIds[*].imageDigest' --output text | tr '\t' '\n' | sort -u); do
  aws ecr batch-delete-image --repository-name kalshi-agent --image-ids imageDigest="$digest"
done

# 2) Retry destroy
cd /Users/dansullivan/workspace/kalshi-agent/infra && terraform destroy -auto-approve
```

## Terraform destroy may leave a Secrets Manager secret in a recovery window
**Date:** 2026-09-05
**Context:** kalshi-agent AWS teardown with Terraform
**Tags:** terraform, aws, secretsmanager, ecr, destroy, teardown, recovery-window

### Problem / Observation

`terraform destroy` removed the managed resources but left the Secrets Manager secret scheduled for deletion. The ECR repository also blocked teardown until its image manifests were deleted because the repository did not enable `force_delete`.

### Resolution / Insight

For a teardown where the stored credentials must be purged immediately, delete all ECR image digests first, retry Terraform, then force-delete the Secrets Manager secret without a recovery window. These operations are irreversible, so use them only after confirming the exact account and resource scope.

### Commands / Code
```bash
# Delete all image manifests from the Terraform-managed repository.
digests=$(aws ecr list-images --region us-east-1 --repository-name kalshi-agent \
  --filter tagStatus=ANY --query 'imageIds[*].imageDigest' --output text |
  tr '\t' '\n' | awk 'NF' | sort -u)
while IFS= read -r digest; do
  aws ecr batch-delete-image --region us-east-1 --repository-name kalshi-agent \
    --image-ids imageDigest="$digest"
done <<< "$digests"

# Retry the Terraform teardown.
terraform -chdir=infra destroy -auto-approve

# Purge a secret that Terraform only scheduled for deletion.
aws secretsmanager delete-secret --region us-east-1 \
  --secret-id kalshi-agent/credentials --force-delete-without-recovery
```

---

## Terraform apply can fail after restoring a Secrets Manager secret unless it is imported
**Date:** 2026-03-22
**Context:** kalshi-agent EC2 deployment (Terraform + Secrets Manager)
**Tags:** terraform, aws, secretsmanager, import, state, ec2, deployment

### Problem / Observation

`terraform apply` failed creating `aws_secretsmanager_secret.kalshi_agent_credentials` with `InvalidRequestException` when the secret name was scheduled for deletion. After `restore-secret`, a second `terraform apply` failed with `ResourceExistsException` because the secret existed in AWS but was not in Terraform state.

### Resolution / Insight

Cancel deletion first, then import the restored secret into Terraform state before re-applying. Without the import step, Terraform repeatedly tries to create a secret that already exists.

### Commands / Code

```bash
aws secretsmanager restore-secret --region us-east-1 --secret-id kalshi-agent/credentials
terraform -chdir="/Users/dansullivan/workspace/kalshi-agent/infra" import \
  aws_secretsmanager_secret.kalshi_agent_credentials \
  kalshi-agent/credentials
terraform -chdir="/Users/dansullivan/workspace/kalshi-agent/infra" apply -auto-approve
```

---

## Argparse help strings treat `%` as interpolation placeholders
**Date:** 2026-03-21
**Context:** Python argparse CLI flags
**Tags:** python, argparse, cli, formatting, help-text

### Problem / Observation

`python3 -m kalshi_agent.backtest_probe --help` crashed with:
`ValueError: unsupported format character 'b' (0x62)` after adding help text that included `95% bootstrap ...`.

### Resolution / Insight

`argparse` uses old-style `%` formatting for help text internally. Literal percent signs must be escaped as `%%` in `help=` strings.

### Commands / Code

```python
parser.add_argument(
    "--with-ci",
    action="store_true",
    help="Compute 95%% bootstrap confidence intervals for PnL, Sharpe, win rate, and Brier",
)
```

```bash
python3 -m kalshi_agent.backtest_probe --help
```

---

## BLS CPI release HTML keeps key metrics split across two `<pre>` blocks
**Date:** 2026-03-21
**Context:** kalshi-agent CPI parser implementation
**Tags:** bls, cpi, html, parser, regex, fixtures

### Problem / Observation

The BLS CPI release page (`/news.release/cpi.nr0.htm`) has multiple `<pre>` blocks. The first block has the headline CPI-U/Core MoM and YoY percentages, but the CPI-U index level is in a later "Not seasonally adjusted CPI measures" block. Parsing only the first block misses the index level. Also, archive pages are easiest to source from `/bls/news-release/cpi.htm`, not `cpi.toc.htm`.

### Resolution / Insight

Extract all `<pre>` blocks, parse MoM/YoY from the first summary block, and parse CPI-U `index level of ...` from the combined pre text (or explicitly second block). Use archived fixtures from `/news.release/archives/cpi_<MMDDYYYY>.htm` for multi-month coverage.

### Commands / Code

```python
pre_blocks = re.findall(r"<pre[^>]*>(.*?)</pre>", html_text, re.I | re.S)
summary_text = normalize(pre_blocks[0])
all_pre_text = " ".join(normalize(block) for block in pre_blocks)

# summary metrics
re.search(r"CPI-U\)\s+(?P<change>.+?)\s+on a seasonally adjusted basis", summary_text, re.I)

# index level metric
re.search(r"CPI-U\).*?index\s+level\s+of\s+(?P<value>[0-9]+(?:\.[0-9]+)?)", all_pre_text, re.I)
```

```bash
# discover archive links and fetch fixtures
python3 - <<'PY'
import re, urllib.request
html = urllib.request.urlopen("https://www.bls.gov/bls/news-release/cpi.htm").read().decode("utf-8", "replace")
print(sorted(set(re.findall(r"/news.release/archives/cpi_\d+\.htm", html)))[:5])
PY
```

---

## AAA national average text may include header labels between `Regular` and the first price
**Date:** 2026-03-21
**Context:** kalshi-agent AAA gas parser
**Tags:** aaa, gas, parser, regex, html, fixtures

### Problem / Observation

A parser regex that expected `Regular` immediately followed by a dollar price failed on synthetic and real AAA table layouts where grade headers (e.g., `Mid-Grade`, `Premium`) appear between `Regular` and the first numeric cell.

### Resolution / Insight

Use two-step extraction on normalized text: first match the `National average gas prices` section marker, then search for the first 3-decimal price within a bounded window after the marker. Keep a separate higher-priority pattern for `Today’s AAA National Average $X.XXX`.

### Commands / Code

```python
text = normalize_html_to_text(html_text)

primary = re.search(r"today(?:’|')s\s+aaa\s+national\s+average\s+\$?\s*(\d+\.\d{3})", text, re.I)
if primary:
    return float(primary.group(1))

marker = re.search(r"national\s+average\s+gas\s+prices", text, re.I)
if marker:
    window = text[marker.end(): marker.end() + 1000]
    first_price = re.search(r"\$?\s*(\d+\.\d{3})", window)
    if first_price:
        return float(first_price.group(1))
```

---

## `AlertDispatcher` custom transports must implement `post`, not `post_json`
**Date:** 2026-03-22
**Context:** kalshi-agent monitoring user-testing probes
**Tags:** python, testing, alerts, transport, slack, kalshi

### Problem / Observation

An ad-hoc validation probe for Slack profit-projection text instantiated `AlertDispatcher` with a custom capture transport that only exposed `post_json(...)`. The probe then failed with `IndexError: list index out of range` because no transport call was recorded.

### Resolution / Insight

`AlertDispatcher._post_webhook()` uses `transport.post(url, headers=..., body=...)` whenever a custom transport is supplied and it is not an `UrllibTransport`. For local/user-testing probes, the fake transport must implement `post(...)`; implementing only `post_json(...)` will silently miss the webhook call.

### Commands / Code

```python
from kalshi_agent.monitoring.alerts import AlertDispatcher


class CaptureTransport:
    def __init__(self):
        self.calls = []

    def post(self, url, headers=None, body=None):
        self.calls.append({"url": url, "headers": headers, "body": body})
        return {"status": 200, "body": "ok"}


transport = CaptureTransport()
dispatcher = AlertDispatcher(webhook_url="https://example.invalid/webhook", transport=transport)
dispatcher.send_daily_summary({...})
print(transport.calls[0]["body"]["text"])
```

---

## Crypto backtest scrutiny must validate window slicing, no-lookahead lags, and hedged aggregate fields
**Date:** 2026-04-04
**Context:** kalshi-agent crypto execution-aware backtest scrutiny
**Tags:** crypto, backtest, scrutiny, family-window, lookahead, hedging, ledgers

### Problem / Observation

The execution-aware crypto backtest milestone passed its feature tests while still hiding four audit-grade bugs: same-family multi-window archives were evaluated by `family_id` only, `missed_exit` rows realized quoted exits that never filled, cycle ledgers could attach a future external-reference tick (negative `reference_alignment_lag_ms`), and hedged trade rows copied top-level fill/exit fields from the primary leg only.

### Resolution / Insight

Do not treat passing backtest tests as sufficient here. Validate/fix the engine against three invariants:
1. archive rows must be filtered by both `family_id` **and** the current window bounds before replay;
2. decision context must never use a future reference row (`reference_alignment_lag_ms` should stay non-negative or the slice must be downgraded/skipped);
3. hedged trade-level aggregates must either sum across legs or be explicitly defined as leg-specific fields, and `missed_exit` must remain unexecuted/open (or use a declared settlement fallback) rather than realizing quoted PnL.

### Commands / Code

```bash
python3 -m pytest tests/test_crypto_backtest_core.py tests/test_crypto_execution_model.py tests/test_crypto_hedge_accounting.py -v --tb=short
```

```python
# Family-window replay must use window-scoped rows, not the whole family archive.
window_rows = [
    row for row in family_rows
    if window_start_utc <= row_timestamp(row) < window_end_utc
]

# Decision context should never look ahead.
assert cycle_row["reference_alignment_lag_ms"] is None or cycle_row["reference_alignment_lag_ms"] >= 0

# Hedged trade aggregates should reconcile from leg rows.
assert trade_row["contracts_filled"] == sum(leg["contracts_filled"] for leg in trade_row["legs"])

# Missed exits should not realize quoted prices unless a declared fallback executed.
if trade_row["exit_mode"] == "missed_exit":
    assert trade_row["fill_basis"] == "none"
    assert trade_row["net_pnl_usd"] in (None, 0.0)
```

```bash
python3 - <<'PY'
from kalshi_agent.monitoring.alerts import AlertDispatcher

class CaptureTransport:
    def __init__(self):
        self.calls = []
    def post(self, url, headers=None, body=None):
        self.calls.append({"url": url, "headers": headers, "body": body})
        return {"status": 200, "body": "ok"}

transport = CaptureTransport()
dispatcher = AlertDispatcher(webhook_url="https://example.invalid/webhook", transport=transport)
dispatcher.send_daily_summary({"alert_type": "strategy_event", "event_type": "paper_trade"})
print(transport.calls[0]["body"]["text"])
PY
```

```bash
curl -sSL "https://gasprices.aaa.com/" -o /tmp/aaa_live.html
curl -sSL "https://web.archive.org/web/20250115000000/https://gasprices.aaa.com/" -o /tmp/aaa_wayback.html
rg -n "Today.?s AAA National Average|National average gas prices|\$[0-9]+\.[0-9]{3}" /tmp/aaa_*.html
```

---

## BLS CPI pages expose release time as an embargo line, not `For release ...`
**Date:** 2026-03-22
**Context:** kalshi-agent historical archive collection
**Tags:** bls, cpi, html, timestamp, parsing

### Problem / Observation

Historical BLS CPI HTML fixtures did not include the expected `For release ...` sentence. Release time instead appeared as an embargo header line like `Transmission of material in this release is embargoed until 8:30 a.m. (ET) Tuesday, January 13, 2026`, causing timestamp extraction to fail.

### Resolution / Insight

Extract timestamp from the generic time/date pattern (`8:30 a.m. (ET) ... Month DD, YYYY`) regardless of leading phrase, then convert from `America/New_York` to UTC.

### Commands / Code

```python
_BLS_RELEASE_PATTERN = re.compile(
    r"(?P<hour>\d{1,2}):(?P<minute>\d{2})\s*"
    r"(?P<ampm>a\.m\.|p\.m\.)\s*\(ET\),?\s*"
    r"(?:[A-Za-z]+,\s*)?"
    r"(?P<month>[A-Za-z]+)\s+(?P<day>\d{1,2}),\s*(?P<year>\d{4})",
    re.IGNORECASE,
)

local_dt = datetime(..., tzinfo=ZoneInfo("America/New_York"))
release_utc = local_dt.astimezone(UTC)
```

```bash
rg -n "Transmission of material in this release is embargoed|8:30 a\.m\. \(ET\)" tests/fixtures/bls_cpi_*.html
```

---

## Release backtest replays should use `price_previous_dollars` for consensus
**Date:** 2026-03-22
**Context:** kalshi-agent data-release backtester
**Tags:** kalshi, backtest, orderbook, consensus, replay, cpi, gas

### Problem / Observation

Historical candlestick snapshots often had `yes_bid_close_dollars=0.0` and `yes_ask_close_dollars=1.0` near settlement. Reconstructing an orderbook with both levels made implied probability collapse to ~0.50 (`yes/(yes+no)`), which created fake edges in replay.

### Resolution / Insight

For replay consensus, expose a single YES level from `price_previous_dollars` and leave NO empty. Keep bid/ask fields only for entry-fill simulation. This preserves historical market belief while still allowing realistic side-specific fill prices.

### Commands / Code

```python
yes_probability = _first_non_none(
    snapshot.get("price_previous_dollars"),
    snapshot.get("yes_bid_close_dollars"),
    snapshot.get("yes_ask_close_dollars"),
)

orderbook = {
    "orderbook": {
        "yes": [[yes_probability, 100]] if yes_probability is not None else [],
        "no": [],
    }
}
```

```bash
python3 -c "from kalshi_agent.backtest.release_backtest import run_default_release_backtests; import json; r=run_default_release_backtests(); print(json.dumps({'cpi': r['cpi']['metrics'], 'gas': r['gas']['metrics']}, indent=2))"
```

---

## TradingLoopRunner mock mode logs `TRADE` unless `paper_trader` is attached
**Date:** 2026-03-22
**Context:** kalshi-agent gas paper runner + tests
**Tags:** kalshi, trading-loop, mock-mode, paper-trading, tests, observability

### Problem / Observation

In `TradingLoopRunner._execute_signal`, mock mode alone does not guarantee `PAPER_TRADE` observability output. If `settings.kalshi_mock_mode=True` but `paper_trader` is `None`, the runner uses `kalshi.place_order(...)` and logs `action_taken="TRADE"` (still mock-safe, but different log semantics).

### Resolution / Insight

Attach `PaperTrader` whenever tests or runners expect paper-trade semantics/logging. For gas paper runner construction, always instantiate `PaperTrader` and force `KALSHI_MOCK_MODE=true`.

### Commands / Code

```python
runner = TradingLoopRunner(
    settings=Settings(kalshi_mock_mode=True),
    kalshi=kalshi,
    strategy=strategy,
    risk_manager=risk_manager,
    trade_store=TradeStore(db_path=db_path),
    paper_trader=PaperTrader(starting_balance=1000.0),
)
```

```bash
python3 -m pytest tests/test_trading_loop.py -v --tb=short -k gas
```

---

## AlertDispatcher custom transports must implement `post`, not `post_json`
**Date:** 2026-03-22
**Context:** kalshi-agent Slack formatting probes
**Tags:** slack, alerts, transport, testing, probes, kalshi

### Problem / Observation

An ad-hoc local Slack probe used a fake transport with `post_json(...)`, then called `AlertDispatcher.send_daily_summary(...)` and tried to inspect captured webhook calls. No call was recorded and the probe crashed with `IndexError: list index out of range`.

### Resolution / Insight

`AlertDispatcher._post_webhook()` sends through `transport.post(...)` for any custom transport that is not the built-in `UrllibTransport`. For local capture probes and tests, implement `post(url, headers, body)` on the fake transport (matching `_FakeTransport` in `tests/test_monitoring.py`), then inspect `body["text"]`.

### Commands / Code

```python
class CaptureTransport:
    def __init__(self):
        self.calls = []

    def post(self, url, headers=None, body=None, timeout=None):
        self.calls.append({
            "url": url,
            "headers": headers or {},
            "body": body,
            "timeout": timeout,
        })
        return {"status": 200, "body": "ok"}

transport = CaptureTransport()
dispatcher = AlertDispatcher(
    webhook_url="https://example.invalid/webhook",
    transport=transport,
)
dispatcher.send_daily_summary(summary)
print(transport.calls[0]["body"]["text"])
```

```bash
python3 -m pytest tests/test_monitoring.py -v --tb=short -k profit_projection
```

---

## Fixed idle poll sleeps can overshoot short release activation windows
**Date:** 2026-03-29
**Context:** kalshi-agent gas paper runner on EC2
**Tags:** scheduler, polling, gas, ec2, release-window, observability

### Problem / Observation

The gas paper runner was healthy on EC2 and logging once per minute while idle, but its last idle cycle before the Monday release happened at `2026-03-23T12:59:20Z`. The next cycle did not run until `2026-03-23T13:00:20Z`, even though the scheduler's pre-release activation offset is only 30 seconds for a `13:00:00Z` gas release.

### Resolution / Insight

`WeeklyGasScheduler.get_decision()` correctly reports `active=True` only inside `[release_time - 30s, release_time + 30s]`, but `TradingLoopRunner._sleep_until_next_cycle()` sleeps the full prior idle interval (60s). If the previous idle cycle lands before `active_start`, the loop can sleep straight past the intended pre-release activation boundary and only wake partway through the live window. When investigating missed release runs, compare the final idle timestamp to the scheduled release time; a one-minute idle cadence can consume most of a 60-second active window.

### Commands / Code

```bash
ssh -i /Users/dansullivan/workspace/kalshi-agent/.secrets/ec2_key ec2-user@<ec2-ip> \
  'docker logs --since 2026-03-23T12:59:00Z --until 2026-03-23T13:01:00Z kalshi-agent 2>&1 | egrep "2026-03-23T12:59:20|2026-03-23T13:00:20|2026-03-23T13:00:30"'
```

```text
2026-03-23T12:59:20Z -> scheduler_idle, poll_interval_seconds=60.0
2026-03-23T13:00:20Z -> scheduler_active=true, seconds_past_release=20.633
2026-03-23T13:00:30Z -> scheduler_idle for next week's gas release
```

---

## Manual EC2 container replacements can bypass Secrets Manager env injection
**Date:** 2026-03-29
**Context:** kalshi-agent EC2 gas runner rollout
**Tags:** aws, ec2, docker, secretsmanager, slack, env, deployment

### Problem / Observation

The Terraform/user-data path correctly fetches `kalshi-agent/credentials` from AWS Secrets Manager and passes `SLACK_WEBHOOK_URL` into `docker run`, but later gas-only EC2 rollouts replaced the container manually with `docker run ... -e KALSHI_MOCK_MODE=true ... python -m kalshi_agent.gas_paper_runner`. That ad-hoc replacement preserved volumes and command overrides but skipped the secret-export step, so runtime env vars like `SLACK_WEBHOOK_URL` disappeared even though the secret still existed in AWS.

### Resolution / Insight

If a deployment was originally bootstrapped by EC2 `user_data`, do not assume later manual `docker run` replacements inherit the same env wiring. For follow-up rollouts, either (a) recreate the container through the same Secrets Manager fetch path before `docker run`, or (b) parameterize the infra/bootstrap so the desired command override still flows through the managed secret injection path.

### Commands / Code

```text
Managed path:
- infra/user_data.sh.tftpl fetches AWS Secrets Manager secret JSON
- exports KALSHI_API_KEY_ID / KALSHI_PRIVATE_KEY / SLACK_WEBHOOK_URL / NCEI_TOKEN
- runs docker with --env SLACK_WEBHOOK_URL

Drifted manual path observed in rollout evidence:
- docker rm -f kalshi-agent
- docker run -d --name kalshi-agent --restart unless-stopped -e KALSHI_MOCK_MODE=true -v <data>:/app/data -v <secrets>:/app/.secrets <image> python -m kalshi_agent.gas_paper_runner

Result:
- gas-only runner command updated successfully
- Secrets Manager-backed env vars were no longer guaranteed inside the container
```

---

## Weekly gas idle loops use `gas_weekly_schedule` reason, not `scheduler_idle`
**Date:** 2026-03-29
**Context:** kalshi-agent gas runtime Slack outcome filtering
**Tags:** gas, scheduler, slack, alerts, observability, skip-filter

### Problem / Observation

Runtime Slack suppression initially filtered only `reason="scheduler_idle"` and `reason="duplicate_release"`. In gas mode, `WeeklyGasScheduler.get_decision()` sets `reason="gas_weekly_schedule"` even when inactive, so idle heartbeat cycles still emitted `paper_skip` Slack messages every minute.

### Resolution / Insight

Treat scheduler-heartbeat skip reasons as a dedicated non-notifiable set (including `gas_weekly_schedule`, `scheduler_idle`, `duplicate_release`, and `schedule_unavailable`) in the runtime outcome notifier. Keep `_log_observability` unchanged so local structured logs still capture heartbeat/duplicate context. Also label mock-mode BUY NO executions as `PAPER_TRADE` so they flow through the same paper-trade Slack path as BUY YES.

### Commands / Code

```python
_NON_NOTIFIABLE_RUNTIME_SKIP_REASONS = frozenset(
    {"scheduler_idle", "gas_weekly_schedule", "duplicate_release", "schedule_unavailable"}
)

if action_taken == "SKIP" and reason in _NON_NOTIFIABLE_RUNTIME_SKIP_REASONS:
    return

action_taken = "PAPER_TRADE" if self.settings.kalshi_mock_mode else "TRADE"
```

```bash
python3 -m pytest tests/test_trading_loop.py -v --tb=short -k slack
```

---

## Mixed-asset discovery cannot reuse a BTC-only reference manifest
**Date:** 2026-04-04
**Context:** kalshi-agent crypto market-discovery contracts
**Tags:** crypto, discovery, manifests, reference-data, lineage, schemas

### Problem / Observation

Discovery accepted `eth-usd-15m` while publishing only BTC reference contracts/surfaces and mapping ETH families to BTC source IDs. This made settlement/reference lineage internally inconsistent and broke scrutiny.

### Resolution / Insight

When any non-BTC family is accepted, publish asset-specific reference profiles (candidate sources + primary/fallback + methodology) and map each accepted family to the profile for its own asset. Also make downstream run-manifest contracts multi-family aware (`families_evaluated`, `family_windows_evaluated`) instead of singular `family_id`.

### Commands / Code

```python
profiles = source_manifest["reference_profiles"]
for family in catalog["accepted_families"]:
    profile = profiles[family["asset"]]
    mapping = family["reference_methodology_mapping"]
    assert mapping["asset"] == family["asset"]
    assert mapping["primary_source_id"] == profile["selected_primary_source_id"]
    assert mapping["fallback_source_id"] == profile["selected_fallback_source_id"]
```

```bash
python3 -m pytest tests/test_crypto_discovery.py -v --tb=short
python3 -m kalshi_agent.crypto_research.discovery --output-dir data/crypto_research/discovery-reference-consistency-check
python3 -m pytest tests/ -v --tb=short
```



## Keyword-only helper refactors can fail at runtime when old positional calls remain
**Date:** 2026-04-04
**Context:** Python backtest execution-model refactor
**Tags:** python, keyword-only, refactor, runtime-error, backtest

### Problem / Observation

During a crypto backtest execution-model refactor, a helper was changed to keyword-only parameters (`def _spread_width_cents(*, quote_context, entry_side)`), but an existing call site still passed the first argument positionally. Tests failed at runtime with `TypeError: _spread_width_cents() takes 0 positional arguments but 1 positional argument (and 1 keyword-only argument) were given`.

### Resolution / Insight

When converting helper APIs to keyword-only signatures, update every call site to explicit keywords immediately and run focused tests before full-suite validation.

### Commands / Code

```python
# Helper signature
def _spread_width_cents(*, quote_context: dict[str, Any], entry_side: str) -> int:
    ...

# Correct call style
entry_spread_cents = _spread_width_cents(
    quote_context=fill_row.get('quote_context', {}),
    entry_side=entry_side,
)
```

```bash
python3 -m pytest tests/test_crypto_execution_model.py tests/test_crypto_backtest_core.py -v --tb=short
```



## Lookahead-safe reference selection can silently zero out trades if fixture timing drifts ahead of decision snapshots
**Date:** 2026-04-04
**Context:** Python crypto backtest no-lookahead alignment
**Tags:** crypto, backtest, lookahead, timestamps, fixtures, ledgers

### Problem / Observation

After tightening reference-row selection to disallow future ticks (`source_timestamp_unix_ms > decision_time`), default fixture data started skipping all BTC cycles because external reference rows were 125ms later than Kalshi decision snapshots. This made unrelated execution tests fail even though the no-lookahead logic was correct.

### Resolution / Insight

Keep fixture timestamps aligned so at least one external reference tick exists at or before each decision snapshot in the active window. Preserve a dedicated regression test that forces future-only reference rows and expects `reference_lookahead_blocked` skips with no negative `reference_alignment_lag_ms`.

### Commands / Code

```python
def _select_reference_row(*, decision_time_utc: str, reference_rows: list[dict[str, Any]]) -> dict[str, Any] | None:
    decision_ms = int(datetime.fromisoformat(decision_time_utc).timestamp() * 1000)
    rows_at_or_before = [row for row in reference_rows if int(row["source_timestamp_unix_ms"]) <= decision_ms]
    return sorted(rows_at_or_before, key=lambda row: int(row["source_timestamp_unix_ms"]))[-1] if rows_at_or_before else None
```

```bash
python3 -m pytest tests/test_crypto_execution_model.py -v --tb=short
python3 -m pytest tests/test_crypto_backtest_core.py -v --tb=short
```



## Strategy research matched-window and holdout checks must preserve same family-window lineage
**Date:** 2026-04-04
**Context:** kalshi-agent crypto strategy research scrutiny
**Tags:** crypto, strategy-research, scrutiny, matched-window, holdout, lineage, hedging

### Problem / Observation

Two scrutiny reviews found that the strategy-research layer can produce truthful-looking artifacts from invalid comparisons if lineage is not preserved explicitly. One bug labeled `hedged_unhedged_comparisons` as matched-window output while computing expectancy from independent hedged and unhedged trade subsets without intersecting on cycle/window identity first. Another bug built a holdout split by globally bisecting sorted `family_id::window` tokens, which let BTC rules be "confirmed" against ETH families instead of disjoint windows from the same rule population.

### Resolution / Insight

For hedged-vs-unhedged comparisons, intersect by the exact cycle/window key set first and only then compute matched expectancy deltas. For robustness, partition holdouts within the shortlisted rule's own lineage (same family or explicitly declared comparable population), not across unrelated families. Focused tests should assert both invariants directly, because field-presence checks and equal counts are not enough.

### Commands / Code

```python
matched_keys = sorted(set(unhedged_by_key) & set(hedged_by_key))
matched_unhedged = [unhedged_by_key[key] for key in matched_keys]
matched_hedged = [hedged_by_key[key] for key in matched_keys]

holdout_groups: dict[str, list[str]] = {}
for partition_key in partition_keys:
    family_id, window_start, window_end = partition_key.split("::", 2)
    holdout_groups.setdefault(family_id, []).append(partition_key)
```

```bash
python3 -m pytest tests/test_crypto_strategy_research.py -v --tb=short
python3 -m pytest tests/test_crypto_robustness_and_sizing.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## Hedged exit semantics should key on outcome mode, not per-leg price parity
**Date:** 2026-04-04
**Context:** Python crypto backtest hedge reporting
**Tags:** crypto, backtest, hedging, summary-counters, exit-semantics, ledgers

### Problem / Observation

When adding top-level multi-leg exit semantics, a uniform hedged settlement (both legs `settlement` at the same time) was incorrectly labeled as mixed because the yes/no legs naturally had different `exit_price_cents`. This inflated `mixed_leg_outcomes` counts and made summary counters untruthful.

### Resolution / Insight

Classify leg outcomes as uniform using outcome semantics (`exit_mode`, `exit_reason`, `exit_fill_basis`, `exit_executed`, and aligned exit time), not raw per-leg price equality. For uniform outcomes with asset-side price differences, keep top-level `exit_semantics=uniform_leg_outcomes` and set top-level `exit_price_cents` to `None` when there is no single shared exit price.

### Commands / Code

```python
uniform_outcome = (
    len(exit_modes) == 1
    and len(exit_reasons) == 1
    and len(exit_fill_bases) == 1
    and len(exit_executed_values) == 1
    and len(unique_exit_times) <= 1
)

if uniform_outcome:
    return {
        "exit_semantics": "uniform_leg_outcomes",
        "exit_mode": exit_modes[0],
        "exit_price_cents": exit_prices[0] if len(exit_prices) == 1 else None,
    }
```

```bash
python3 -m pytest tests/test_crypto_hedge_accounting.py -v --tb=short
python3 -m pytest tests/test_crypto_execution_model.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## Robustness holdouts must be scoped per-configuration lineage and surfaced in artifacts
**Date:** 2026-04-05
**Context:** kalshi-agent crypto strategy robustness sizing
**Tags:** crypto, strategy-research, robustness, holdout, lineage, artifacts

### Problem / Observation

Global holdout partitioning over mixed `family_id::window` tokens can still report a "passed" confirmation for a shortlisted BTC rule using ETH windows if the split boundary lands across families. This breaks out-of-sample validity and is easy to miss if only disjointness is checked.

### Resolution / Insight

Build holdout partitions per configuration after selecting a comparable lineage basis (family scope). For BTC-seed configs, prefer executable `btc-usd-15m` rows when available; otherwise fall back to the most executable family. Scope both cycles and trades to that lineage before partitioning and emit the selected `lineage_basis` plus per-configuration partitions in `robustness_and_sizing.json`. Add regression tests asserting shortlisted BTC checks never use ETH partition keys.

### Commands / Code

```python
holdout_lineage_basis = _build_holdout_lineage_basis(
    configuration_id=configuration_id,
    cycle_rows=config_cycle_rows,
    trade_rows=config_trade_rows,
)
lineage_cycle_rows, lineage_trade_rows = _scope_rows_to_holdout_lineage(
    cycle_rows=config_cycle_rows,
    trade_rows=config_trade_rows,
    lineage_basis=holdout_lineage_basis,
)
partition = _build_holdout_partition(
    cycle_rows=lineage_cycle_rows,
    lineage_basis=holdout_lineage_basis,
)
```

```bash
python3 -m pytest tests/test_crypto_robustness_and_sizing.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## One-hour strategy research validations can produce empty confirmation partitions
**Date:** 2026-04-05
**Context:** kalshi-agent crypto strategy research user-testing
**Tags:** crypto, strategy-research, validation, holdout, confirmation, user-testing, artifacts

### Problem / Observation

When strategy research is validated on a very short collection window (for example a single 1-hour slice), the shortlisted robustness checks can be correctly scoped to the intended lineage but still emit `confirmation_partition_keys=[]` because only one executable family-window exists. This can look like missing holdout logic if you only check for non-empty confirmation partitions.

### Resolution / Insight

Validate the holdout machinery from the artifact shape, not from a required non-empty confirmation slice. For a pass on surfaced robustness behavior, confirm that `partition_scope=configuration_specific_comparable_lineage`, the shortlisted `holdout_lineage_basis.family_id` stays on the expected family (for the seed configs here: `btc-usd-15m`), and `robustness_blocking_reasons` explicitly fail closed when the confirmation side is empty.

### Commands / Code

```bash
python3 -m kalshi_agent.crypto_research.discovery \
  --output-dir /Users/dansullivan/workspace/kalshi-agent/data/crypto_research/user-testing/strategy-research/group-b/discovery

python3 -m kalshi_agent.crypto_research.collection \
  --output-root /Users/dansullivan/workspace/kalshi-agent/data/crypto_research/user-testing/strategy-research/group-b \
  --window-start-utc 2026-04-01T00:00:00+00:00 \
  --window-end-utc 2026-04-01T01:00:00+00:00

python3 -m kalshi_agent.crypto_research.strategy_research \
  --collection-run-manifest /Users/dansullivan/workspace/kalshi-agent/data/crypto_research/user-testing/strategy-research/group-b/collection_runs/collection-20260405T001614668889Z-1a0448d8/run_manifest.json \
  --fee-assumptions-path /Users/dansullivan/workspace/kalshi-agent/data/crypto_research/user-testing/strategy-research/group-b/discovery/fee_assumptions.json \
  --output-root /Users/dansullivan/workspace/kalshi-agent/data/crypto_research/user-testing/strategy-research/group-b
```

```python
import json
from pathlib import Path

robustness = json.loads(Path("robustness_and_sizing.json").read_text())
for row in robustness["shortlisted_robustness_checks"]:
    assert row["holdout_lineage_basis"]["family_id"] == "btc-usd-15m"
    assert row["confirmation_partition_keys"] == []
    assert "confirmation_partition_non_executable" in row["robustness_blocking_reasons"]
```

---

## Structural mispricing discovery can satisfy schema tests while staying fully static
**Date:** 2026-04-05
**Context:** kalshi-agent structural mispricing scrutiny
**Tags:** structural-mispricing, discovery, scrutiny, auditability, lineage, fixtures

### Problem / Observation

The current `kalshi_agent.structural_mispricing.discovery` flow can look contract-complete while never performing a real universe scan. `run_discovery()` deep-copies module-level `FAMILY_ROWS` and only stamps timestamps/lookback metadata onto `SCAN_BASIS_TEMPLATE`, so the emitted universe artifacts are seeded catalogs rather than outputs derived from Kalshi discovery surfaces or archived scan inputs. The same module also stamps identical `sample_fetch_metadata` (`reachable`, HTTP 200, `text/html`) onto every source manifest row without performing a fetch, even for PDF URLs. Shape/count-based tests still pass, so this can slip through unless scrutiny checks auditability.

### Resolution / Insight

When reviewing or extending structural-mispricing discovery, verify that the pipeline actually consumes public Kalshi discovery input (or archived captures) instead of only seeded constants. Also verify that every authoritative `source_id` referenced by accepted family lineage exists in `source_manifest.json`, and that reachability metadata comes from observed fetch results or is explicitly marked unavailable/unknown. Add tests that assert discovery provenance is input-backed rather than merely schema-valid.

### Commands / Code

```bash
python3 - <<'PY2'
from pathlib import Path
text = Path('kalshi_agent/structural_mispricing/discovery.py').read_text()
print('deep-copies seeded families:', 'all_families = _build_families' in text and 'for template in FAMILY_ROWS' in text)
print('hard-coded sample fetch metadata:', 'sample_fetch_metadata' in text and '"fetch_status": "reachable"' in text)
PY2

python3 -m pytest tests/test_structural_mispricing_discovery.py -v --tb=short
```


---

## BLS and Congress HTML pages may be blocked while API or alternate official endpoints remain reachable
**Date:** 2026-04-05
**Context:** kalshi-agent structural-mispricing discovery reachability evidence
**Tags:** structural-mispricing, discovery, source-manifest, reachability, bls, congress, curl

### Problem / Observation

For structural-mispricing discovery, several seemingly official URLs (for example `www.bls.gov/...` pages and some `congress.gov/...` pages) returned `403` in this environment, which caused required `resolution`/`calendar` evidence to fail closed when `sample_fetch_metadata` needed `fetch_status=reachable`.

### Resolution / Insight

Sample each accepted-family source with `curl` and store the observed `http_status` + `content_type` in `source_fetch_observations`. If primary HTML pages are blocked, switch to reachable official/public alternatives (for example BLS public API endpoints and reachable Senate legislative pages) and key observations by `(source_id, url)` so metadata propagates verbatim per source URL.

### Commands / Code

```bash
python3 - <<'PY2'
import subprocess
from datetime import datetime, UTC

urls = [
  'https://api.bls.gov/publicAPI/v2/timeseries/data/CUSR0000SA0',
  'https://api.bls.gov/publicAPI/v2/surveys',
  'https://www.senate.gov/legislative/calendars.htm',
]
for url in urls:
    out = subprocess.run(
        ['curl', '-L', '--max-time', '30', '-sS', '-o', '/dev/null', '-w', '%{{http_code}}\t%{{content_type}}', url],
        capture_output=True,
        text=True,
        check=False,
    )
    print(url, out.stdout.strip(), datetime.now(tz=UTC).isoformat())
PY2
```

---

## Python 3.14 has no wheels for gensim/scipy; recreate venv with uv on 3.12
**Date:** 2026-06-08
**Context:** Python data/NLP project (uv-managed venv), CIS 5300 HW4 word embeddings
**Tags:** python, python3.14, uv, venv, gensim, scipy, numpy, wheels, ipykernel

### Problem / Observation
A `uv`-created `.venv` defaulted to Python 3.14.x. Installing the NLP stack failed because gensim and scipy ship no 3.14 wheels yet, and the bare venv also lacked `ipykernel`, so VSCode could not use it as a Jupyter kernel.

### Resolution / Insight
Recreate the venv pinned to 3.12, install deps directly into it, and pin `requires-python = ">=3.12"` in pyproject. Select the `.venv (Python 3.12.x)` kernel in VSCode afterward.

### Commands / Code
```bash
uv venv --python 3.12                       # creates .venv on 3.12.x
.venv/bin/python -m pip --version 2>/dev/null || true
uv pip install ipykernel numpy scipy scikit-learn gensim matplotlib huggingface_hub python-docx
.venv/bin/python -c "import gensim, scipy, numpy; print(gensim.__version__, scipy.__version__, numpy.__version__)"
uv lock
```

---

## word2vec-google-news-300 thrashes swap on 8GB RAM; use restrict_vocab
**Date:** 2026-06-08
**Context:** gensim KeyedVectors on an 8GB Mac, computing analogies / nearest neighbors
**Tags:** gensim, word2vec, memory, swap, restrict_vocab, most_similar, fill_norms, keyedvectors

### Problem / Observation
`api.load('word2vec-google-news-300')` (3M x 300 = ~3.6GB resident) loads in ~16s once cached, but on an 8GB machine:
- The first `most_similar()` call triggers `fill_norms`/normalized-vector materialization, allocating a SECOND ~3.6GB array (~7GB total) -> heavy swap, can blow past a 300s timeout.
- A from-scratch analogy that does `np.linalg.norm(emb.vectors, axis=1)` + `emb.vectors @ target` rescans the full 3.6GB array EVERY call; with other apps competing for RAM the array gets partially swapped, so each call took ~50s.
RSS sitting far below 3.6GB with low CPU% is the tell that it is paging, not computing. Check with `sysctl vm.swapusage` and `sysctl -n hw.memsize`.

### Resolution / Insight
Google-News vectors are frequency-ordered, so restrict candidate scans to the top ~200k words. `restrict_vocab=200000` keeps scans to ~240MB (fits in RAM), runs in ms, and returns identical top neighbors for common query words. For batch analysis, prefer `emb.most_similar(positive=..., negative=..., restrict_vocab=...)` over recomputing norms per call. Or just run on Colab (~12.7GB RAM) where the full model is fine. Docker on the same Mac does NOT help (shares/caps host RAM).

### Commands / Code
```python
# fast, memory-safe nearest neighbors + analogy on an 8GB box
emb.most_similar('bank', topn=15, restrict_vocab=200000)
emb.most_similar(positive=['woman','king'], negative=['man'], topn=5, restrict_vocab=200000)
```
```bash
# diagnose paging vs compute
sysctl -n hw.memsize | awk '{printf "%.1f GB\n",$1/1073741824}'
sysctl vm.swapusage
ps -o rss=,pcpu= -p <PID> | awk '{printf "RSS=%.0fMB CPU=%s%%\n",$1/1024,$2}'
```

---

## ESPN fantasy history can omit roster data needed for bench tiebreaks
**Date:** 2026-09-05
**Context:** ESPN Fantasy Football API / Node.js / `espn-fantasy-football-api`
**Tags:** espn, fantasy-football, boxscore, roster, bench, tiebreak, history

### Problem / Observation

Weekly power rankings used bench fantasy points to break equal team scores. The
schedule response exposes team totals but not bench totals. The installed
`espn-fantasy-football-api` package exposes roster positions and player points
for current-season boxscores, but its historical scoreboard method explicitly
returns boxscores without rosters. Some older ESPN boxscores may also disappear.

### Resolution / Insight

Fetch `getBoxscoreForWeek` only for weeks containing equal fantasy scores. Sum
players whose parsed `position === "Bench"`. Treat missing roster data or equal
bench totals as an unresolved ranking; never silently use team ID, input order,
or zero as another tiebreak. Historical standings should remain best-effort and
label affected coverage.

### Commands / Code

```js
const boxes = await client.getBoxscoreForWeek({
  seasonId,
  matchupPeriodId: week,
  scoringPeriodId: week
})

const benchPoints = roster
  .filter((player) => player.position === 'Bench')
  .reduce((sum, player) => sum + (Number(player.totalPoints) || 0), 0)
```

## xAI Responses API: tool_choice with empty tools fails (2026-09-07)
- Context: xAI `/v1/responses` readiness probe, model `grok-4.3`.
- Failure: sending `"tools": []` with `"tool_choice": "none"` returns HTTP 400, code `invalid-argument`: "A tool_choice was set on the request but no tools were specified."
- Fix: omit BOTH `tools` and `tool_choice` entirely from the payload when no tools are used. Do not send empty arrays.
- Working minimal structured-output payload: `{model, input, reasoning: {effort: "none"}, max_output_tokens, text: {format: {type: "json_schema", name, schema, strict: true}}, store: false, stream: false}`.
- Usage billing is in `usage.cost_in_usd_ticks` (integer, 1 USD = 1e10 ticks); a 64-max-token json_schema probe cost ~0.0001 USD. Note: input had cached_tokens counted; input_tokens (236) was larger than the raw prompt, likely schema overhead.
- Tags: xai, grok, responses-api, tool_choice, json_schema, billing-ticks

## Python sqlite3: `with conn:` does NOT make DDL migrations atomic

**Context:** Python 3.12 sqlite3, numbered transactional DB migrations.
**Problem:** In legacy transaction mode (default `isolation_level=""`), sqlite3 only
opens implicit transactions around DML (INSERT/UPDATE/DELETE/REPLACE) — never DDL.
A migration of `CREATE TABLE` statements wrapped in `with conn:` auto-commits each
statement; a later failing statement leaves earlier CREATEs behind despite rollback.
**Fix:** Use explicit transaction control for migrations:
```python
conn.execute("BEGIN")
try:
    for stmt in statements:
        conn.execute(stmt)
except sqlite3.Error:
    conn.execute("ROLLBACK")
    raise
else:
    conn.execute("COMMIT")
```
Test rollback with a deliberately failing migration and assert the partial tables
are absent. (`executescript` is also wrong: it implicitly COMMITs first.)
**Tags:** python, sqlite3, migrations, ddl, transactions, rollback

## Injected sleep for retry/Backoff paths in pytest (paper-boy)
When a CLI feature honors `Retry-After` with real `time.sleep`, never exercise that path through the end-to-end CLI entrypoint in pytest — inject a `sleep` callable into the underlying function instead and keep CLI-level tests to non-waiting scenarios. A `429 Retry-After: 45` x3 scenario run through `main()` hung the suite for 135s. Pattern: `scan(..., sleep=waits.append)` records waits on a fake clock; assert on the recorded list.

## Falsy-zero config override gotcha (paper-boy)
`cfg.value or DEFAULT` silently swallows an explicit `0` from env overrides (e.g. `PAPER_BOY_FETCH_MAX_FETCHES=0` meant "fetch nothing" but `0 or 20` gave 20). For optional int/float config where 0 is meaningful, use `x if x is not None else DEFAULT`. Tests that rely on "disable via 0" catch this only if they exist — add one when adding the override.

## Ordering gates in a CLI pipeline: eligibility before eligible-run auth (paper-boy)
When a command has both an identity/auth gate and a scheduling policy refusal,
keep the zero-network ready-run idempotency short-circuit first, then evaluate
fresh-run eligibility. A fresh invocation outside the deadline grace window must
refuse before identity or token-refresh traffic; once eligible, verify identity
before the first paid/resource read such as bookmarks. Do not let a wrong-account
case bypass the eligible-run identity-before-bookmarks contract.

## Paper Boy deadline policy and throwaway output isolation
**Date:** 2026-09-07
**Context:** Paper Boy Python CLI, injected HTTP transports and clocks
**Tags:** paper-boy, deadline, auth, zoneinfo, testing, temporary-state

### Problem / Observation

An injected late-run harness correctly isolated SQLite with `PAPER_BOY_HOME`,
but the CLI still wrote artifacts to the repository's relative `output/`
directory. Deadline tests also need to preserve the security ordering between
fresh-run scheduling-before-network ordering and eligible-run
identity-before-bookmarks ordering.

### Resolution / Insight

Run the scheduling gate immediately after the ready-run short-circuit. A late
gate records a durable `deadline_refusals` status event without creating or
mutating a `runs` row, and it skips identity, token refresh, bookmark polling,
source fetches, xAI, and other network work. Exactly 06:30 local is accepted;
06:30:01 is refused. For an eligible run, retain identity verification before
bookmarks. For manual injected CLI checks, set both `PAPER_BOY_HOME` and
`PAPER_BOY_OUTPUT_DIR` to throwaway paths.

### Commands / Code

```python
env["PAPER_BOY_HOME"] = str(tmp / "state")
env["PAPER_BOY_OUTPUT_DIR"] = str(tmp / "output")
main(
    ["run", "--date", "2026-09-07", "--no-deliver"],
    environ=env,
    x_transport=httpx.MockTransport(x_script),
    fetch_transport=httpx.MockTransport(fetch_script),
    xai_transport=httpx.MockTransport(xai_script),
    now=lambda: fixed_clock,
)
```

## Paper Boy feed previews must reactivate bookmark fetches
**Date:** 2026-09-08
**Context:** Paper Boy SQLite source cache and quiet-day discovery
**Tags:** paper-boy, discovery, sqlite, fetch-cache, retries, foreign-keys

### Problem / Observation

Quiet-day discovery records a canonical feed URL and a preview `sources` row
so later feed entries can be deduplicated. If that URL is stored as an
ordinary completed fetch, a later bookmark containing the same URL is treated
as already evidenced and the article is never fetched. A separate M3 issue
also required resume retries for transport and HTTP 5xx failures without
retrying paywalls or terminal 4xx results.

### Resolution / Insight

Keep feed rows marked `urls.fetch_status='feed'` with a provenance
`{"kind":"feed",...}` marker. When ingestion sees an existing feed URL in a
bookmark, reset only that row to `fetch_status IS NULL` and clear fetch
metadata. `fetch.get_cached_source()` must skip feed provenance rows, while
all real fetch outcomes remain cacheable. For run resume, inspect the
sanitized fetch provenance JSON: retry `network error` outcomes and numeric
status codes >= 500; leave paywalls and non-retryable 4xx cached. When
counting rendered coverage, count distinct non-null `item_id` values plus each
null-item `digest_item_id`, so deep-read rows do not inflate counts and
discoveries do not collapse into one `None`.

### Commands / Code

```python
conn.execute(
    """
    UPDATE urls
    SET fetch_status = NULL, content_hash = NULL, last_fetched_at = NULL
    WHERE canonical_url = ? AND fetch_status = 'feed'
    """,
    (canonical_url,),
)
```

## pytest caplog misses loggers with propagate=False
Tags: pytest, logging, caplog
When application code calls `logger.propagate = False` (common for sanitized app loggers), pytest's `caplog` (root-handler based) captures nothing from that logger, and test ordering matters (any test invoking the CLI config flips propagate). Fix: attach a collecting `logging.Handler` directly to the named logger in a contextmanager and remove it in `finally`. Used in paper-boy tests/test_x_client.py (`captured_log_messages`).

## X OAuth2 refresh responses echo the console app's scope superset
Tags: x-api, oauth, scopes
X's `POST /2/oauth2/token` (grant_type=refresh_token) response `scope` field lists every scope the Developer Console app has enabled (write/DM included), NOT the four requested at authorization. Refresh requests carry no `scope` parameter, so clients enforcing a scope allowlist must narrow-on-record (persist the allowlist intersection, warn on dropped names) rather than reject the superset — rejecting strands the server-rotated refresh token and kills all further API calls.

## Swift Date round trips and calendar bounds in immutable operation logs
**Date:** 2026-09-21
**Context:** Swift Codable, offline operation merging, daily statistics
**Tags:** swift, codable, dates, offline-sync, statistics

### Problem / Observation
JSONEncoder's ISO8601 date strategy dropped fractional seconds in an immutable operation payload. Decoding a snapshot made the same operation ID have different contents, triggering collision rejection. Foundation DateInterval.contains includes its endpoint, double-counting an entry at midnight in adjacent days.

### Resolution / Insight
Use matching default numeric Date encoding/decoding for the internal operation format; parse fractional ISO dates explicitly at the legacy import boundary. Use half-open calendar bounds for event membership. Test exact snapshot equality and events exactly at the next day's start.

### Commands / Code
```swift
let bytes = try JSONEncoder().encode(operation)
let copy = try JSONDecoder().decode(Operation.self, from: bytes)
XCTAssertEqual(copy, operation)
let isInDay = event.startedAt >= day.start && event.startedAt < day.end
```

## Linked iOS frameworks must also be embedded
**Date:** 2026-09-21
**Context:** Generated Xcode project, native iOS app
**Tags:** xcode, ios, frameworks, dyld, simulator

### Problem / Observation
An unsigned app built successfully but failed to launch because its locally built dynamic frameworks were not in the app bundle.

### Resolution / Insight
Set framework DYLIB_INSTALL_NAME_BASE to @rpath. Add an app Copy Files phase targeting Frameworks (dstSubfolderSpec 10) with CodeSignOnCopy and RemoveHeadersOnCopy for each framework. A successful compile alone is insufficient; install and launch the simulator app.

### Commands / Code
```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
xcrun simctl install booted '/tmp/build/Build/Products/Debug-iphonesimulator/Example.app'
xcrun simctl launch booted com.example.app
```

## SwiftUI lazy history rows need scrolling before UI-test lookup
**Date:** 2026-09-21
**Context:** XCUITest, SwiftUI List, timer editor
**Tags:** swiftui, xctest, lazy-list, accessibility, timers

### Problem / Observation
A simulator test waited for a timeline button below a graphical calendar and statistics sections. SwiftUI had not created that offscreen row, so waitForExistence failed despite a saved record. Separately, a timer editor exposed a running toggle even though the reducer deliberately preserves a prior stop operation.

### Resolution / Insight
Scroll the list until the identified row exists and is hittable, with a bounded iteration count. Keep timer lifecycle controls aligned with durable operations: stop through the explicit stop action and create a new timer instead of pretending a metadata edit can undo a stop.

### Commands / Code
```swift
for _ in 0..<8 {
    if row.exists && row.isHittable { break }
    app.swipeUp()
}
XCTAssertTrue(row.waitForExistence(timeout: 5))
XCTAssertTrue(row.isHittable)
row.tap()
```

---

## Rolling daily averages should exclude the current partial day
**Date:** 2026-09-21
**Context:** Swift calendar statistics, health tracking UI
**Tags:** swift, statistics, averages, calendar, partial-day, swiftui

### Problem / Observation

A fixed 7- or 30-calendar-day average ending today divides incomplete current-day totals by the full period. It makes the displayed average fall throughout the day and creates a misleading comparison with completed days.

### Resolution / Insight

Keep the live current-day total separate. For rolling averages and trends, convert the selected date and `asOf` to starts of day in the product time zone. If the selected day is today or later, end the period yesterday; otherwise end on the selected past day. Generate dates with calendar day arithmetic, not fixed 24-hour intervals, and test a DST boundary.

### Commands / Code

```swift
let selectedStart = calendar.startOfDay(for: selectedDay)
let todayStart = calendar.startOfDay(for: asOf)
let endDay = selectedStart >= todayStart
    ? calendar.date(byAdding: .day, value: -1, to: todayStart)!
    : selectedStart
let days = (0..<count).reversed().map {
    calendar.date(byAdding: .day, value: -$0, to: endDay)!
}
```
---

## SwiftUI alerts must not share one binding across root and sheet presenters
**Date:** 2026-09-21
**Context:** SwiftUI, iOS UI tests, modal form validation
**Tags:** swiftui, alerts, sheets, presentation, ui-tests

### Problem / Observation

Attaching a root `.alert` and a sheet-local `.alert` to the same `@Published` optional message can make both presentation modifiers react to one state transition. In a simulator UI test, setting the message from a modal form produced no accessible alert, a `Publishing changes from within view updates is not allowed` warning, and the post-failure hierarchy had returned to the root view.

### Resolution / Insight

Give modal validation its own local alert state and reserve the root alert for global model or infrastructure errors. More generally, each alert state should have one presentation owner; do not reuse one `isPresented` binding across a root container and a presented sheet. Preserve separate pairing or camera error presenters as independent channels.

### Commands / Code

```swift
@State private var validationError: String?

// In the modal form:
.alert("Baby Tracker", isPresented: Binding(
    get: { validationError != nil },
    set: { if !$0 { validationError = nil } }
)) {
    Button("OK") { validationError = nil }
} message: {
    Text(validationError ?? "")
}
```

---

## Plain SwiftUI list buttons need an explicit hit region
**Date:** 2026-09-21
**Context:** SwiftUI List conflict-choice rows, XCTest
**Tags:** swiftui, button, contentShape, accessibility, ui-tests

### Problem / Observation

Changing a full-row List button to `.buttonStyle(.plain)` improved text colors but caused XCTest's center tap to miss the action when it landed on label whitespace.

### Resolution / Insight

Give the label a full-width frame and explicit rectangular content shape inside the button. A minimum height also preserves an accessible target. The previously failing conflict-resolution UI test passed after this change.

### Commands / Code

```swift
Button { chooseVersion() } label: {
    VersionDetails()
        .frame(maxWidth: .infinity, minHeight: 44, alignment: .leading)
        .contentShape(Rectangle())
}
.buttonStyle(.plain)
```

The preceding shared-alert diagnosis was also verified: replacing the root alert presenter with a dismissible inline banner, while retaining modal alert presentation, made the invalid-input UI regression pass. The root and modal must not compete to present an alert from the same message transition.

## macOS python.org urlopen fails CERTIFICATE_VERIFY_FAILED; use /etc/ssl/cert.pem

**Context:** Harbor scripts fetching official APIs (geo.nj.gov, Census geocoder) on this Mac.

**Problem:** The stock python.org Python 3 on macOS ships no root certificates, so every `urlopen` to an HTTPS host fails with `[SSL: CERTIFICATE_VERIFY_FAILED] unable to get local issuer certificate` and `certifi` is not installed.

**Fix:** Build the context with the macOS system trust store, matching `scripts/regions/cms_collect.py`:

```python
cafile = os.environ.get("SSL_CERT_FILE")
if cafile is None and Path("/etc/ssl/cert.pem").is_file():
    cafile = "/etc/ssl/cert.pem"
context = ssl.create_default_context(cafile=cafile)
urlopen(request, timeout=40, context=context)
```

**Verification:** `scripts/regions/address-points.py collect` fetched 881 NJ geocoder responses after the fix; before it, all 881 retained bodies were `captureError` stubs.


## importlib module_from_spec + slots dataclass fails without sys.modules registration
**Date:** 2026-11-15
**Context:** Loading a Python module with `importlib.util.spec_from_file_location` when the module defines `@dataclass(slots=True)` classes (eldercare-concierge-poc test harnesses).
**Tags:** python, importlib, dataclass, slots, testing

`spec.loader.exec_module(module)` raises `AttributeError: 'NoneType' object has no attribute '__dict__'` from `dataclasses._is_type` when the module defines a `slots=True` dataclass. The decorator looks up `sys.modules[cls.__module__]` and the module is not registered yet.

Fix: register the module before executing it.

```python
spec = importlib.util.spec_from_file_location("my_module", path)
module = importlib.util.module_from_spec(spec)
sys.modules[spec.name] = module
spec.loader.exec_module(module)
```

Several Harbor `scripts/regions/*-test.py` files use `module_from_spec` without the registration; they work only because the loaded modules define no slots dataclasses. Add the `sys.modules` line as soon as the target module gains one.

## MyLivingChoice score eligibility: staff rows and stale DOH names
**Date:** 2026-11-15
**Context:** Harbor, MyLivingChoice Google-republished aggregates, NJ DOH facility detail pages
**Tags:** harbor, reviews, workforce, identity, nj-doh, mylivingchoice

- A visible MyLivingChoice row can be a self-identified employee (CareOne at The Cupola, report 628747). Under docs/experience-score.md that makes the Google aggregate mix employee evidence inseparably: mark it ambiguous and do not score it.
- The NJ DOH detail page can lag a rename. NJ61629 still shows "Atrium Post Acute Care Of Wayneview" while CMS 315291 and the operator use "Avalon Rehab and Care Center". Match on license, CCN, address, phone and beds, and disclose the old name.
- Compare the Google place feature ID in the `!2m1!1s0x...:0x...` part of each review link to rule out a feed shared with a sibling page. Some listings show `0x0:` with no cell prefix.
- DOH detail URL: `https://healthapps.nj.gov/facilities/fsFacilityDetails.aspx?item=<FacID>` (returns the licensed name, owner, beds and license expiry).

## ArcGIS FeatureServer distance buffer over-counts unless outSR is set
**Date:** 2026-11-15
**Context:** NJ TRANSIT Single Point Bus Stops layer (services6.arcgis.com/M0t0HPE53pFK525U, native SR 102711 State Plane feet)
**Tags:** arcgis, featureserver, buffer, distance, outSR, transit, harbor

A point query with `geometry={"x":lng,"y":lat,"spatialReference":{"wkid":4326}}`, `inSR=4326`, `distance=0.25`, and `units=esriSRUnit_StatuteMile` returned 114 records with `returnCountOnly=true` or `returnGeometry=false`. Only 12 of them were within 0.25 mi by haversine; the rest reached 0.82 mi. Adding `returnGeometry=true&outSR=4326` returned exactly the 12, which matched the local haversine count on 11 of 11 facilities. For radius counts, use `outSR=4326` or compute haversine locally over a full download (POST batches of 1,000 `objectIds` with `outSR=4326`). Long GET objectIds URLs return 404 through FetchUrl, so use urllib POST with `/etc/ssl/cert.pem`.

## `codex exec --ignore-user-config` still loads plugin MCP servers
**Date:** 2026-11-29
**Context:** Isolated live MCP acceptance runs (Harbor first-week QA)
**Tags:** codex, mcp, plugins, exec, isolation, stderr

### Problem / Observation
`--ignore-user-config` skips `~/.codex/config.toml`, but cached/remote plugins (`~/.codex/plugins/cache/...`) still inject their own MCP servers. A failing unrelated plugin server logs `codex_mcp::rmcp_client: MCP server startup failed` on stderr. Also, `codex_otel::auth_storage` logs a WARN with `credential_kind="mcp" ... secure_error=` on every keyring miss, which naive `mcp.*error` regexes misread as an MCP failure.

### Resolution / Insight
Add `--disable plugins --disable remote_plugin --disable apps` alongside `-c mcp_servers.<name>.url=...` and `enabled_tools`. Parse stderr as `TIMESTAMP LEVEL target:`. Fail on WARN/ERROR from targets containing `mcp`, or on ERROR lines mentioning MCP. Exclude `codex_otel::auth_storage`.

### Commands / Code
```sh
codex exec --ephemeral --skip-git-repo-check -s read-only --ignore-user-config --ignore-rules --json \
  --disable plugins --disable remote_plugin --disable apps \
  -c 'mcp_servers.harbor.url="https://…/mcp"' -c 'mcp_servers.harbor.enabled_tools=["find_care","prepare_consultation"]' -
```
See HarborMobile `scripts/first-week-qa/live_agent_consultation.py`.

## SwiftUI root foregroundStyle flattens Form button tint and destructive red
**Date:** 2026-11-29
**Context:** HarborMobile SwiftUI, iOS 27 simulator screenshots
**Tags:** swiftui, accessibility, forms, tint, foregroundStyle, buttons, harbor

### Problem / Observation

`HarborTabs` applies `.foregroundStyle(HarborStyle.navy)` to the whole `TabView`. In the audit screenshots, Form buttons ("Sign out" with `role: .destructive`, "Withdraw this week", "Approve and start this week", "Mark as read", "Back up this brief") render in the same navy as body text. Users cannot tell actions from static rows, and enabled buttons look the same as content.

### Resolution / Insight

Use `.tint` for accent color, not a root `.foregroundStyle`. Put navy text color on the specific text or label views that need it. When you review SwiftUI color, compare the screenshots against the source. A root foreground style overrides the button styling that the code appears to set.

### Commands / Code

```swift
// Avoid on TabView/NavigationStack roots:
// .foregroundStyle(HarborStyle.navy)
TabView { ... }.tint(HarborStyle.teal)
Text(title).foregroundStyle(HarborStyle.navy)   // scope text color locally
```

## swift-frontend fails with "redefinition of module 'SwiftBridging'" under Command Line Tools

- **Tags:** swift, xcrun, swift-frontend, modulemap, CommandLineTools, xcode-select
- **Context:** `xcrun swift-frontend -parse File.swift` on macOS when `xcode-select -p` points at `/Library/Developer/CommandLineTools`.
- **Symptom:** every file fails with `module.modulemap: error: redefinition of module 'SwiftBridging'` (also defined in `bridging.modulemap`), even for parse-only runs.
- **Fix:** point that one command at the full Xcode toolchain without changing global settings:
  ```
  DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun swift-frontend -parse Harbor/FirstWeekViews.swift
  ```

## Voice Lab retention fixtures need a shared clock
**Date:** 2026-11-30
**Context:** Harbor Voice Lab API tests
**Tags:** Vercel, retention, fake clock, storage

### Problem / Observation
Fixed-date test records expired during the production build because the application used fixture time while its Blob store used wall time. Fixing only the writer made a second reader prematurely reclaim a valid lease.

### Resolution / Insight
Pass the fixture clock to every store sharing that fixture, including cold readers, and to the application. Preserve explicit clock advancement in expiry tests.

### Commands / Code
```js
const now = options.now ?? (() => TIME);
const store = createBlobStore({}, sdk, { now });
const app = createApp({ env: ENV, store, now, ...options });
```
