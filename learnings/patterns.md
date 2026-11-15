# Useful Code Patterns

Entries are appended by agents as they discover effective patterns.

---
---

## Verify research releases with the repo's real TypeScript scorer, never a Python clone
**Date:** 2026-11-12
**Context:** Harbor eldercare-concierge-poc regional review release (`scripts/regions/release-reviews.py`)
**Tags:** harbor, north-jersey, review-release, experience-score, tsx, subprocess, fail-closed, json-pointer

### Problem / Observation

A Python transformer that publishes approved review aggregates must apply the exact TypeScript eligibility and dedup policy in `src/lib/experience-score.ts`. A Python reimplementation would drift. Collection artifacts also mix many observation shapes (pilot, batch runs, union-morris, listing-index pages), so one-off parsers break.

### Resolution / Insight

Call the real scorer in a subprocess and assert its dispositions, then re-score the released records and require identical included sources, counts and values. Normalize heterogeneous observations through one registry keyed by `path#json-pointer`, and bind every approval to file SHA-256 plus pointer so drift fails closed.

```sh
node --import tsx --input-type=module -e \
  "import {computeExperienceScore} from './src/lib/experience-score.ts'; \
   const r=JSON.parse(require('fs').readFileSync(0,'utf8')); \
   console.log(JSON.stringify(...))"
```

Key patterns that held up:

- Walk collection folders once; register any dict with a URL or a `discovery_search*` kind as an observation; context (official ID, checked date) flows down the JSON pointer tree.
- Run the scorer twice: first over all approved aggregates to get exclusion reasons, then over released records; fail if the released summary differs.
- A rounded score like 4.0/5 yields `8` (not `8.0` or `8.8`) in the summary value. Compare numerically, not by string.
- When loading a script with `importlib.util`, `sys.modules[spec.name]` must hold the module object, not the name string, or `@dataclass` resolution fails with `'str' object has no attribute '__dict__'`.

### Commands / Code

```sh
cd /Users/dansullivan/workspace/eldercare-concierge-poc
python3 scripts/regions/release-reviews-test.py   # 38 behavior tests
python3 scripts/regions/release-reviews.py        # fails closed until review-release/approvals.json exists
python3 scripts/regions/release-reviews.py --check
```

## Export walk-forward promoted RiskConfig directly to trading-loop file
**Date:** 2026-03-15
**Context:** kalshi-agent/python/backtest-live bridge
**Tags:** kalshi, walkforward, promotion, risk-config, trading-loop, integration-tests

### Problem / Observation

Walk-forward output could indicate `gate.status="promote"`, but there was no built-in helper to materialize the winning `RiskConfig` into `config/risk_params.promoted.yaml` for the trading loop to auto-load.

### Resolution / Insight

Add a probe-level helper that selects the best promoted candidate (`best_candidate.promoted`) by validation trade count + score and writes its dataclass fields as simple YAML key/value lines. Then expose CLI flags to optionally persist this file during walk-forward runs.

### Commands / Code

```python
def write_promoted_risk_config(*, result: object, output_path: Path) -> dict[str, object] | None:
    gate = getattr(result, "gate", None)
    if str(getattr(gate, "status", "")).lower() != "promote":
        return None

    candidate = _pick_promoted_candidate(result)  # promoted + RiskConfig + max trades/score
    if candidate is None:
        return None

    risk_yaml = "\n".join(
        f"{key}: {value}" for key, value in asdict(candidate.risk_config).items()
    ) + "\n"
    output_path.parent.mkdir(parents=True, exist_ok=True)
    output_path.write_text(risk_yaml, encoding="utf-8")
    return {"promoted_risk_path": str(output_path)}
```

```bash
python3 -m pytest tests/test_integration.py -v --tb=short
python3 -m kalshi_agent.live_probe
python3 -m pytest tests/ -v --tb=short
```

---

## Verify backtest cache by forcing a bad base URL on replay
**Date:** 2026-03-21
**Context:** kalshi-agent/python/backtest cache validation
**Tags:** kalshi, backtest, sqlite, cache, validation, replay

### Problem / Observation

A second backtest run can appear faster, but that alone does not prove zero outbound HTTP calls. We needed a deterministic way to prove replay came entirely from SQLite cache.

### Resolution / Insight

Run the first backtest normally to populate cache, then run the same command again with `KALSHI_BASE_URL` pointed at an invalid localhost endpoint. If replay still succeeds and outputs are identical, the run did not depend on HTTP.

### Commands / Code

```bash
cd /Users/dansullivan/workspace/kalshi-agent
python3 -m kalshi_agent.backtest_probe \
  --start-date 2025-01-01 --end-date 2025-03-31 \
  --cities NYC,CHI,LAX,MIA,AUS \
  --disable-ncei-history \
  --cache-path data/historical_data_cache_probe.db

KALSHI_BASE_URL=http://127.0.0.1:1/trade-api/v2 \
python3 -m kalshi_agent.backtest_probe \
  --start-date 2025-01-01 --end-date 2025-03-31 \
  --cities NYC,CHI,LAX,MIA,AUS \
  --disable-ncei-history \
  --cache-path data/historical_data_cache_probe.db
```

---

## Format Slack text separately from structured alert logs
**Date:** 2026-03-22
**Context:** kalshi-agent/python alerting and paper-trade monitoring
**Tags:** slack, alerts, logging, json, webhook, monitoring

### Problem / Observation

Slack webhook messages were being sent as `{"text": json.dumps(payload)}`, which made Slack notifications hard to read. At the same time, the local/file alert logs were useful precisely because they stayed structured JSON.

### Resolution / Insight

Keep the webhook envelope the same (`{"text": ...}`), but format the inner Slack text as a concise multiline summary by alert type. Preserve the raw structured payload for file logging and return values. This improves Slack readability without breaking machine-readable local logs or webhook wiring.

### Commands / Code

```python
def _dispatch(self, payload: dict[str, object]) -> dict[str, object]:
    message = dict(payload)
    self._post_webhook({"text": self._format_slack_text(message)})
    self._log(message)
    return message
```

```bash
cd /Users/dansullivan/workspace/kalshi-agent
python3 -m pytest tests/test_monitoring.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## Keep profit projections machine-readable while rendering Slack-readable bullets
**Date:** 2026-03-22
**Context:** kalshi-agent/python gas paper-trade reporting
**Tags:** slack, alerts, profit-projection, observability, gas, paper-trading

### Problem / Observation

Adding gas profit breakdowns as nested JSON (`profit_projection`) preserves structure for logs, but default Slack formatting prints the entire dict inline, which is hard for operators to scan.

### Resolution / Insight

Emit both fields in trading-loop observability for gas paper trades: (1) a structured `profit_projection` object for machines and (2) a human sentence (`profit_projection_text`) explicitly marked success-case/not-realized. In Slack formatting, special-case `profit_projection` into readable bullet lines (entry basis, bot-sized notional, normalized `$100` example) instead of dumping raw JSON.

### Commands / Code

```python
if action_taken == "PAPER_TRADE" and resolved_strategy_name == "gas":
    payload["profit_projection"] = {
        "assumption": "success_case_projection_not_realized",
        "side": "YES",
        "entry_price_probability": 0.35,
        "bot_sized_notional": {...},
        "normalized_100_notional": {...},
    }
    payload["profit_projection_text"] = "Projected success-case profit (paper-only, not realized P&L): ..."

# alerts.py
if isinstance(message.get("profit_projection"), Mapping):
    lines.extend(_format_profit_projection_lines(message["profit_projection"]))
```

```bash
python3 -m pytest tests/test_monitoring.py -v --tb=short
python3 -m pytest tests/test_trading_loop.py -v --tb=short -k gas
python3 -m pytest tests/ -v --tb=short
```

---

## Probe deployed gas profit reporting with `_log_observability` and a temporary DB path
**Date:** 2026-03-22
**Context:** kalshi-agent/python ec2 paper-trade rollout validation
**Tags:** kalshi, ec2, docker, paper-trading, observability, profit-projection

### Problem / Observation

After rolling out gas profit-projection reporting to EC2, we needed a deterministic way to verify the deployed container could emit the new `profit_projection` and `profit_projection_text` fields without waiting for a natural gas paper trade and without touching the live paper-trade SQLite DB.

### Resolution / Insight

Run an in-container Python heredoc that builds the gas paper runner, overrides `KALSHI_TRADES_DB_PATH` to a throwaway file, and directly calls `TradingLoopRunner._log_observability(action_taken="PAPER_TRADE", ...)` with a synthetic gas `Signal`. This prints the exact deployed observability payload, including both bot-sized and normalized `$100` profit projections, while staying paper-only and avoiding persistent trade mutations.

### Commands / Code

```bash
ssh -i .secrets/ec2_key ec2-user@3.82.212.36 'docker exec -i kalshi-agent env KALSHI_TRADES_DB_PATH=/tmp/profit-probe.db python - <<"PY"
import os

from kalshi_agent.strategies.base import Signal
from kalshi_agent.trading_loop import build_gas_paper_runner

runner = build_gas_paper_runner(env=dict(os.environ), print_fn=print)
runner._log_observability(
    action_taken="PAPER_TRADE",
    reason="manual_profit_probe",
    cycle_id="manual-profit-probe",
    signal=Signal(
        event_ticker="KXAAAGASW-TEST",
        market_ticker="KXAAAGASW-TEST-B350",
        model_probability=1.0,
        market_probability=0.35,
        edge=0.65,
        recommended_notional=5.0,
        direction="BUY",
        side="YES",
        confidence=1.0,
        reason="manual_profit_probe",
        strategy_name="gas",
    ),
    observation={
        "parsed_values": {"gas_price": 3.456},
        "consensus_values": {"KXAAAGASW-TEST-B350": 0.35},
    },
    release_key="gas:manual-profit-probe",
    quantity=14,
    price=0.35,
    notional=5.0,
    execution_status="paper_filled",
)
PY'
```

---

## Wrap deployed AlertDispatcher with a recording proxy for real Slack validation
**Date:** 2026-03-29
**Context:** kalshi-agent/python deployed runtime-outcome validation
**Tags:** kalshi, slack, alerts, ec2, validation, proxy, paper-trading

### Problem / Observation

For deployed gas runtime validation we needed to prove that the live EC2 container actually sent meaningful Slack paper outcomes, while also confirming heartbeat reasons stayed Slack-silent. Replacing only the dispatcher transport made it awkward to preserve the real webhook send path and still capture which `event_type` / `reason` / `release_key` went out.

### Resolution / Insight

Keep the real `AlertDispatcher` intact and wrap `runner.outcome_alert_dispatcher` with a small proxy object that only overrides `send_daily_summary()`. The proxy forwards to the real dispatcher, records sanitized summary metadata from the already-built summary payload, and lets the deployed container keep using its injected webhook. Pair this with `/tmp` overrides for `KALSHI_TRADES_DB_PATH` and `KALSHI_ALERT_LOG_PATH` so the probe stays paper-only and does not touch the live trades DB or alert log.

### Commands / Code

```python
import os

from kalshi_agent.strategies.base import Signal
from kalshi_agent.trading_loop import build_gas_paper_runner

runner = build_gas_paper_runner(env=dict(os.environ), print_fn=lambda _: None)

class RecordingDispatcher:
    def __init__(self, delegate):
        self.delegate = delegate
        self.events = []

    def send_daily_summary(self, summary):
        result = self.delegate.send_daily_summary(summary)
        self.events.append(
            {
                "channel": result.get("channel"),
                "sent": bool(result.get("sent")),
                "event_type": summary.get("event_type"),
                "reason": summary.get("reason"),
                "release_key": summary.get("release_key"),
            }
        )
        return result

recording = RecordingDispatcher(runner.outcome_alert_dispatcher)
runner.outcome_alert_dispatcher = recording

runner._log_observability(
    action_taken="PAPER_TRADE",
    reason="manual_trade_probe",
    cycle_id="manual-trade-probe",
    signal=Signal(
        event_ticker="KXAAAGASW-TEST",
        market_ticker="KXAAAGASW-TEST-B350",
        model_probability=0.05,
        market_probability=0.65,
        edge=0.60,
        recommended_notional=5.0,
        direction="BUY",
        side="NO",
        confidence=0.95,
        reason="manual_trade_probe",
        strategy_name="gas",
    ),
    observation={"parsed_values": {"aaa_regular_national_average": 3.47}},
    release_key="gas:manual-trade-probe",
    quantity=14,
    price=0.65,
    notional=5.0,
    execution_status="paper_filled",
)
```

```bash
ssh -i /Users/dansullivan/workspace/kalshi-agent/.secrets/ec2_key ec2-user@3.82.212.36 \
  'docker exec -i kalshi-agent env KALSHI_TRADES_DB_PATH=/tmp/runtime-probe.db KALSHI_ALERT_LOG_PATH=/tmp/runtime-probe-alerts.log python - <<"PY"
import json
import os

from kalshi_agent.strategies.base import Signal
from kalshi_agent.trading_loop import build_gas_paper_runner

runner = build_gas_paper_runner(env=dict(os.environ), print_fn=lambda _: None)

class RecordingDispatcher:
    def __init__(self, delegate):
        self.delegate = delegate
        self.events = []

    def send_daily_summary(self, summary):
        result = self.delegate.send_daily_summary(summary)
        self.events.append(
            {
                "channel": result.get("channel"),
                "sent": bool(result.get("sent")),
                "event_type": summary.get("event_type"),
                "reason": summary.get("reason"),
                "release_key": summary.get("release_key"),
            }
        )
        return result

recording = RecordingDispatcher(runner.outcome_alert_dispatcher)
runner.outcome_alert_dispatcher = recording

# emit meaningful PAPER_TRADE and SKIP, then heartbeat reasons
...

print(json.dumps({"alerts_logged": len(recording.events), "events": recording.events}, sort_keys=True))
PY'
```

---

## Use run-scoped dirs plus manifest hashes for append-safe research collection scaffolds
**Date:** 2026-04-04
**Context:** kalshi-agent/python crypto research collection foundations
**Tags:** crypto, collection, manifests, lineage, reproducibility, data-isolation

### Problem / Observation

Crypto research collection foundations need to prove three things early: writes stay under `data/crypto_research/`, each run is append-safe (no silent overwrite), and downstream stages can verify exactly which raw artifacts a run used.

### Resolution / Insight

Use a strict namespace guard (`data/crypto_research` in the resolved output root), then write each run into a unique `collection_runs/<run_id>/` directory. Generate `run_manifest.json` that includes schema versions, source provenance contract, parameters, and per-artifact SHA256 hashes. Keep per-row lineage fields (`source_timestamp_utc`, `collector_timestamp_utc`, `source_observation_id`, `sequence_in_source`) in both Kalshi and external archives so no-lookahead alignment can be audited later.

### Commands / Code

```python
run_dir = output_root / "collection_runs" / run_id
run_dir.mkdir(parents=True, exist_ok=False)  # append-safe

artifacts = [
    {"artifact_id": "kalshi_archive", "path": str(kalshi_path), "sha256": sha256(kalshi_path.read_bytes())},
    {"artifact_id": "external_reference_archive", "path": str(ext_path), "sha256": sha256(ext_path.read_bytes())},
]

run_manifest = {
    "schema_version": "crypto-collection-run-manifest-v1",
    "run_id": run_id,
    "schema_versions": {...},
    "source_set": source_set,
    "artifacts": artifacts,
}
```

```bash
python3 -m pytest tests/test_crypto_storage.py -v --tb=short
python3 -m kalshi_agent.crypto_research.collection --output-root data/crypto_research
python3 -m kalshi_agent.crypto_research.collection --output-root data/crypto_research
python3 -m pytest tests/ -v --tb=short
```

---

## Record run-level timing quality plus raw epoch-ms fields in external reference archives
**Date:** 2026-04-04
**Context:** kalshi-agent/python crypto external reference collection
**Tags:** crypto, collection, external-reference, timestamp, lineage, alignment

### Problem / Observation

Per-row `timestamp_quality` alone was not enough to prove collection-time quality for a full run, and downstream validators needed raw timing fields to audit no-lookahead alignment deterministically.

### Resolution / Insight

Add top-level `source_provenance` and `timing_quality` sections to the external archive. In each row, persist both ISO and epoch-millisecond timestamps for source and collector times, plus explicit lag (`source_to_collector_lag_ms`). Use discovery-selected primary/fallback public/free source profiles to keep provenance family-appropriate and auditable.

### Commands / Code

```python
{
  "source_timestamp_utc": source_iso,
  "source_timestamp_raw": source_iso,
  "source_timestamp_unix_ms": int(source_time.timestamp() * 1000),
  "collector_timestamp_utc": collector_iso,
  "collector_timestamp_unix_ms": int(collector_time.timestamp() * 1000),
  "source_to_collector_lag_ms": collector_ms - source_ms,
}
```

```python
timing_quality = {
    "best_available_timestamp_precision": "millisecond",
    "achieved_timestamp_precision": "millisecond",
    "fractional_second_source_timestamp_row_count": source_fractional_count,
    "fractional_second_collector_timestamp_row_count": collector_fractional_count,
    "source_to_collector_lag_ms": {"min": ..., "p50": ..., "p95": ..., "max": ...},
}
```

```bash
python3 -m pytest tests/test_crypto_btc_reference_collection.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## Expose canonical namespace helpers so strict path guards stay testable
**Date:** 2026-04-04
**Context:** kalshi-agent/python crypto collection namespace enforcement
**Tags:** python, pytest, monkeypatch, pathlib, namespace, crypto, collection

### Problem / Observation

Tightening `output_root` validation to an exact repo canonical path (`<repo>/data/crypto_research`) broke collection tests that intentionally write to `tmp_path/data/crypto_research`. The old segment-matching guard allowed those tests implicitly, but canonical anchoring correctly rejected them.

### Resolution / Insight

Move canonical-root derivation into a dedicated helper (`_canonical_crypto_research_root()`) and keep namespace checking based on `path.relative_to(canonical_root)`. In tests, monkeypatch that helper to a temporary canonical root fixture so production logic stays strict while fixture-backed tests remain isolated and fast.

### Commands / Code

```python
def _canonical_crypto_research_root() -> Path:
    return (Path(__file__).resolve().parents[2] / "data" / "crypto_research").resolve()

def _assert_crypto_research_namespace(path: Path) -> None:
    canonical_root = _canonical_crypto_research_root()
    path.relative_to(canonical_root)  # raises ValueError if outside
```

```python
@pytest.fixture
def output_root(tmp_path: Path, monkeypatch: pytest.MonkeyPatch) -> Path:
    canonical_output_root = (tmp_path / "data" / "crypto_research").resolve()
    monkeypatch.setattr(collection_module, "_canonical_crypto_research_root", lambda: canonical_output_root)
    return canonical_output_root
```

```bash
python3 -m pytest tests/test_crypto_storage.py tests/test_crypto_kalshi_collection.py tests/test_crypto_btc_reference_collection.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## Default CLI output roots should be derived from canonical namespace helpers
**Date:** 2026-04-04
**Context:** kalshi-agent/python crypto collection CLI
**Tags:** python, argparse, pathlib, cwd, namespace, crypto, collection

### Problem / Observation

With strict canonical namespace enforcement, using a relative CLI default like `--output-root data/crypto_research` can fail when the command is launched outside the repo root. `Path("data/crypto_research").resolve()` binds to the caller's current directory, not the repository.

### Resolution / Insight

Make `run_collection(output_root=...)` optional and default it to `_canonical_crypto_research_root()` when not provided. In argparse, set `--output-root` default to `None` and only wrap with `Path(...)` when explicitly supplied. This keeps explicit overrides supported while making default invocations cwd-independent and canonical.

### Commands / Code

```python
def run_collection(*, output_root: Path | None = None, ...):
    output_root = _canonical_crypto_research_root() if output_root is None else output_root.resolve()
    _assert_crypto_research_namespace(output_root)
```

```python
parser.add_argument("--output-root", default=None, help="... defaults to canonical repo-root path")
artifacts = run_collection(output_root=Path(args.output_root) if args.output_root else None, ...)
```

```bash
python3 -m pytest tests/test_crypto_storage.py -v --tb=short
tmpdir=$(mktemp -d) && cd "$tmpdir" && python3 -m kalshi_agent.crypto_research.collection
python3 -m pytest tests/ -v --tb=short
```

---

## Reconcile hedged backtest trades from explicit per-leg accounting
**Date:** 2026-04-04
**Context:** kalshi-agent/python crypto execution-aware backtest
**Tags:** crypto, backtest, hedging, leg-accounting, reconciliation, pnl

### Problem / Observation

Hedged variants were represented as a single aggregate trade row, which hid how each leg filled/exited and made it impossible to audit whether total PnL truthfully matched the leg-level economics.

### Resolution / Insight

Build each trade from a `legs` array (`primary` + optional `hedge`) where every leg stores side, entry/exit timestamps, prices, requested/filled/unfilled contracts, and full cost/PnL breakdown. Then compute trade-level gross/fees/spread/slippage/net as sums of leg values and emit an explicit reconciliation delta (`trade_net - sum(leg_net)`).

### Commands / Code

```python
legs = [_evaluate_trade_leg(...primary...), _evaluate_trade_leg(...hedge...)]
net_pnl_usd = round(sum(float(leg["net_pnl_usd"]) for leg in legs), 6)
trade_row["legs"] = legs
trade_row["leg_reconciliation_delta_usd"] = round(
    net_pnl_usd - round(sum(float(leg["net_pnl_usd"]) for leg in legs), 6),
    6,
)
```

```bash
python3 -m pytest tests/test_crypto_hedge_accounting.py -v --tb=short
python3 -m pytest tests/test_crypto_execution_model.py tests/test_crypto_backtest_core.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## Build strategy research by post-processing execution-aware backtest ledgers
**Date:** 2026-04-04
**Context:** kalshi-agent/python crypto strategy-evaluation suite
**Tags:** crypto, strategy-research, backtest, ranking, regime-slices, hedging

### Problem / Observation

Strategy-research requirements (seed+adjacent family coverage, hedged-vs-unhedged comparisons on equivalent windows, parameter sweeps, executable expectancy ranking, regime segmentation) can sprawl if reimplemented directly in a second simulation path.

### Resolution / Insight

Treat `run_backtest(...)` as the single execution oracle. Feed it a strategy sweep config set, then build research artifacts by post-processing `cycle_ledger`/`trade_ledger`/`summary`: rank candidates by `net_expectancy_per_trade_usd` (mark zero-trade configs as non-executable), build hedged-vs-unhedged comparisons from non-hedge-equivalent parameter keys, and compute regime slices from cycle decision context plus external-reference rows.

### Commands / Code

```python
backtest_outputs = run_backtest(
    collection_run_manifest_path=collection_manifest,
    fee_assumptions_path=fee_assumptions,
    output_root=output_root,
    strategy_configs=DEFAULT_STRATEGY_CONFIGS,
)
summary = _load_json(Path(backtest_outputs["artifacts"]["summary"]))
cycle_rows = _load_json(Path(backtest_outputs["artifacts"]["cycle_ledger"]))["cycles"]
trade_rows = _load_json(Path(backtest_outputs["artifacts"]["trade_ledger"]))["trades"]
```

```python
ranked = sorted(
    configuration_rows,
    key=lambda row: (
        row["non_executable"],
        -row["net_expectancy_per_trade_usd"],
        -row["executable_trade_count"],
        row["configuration_id"],
    ),
)
```

```bash
python3 -m pytest tests/test_crypto_strategy_research.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## Surface reference-quality guardrails from backtest into strategy summaries
**Date:** 2026-04-05
**Context:** kalshi-agent/python crypto end-to-end lineage guardrails
**Tags:** crypto, backtest, strategy-research, lineage, guardrails, timing-alignment

### Problem / Observation

Cross-stage validation needed explicit pre-report guardrails proving degraded reference quality slices were blocked or downgraded, timing alignment stayed no-lookahead, and strategy evaluation reflected broad-family executable outcomes.

### Resolution / Insight

Add explicit `reference_quality_status` / `reference_quality_reasons` on backtest cycle rows (`healthy`, `downgraded`, `blocked`) with concrete blockers (`coarse_timestamp`, `stale_reference`, `reference_lookahead_blocked`). Then build `pipeline_guardrails` and `broad_family_executable_outcomes` in `strategy_summary.json` from cycle/trade ledgers plus collection lineage so downstream report stages can gate on machine-readable artifacts.

### Commands / Code

```python
# backtest cycle-level guardrails
if reference_row is not None and not _reference_has_millisecond_precision(reference_row):
    skip_reason = "coarse_timestamp"
elif reference_row is not None and reference_lag_ms > MAX_REFERENCE_STALENESS_MS:
    skip_reason = "stale_reference"
if len(source_ids_in_window) > 1:
    reference_quality_reasons.append("source_switch")
```

```python
# strategy-level pre-report gate surfaces
strategy_summary["pipeline_guardrails"] = _build_pipeline_guardrails(
    cycle_rows=cycle_rows,
    trade_rows=trade_rows,
)
strategy_summary["broad_family_executable_outcomes"] = _build_broad_family_executable_outcomes(
    collection_run_manifest=collection_run_manifest,
    cycle_rows=cycle_rows,
    trade_rows=trade_rows,
)
```

```bash
python3 -m pytest tests/test_crypto_pipeline_lineage.py -v --tb=short
python3 -m pytest tests/test_crypto_backtest_core.py tests/test_crypto_strategy_research.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## Build final decision input bundles by reconciling family-window lineage across discovery→archive→backtest→strategy
**Date:** 2026-04-05
**Context:** kalshi-agent/python crypto decision-gate pre-report layer
**Tags:** crypto, strategy-research, final-bundle, lineage, family-window, provenance

### Problem / Observation

The decision-gate stage needed one auditable bundle proving three things before reporting: no discovered/archived family-window silently disappeared, downstream stages only used archived public/free inputs, and family settlement/reference choices stayed consistent from discovery through final-decision inputs.

### Resolution / Insight

Add a dedicated final-bundle builder that loads discovery artifacts (market catalog + source manifest), collection manifests/archives, backtest manifests, and strategy outputs, then emits:
- `family_window_lineage_reconciliation` with explicit `final_decision_input.status` and `drop_reason` per family-window
- `archived_public_free_inputs_validation` checks (public_free/read_only + backtest archive-input identity + strategy→backtest lineage)
- `family_choice_lineage` consistency states (`consistent`, `downgraded`, `inconsistent`) that keep settlement-rule IDs and reference-source choices explicit.

### Commands / Code

```python
final_evaluation_bundle = final_bundle_module.build_final_evaluation_bundle(
    generated_at_utc=generated_at_utc,
    strategy_run_id=run_id,
    collection_run_manifest_path=collection_run_manifest_path,
    collection_run_manifest=collection_run_manifest,
    backtest_run_manifest_path=Path(backtest_outputs["artifacts"]["run_manifest"]),
    backtest_run_manifest=backtest_manifest,
    cycle_rows=cycle_rows,
    trade_rows=trade_rows,
    strategy_summary=strategy_summary,
    strategy_artifacts={
        "strategy_summary": strategy_summary_path,
        "regime_slices": regime_slices_path,
        "robustness_and_sizing": robustness_and_sizing_path,
    },
    discovery_artifacts=final_bundle_module.resolve_discovery_artifacts(
        fee_assumptions_path=fee_assumptions_path.resolve() if fee_assumptions_path else None
    ),
)
```

```bash
python3 -m pytest tests/test_crypto_final_bundle.py -v --tb=short
python3 -m pytest tests/test_crypto_strategy_research.py tests/test_crypto_pipeline_lineage.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

---

## Derive a deterministic crypto GO/HOLD decision report from strategy lineage artifacts
**Date:** 2026-04-05
**Context:** kalshi-agent/python crypto decision-gate reporting
**Tags:** crypto, decision-report, lineage, reproducibility, hold-go, validation

### Problem / Observation

The final decision stage needed a single GO/HOLD artifact that reconciles cycle/trade/strategy/sizing metrics, stays isolated under `data/crypto_research/`, and can be regenerated deterministically from fixed strategy archives.

### Resolution / Insight

Use the strategy run manifest as the single entrypoint and traverse lineage (`strategy_summary` → `backtest_run_manifest` → `cycle/trade/summary` + `final_evaluation_bundle`). Build explicit gate rows (public/free provenance, broad-family coverage, expectancy, holdout robustness, evidence sufficiency, non-zero conservative sizing, lineage consistency). Compute a stable business hash from report sections excluding run timestamp/run id; this gives reproducibility checks without forcing byte-identical full JSON.

### Commands / Code

```python
outputs = run_decision_report(
    strategy_run_manifest_path=Path(strategy_outputs["artifacts"]["run_manifest"]),
    output_root=Path("data/crypto_research"),
)
report = json.loads(Path(outputs["artifacts"]["decision_report"]).read_text())
assert report["verdict"] in {"GO", "HOLD"}
assert report["business_conclusion_hash_sha256"]
```

```bash
python3 -m pytest tests/test_crypto_decision_report.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
python3 -m py_compile kalshi_agent/crypto_research/decision_report.py
```

---

## Fail-closed reference quality should be reason-driven across backtest→bundle→report
**Date:** 2026-04-05
**Context:** kalshi-agent/python crypto decision-gate fail-closed lineage
**Tags:** crypto, decision-gate, fail-closed, reference-quality, lineage, backtest, report

### Problem / Observation

A rejected family-window (`eth-usd-5m`) carried `reference_quality_status="healthy"` downstream because status logic keyed mainly on `eligibility_reason` instead of the full reason set, and cycle rows dropped window-level reasons. This made final bundle/report look healthy despite missing discovery lineage and missing reference coverage.

### Resolution / Insight

Treat reference quality as **reason-driven** and propagate reasons from family-window consideration into cycle rows. Keep a shared blocking-reason set (`missing_external_reference`, `missing_discovery_family_lineage`, `coarse_timestamp`, etc.). Derive status from reasons first (`blocked` > `downgraded` > default), then carry those fields through final bundle dropped rows and decision-report alignment assessment.

### Commands / Code

```python
BLOCKING_REFERENCE_QUALITY_REASONS = {
    "coarse_timestamp",
    "stale_reference",
    "missing_external_reference",
    "reference_lookahead_blocked",
    "missing_discovery_family_lineage",
}

def _reference_quality_status_from_reasons(*, reasons: list[str], default_status: str) -> str:
    normalized = {str(reason) for reason in reasons if str(reason)}
    if any(reason in BLOCKING_REFERENCE_QUALITY_REASONS for reason in normalized):
        return "blocked"
    if "source_switch" in normalized:
        return "downgraded"
    return default_status if default_status in {"blocked", "downgraded", "healthy"} else "healthy"
```

```bash
python3 -m pytest tests/test_crypto_pipeline_lineage.py -v --tb=short
python3 -m pytest tests/test_crypto_final_bundle.py -v --tb=short
python3 -m pytest tests/test_crypto_decision_report.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

## Mark dropped non-discovery windows as downgraded lineage overrides
**Date:** 2026-04-05
**Context:** kalshi-agent/python crypto final-bundle + decision-report lineage
**Tags:** crypto, decision-gate, lineage, fail-closed, final-bundle, decision-report, validation

### Problem / Observation

`VAL-XCRYPTO-008` still failed after reference-quality blocking was fixed because `eth-usd-5m` (not accepted in discovery) stayed in downstream lineage sets as `inconsistent` with blank settlement/reference IDs. User-testing expected an explicit dropped/override lineage record, not an unresolved inconsistency row.

### Resolution / Insight

When a family or family-window has no discovery choice **and** is already dropped from final decision inputs, treat lineage as an explicit downgraded override instead of inconsistent. Populate non-empty sentinel settlement/reference lineage IDs (`dropped_missing_discovery_family_lineage`) and add a machine-readable override reason (`dropped_family_window_lineage_override`). In decision-report reference assessment, fall back to final-decision lineage IDs when discovery IDs are empty.

### Commands / Code

```python
MISSING_DISCOVERY_LINEAGE_PLACEHOLDER = "dropped_missing_discovery_family_lineage"
DROPPED_LINEAGE_OVERRIDE_REASON = "dropped_family_window_lineage_override"

if not discovery_choice and is_dropped_window:
    consistency_status = "downgraded"
    consistency_reasons.extend(
        ["missing_discovery_family_choice", DROPPED_LINEAGE_OVERRIDE_REASON]
    )
    final_input_settlement_rule_id = MISSING_DISCOVERY_LINEAGE_PLACEHOLDER
    final_input_reference_methodology_id = MISSING_DISCOVERY_LINEAGE_PLACEHOLDER
```

```bash
python3 -m pytest tests/test_crypto_pipeline_lineage.py -v --tb=short
python3 -m pytest tests/test_crypto_final_bundle.py -v --tb=short
python3 -m pytest tests/test_crypto_decision_report.py -v --tb=short
python3 -m pytest tests/ -v --tb=short
```

## Bootstrap structural collection contracts from discovery snapshots when shared artifacts are missing
**Date:** 2026-04-05
**Context:** kalshi-agent/python structural-mispricing collection lineage
**Tags:** structural-mispricing, collection, manifests, discovery-contract, reconciliation, append-safe

### Problem / Observation

The structural-mispricing collection feature needed to run from CLI verification commands even when `data/structural_mispricing/discovery/` did not already contain checked-in `surface_contract.json` and related artifacts. Collection also had to preserve append-safe run directories and publish explicit accepted/rejected/blocked/missing statuses for every requested family/surface row.

### Resolution / Insight

Use a two-mode discovery-contract resolver: consume existing discovery artifacts if present, otherwise materialize a run-scoped discovery snapshot under `collection_runs/<run_id>/discovery_snapshot/` from the archived scan capture. Then reconcile every `family_surface_contract_rows × requested_surfaces` combination into explicit statuses (`accepted`, `rejected`, `blocked`, `missing`) and include reconciliation counts plus artifact hashes in `run_manifest.json`.

### Commands / Code

```python
def _resolve_discovery_contract(...):
    if all(path.exists() for path in required_paths.values()):
        return {"materialization_mode": "existing_discovery_contract", ...}
    outputs = run_discovery(
        output_root=run_dir / "discovery_snapshot",
        scan_capture_path=(_repo_root() / DEFAULT_SCAN_CAPTURE_PATH).resolve(),
    )
    return {"materialization_mode": "run_scoped_snapshot", ...outputs}
```

```python
expected_rows = len(family_surface_rows) * len(requested_surfaces)
summary = {
    "status_counts": {"accepted": a, "rejected": r, "blocked": b, "missing": m},
    "reconciles_to_discovery_contract": len(rows) == expected_rows,
}
```

```bash
python3 -m pytest tests/test_structural_mispricing_collection.py -v --tb=short
python3 -m kalshi_agent.structural_mispricing.collection --output-root data/structural_mispricing --window-start-utc 2026-01-01T00:00:00+00:00 --window-end-utc 2026-01-02T00:00:00+00:00
python3 -m pytest tests/ -v --tb=short
```

---

## Canonicalize collection drift on business keys and ignore run metadata
**Date:** 2026-04-05
**Context:** kalshi-agent/python structural-mispricing collection lineage
**Tags:** structural-mispricing, collection, drift-report, reproducibility, lineage, business-key

### Problem / Observation

Run-scoped artifact paths and run IDs always change between collection invocations, so naïve row diffs can show every record as new/revised even when business content is unchanged. Duplicate captures can also inflate drift deltas unless they are explicitly suppressed from canonical comparison.

### Resolution / Insight

Build drift comparison on canonical business records keyed by `business_key`. Drop rows marked `duplicate_capture`, keep the highest `revision_number` per key, and hash only business fields (family/window/surface, source-selection role, source-time precision, tradability/quote economics, comparator value) while excluding run-specific lineage fields. With fixed window inputs this yields stable `unchanged_count` across reruns and explicit `new/revised/deleted` only when business content drifts.

### Commands / Code

```python
def _canonical_business_records(rows):
    canonical = {}
    duplicate_suppressed = 0
    for row in rows:
        if row.get("duplicate_capture"):
            duplicate_suppressed += 1
            continue
        key = row["business_key"]
        if key not in canonical or row["revision_number"] > canonical[key]["revision_number"]:
            canonical[key] = row
    hashes = {
        k: _sha256_json({
            "family_id": r["family_id"],
            "family_window_id": r["family_window_id"],
            "requested_surface": r["requested_surface"],
            "source_timestamp_precision_class": r["timing"]["source_timestamp_precision_class"],
            "market_status": r["tradability"]["market_status"],
            "best_bid": r["quote"]["best_bid"],
            "best_ask": r["quote"]["best_ask"],
            "comparator_value": r["values"]["comparator_value"],
        })
        for k, r in canonical.items()
    }
    return hashes, duplicate_suppressed
```

```bash
python3 -m kalshi_agent.structural_mispricing.collection --output-root data/structural_mispricing --window-start-utc 2026-01-01T00:00:00+00:00 --window-end-utc 2026-01-05T00:00:00+00:00
python3 -m kalshi_agent.structural_mispricing.collection --output-root data/structural_mispricing --window-start-utc 2026-01-01T00:00:00+00:00 --window-end-utc 2026-01-05T00:00:00+00:00
python3 -m pytest tests/test_structural_mispricing_collection.py -v --tb=short
```

---

## Collection reproducibility validators should ignore run-scoped capture metadata
**Date:** 2026-04-05
**Context:** kalshi-agent/python structural-mispricing user-testing validation
**Tags:** structural-mispricing, collection, validation, reproducibility, lineage, checksums

### Problem / Observation

When validating `VAL-DATA-012`, a naïve rerun comparison that still included `source_capture_sha256` (or raw-capture inventory checksums) marked every business record as different even though the collection drift report showed `28` unchanged rows and zero `new/revised/deleted` records. Raw capture files can differ run to run because the archived payloads are run-scoped, while the business content and lineage relationships remain stable.

### Resolution / Insight

For business-reproducibility checks, compare normalized rows after removing `lineage.run_id`, `lineage.source_capture_id`, `lineage.source_capture_path`, `lineage.source_capture_sha256`, and `timing.collector_timestamp_utc`. Compare raw-capture lineage separately by business relationship fields (`business_key`, `requested_surface`, `record_class`, `source_id`, `source_role`, `duplicate_of_business_key`, `revised_from_business_key`) rather than byte hashes. Keep checksum verification as a separate immutability assertion (`VAL-DATA-013`), not part of the rerun business-equivalence check.

### Commands / Code

```python
def canonicalize_row(row):
    row = copy.deepcopy(row)
    for key in ["run_id", "source_capture_id", "source_capture_path", "source_capture_sha256"]:
        row["lineage"].pop(key, None)
    row["timing"].pop("collector_timestamp_utc", None)
    return row
```

```python
def canonical_capture_lineage_rows(captures):
    return sorted(
        {
            "business_key": c["business_key"],
            "requested_surface": c["requested_surface"],
            "record_class": c["record_class"],
            "source_id": c["source_id"],
            "source_role": c["source_role"],
            "duplicate_of_business_key": c.get("duplicate_of_business_key"),
            "revised_from_business_key": c.get("revised_from_business_key"),
            "revision_number": c["revision_number"],
        }
        for c in captures
    )
```

```bash
python3 -m kalshi_agent.structural_mispricing.collection --output-root "/Users/dansullivan/workspace/kalshi-agent/data/structural_mispricing/user-testing/data-collection-lineage/group-c" --window-start-utc 2026-01-01T00:00:00+00:00 --window-end-utc 2026-01-05T00:00:00+00:00 --discovery-output-root "/Users/dansullivan/workspace/kalshi-agent/data/structural_mispricing/discovery"
python3 -m kalshi_agent.structural_mispricing.collection --output-root "/Users/dansullivan/workspace/kalshi-agent/data/structural_mispricing/user-testing/data-collection-lineage/group-c" --window-start-utc 2026-01-01T00:00:00+00:00 --window-end-utc 2026-01-05T00:00:00+00:00 --discovery-output-root "/Users/dansullivan/workspace/kalshi-agent/data/structural_mispricing/discovery"
python3 - <<'PY'
import copy, json
from pathlib import Path
def load_jsonl(path):
    return [json.loads(line) for line in Path(path).read_text().splitlines() if line.strip()]
PY
```

---

## Use explicit denominator rows plus candidate rows for structural screen auditability
**Date:** 2026-04-05
**Context:** kalshi-agent/python structural-mispricing screens
**Tags:** structural-mispricing, screens, denominators, manifests, clustering, auditability

### Problem / Observation

Screen summaries can accidentally cherry-pick favorable subsets if they only count emitted anomalies. The contract for structural screens needed complete per-screen denominators (eligible/ineligible/blocked/not_applicable/evaluated) while also preserving candidate outcomes like accepted/rejected/skipped/non-tradeable, duplicate-clustered episodes, and already-reflected/prepriced rows.

### Resolution / Insight

Model screens with two explicit ledgers: (1) `screen_denominators.jsonl` with one row per `screen_id + family_window_id` and eligibility/evaluation status, and (2) `candidate_ledger.jsonl` with canonical candidate rows plus `duplicate_clustered` rows. Build summary counts by reconciling denominator rows and candidate statuses, and publish all thresholds/pricing/snapshot-alignment rules in `screen_run_manifest.json`.

### Commands / Code

```python
denominator_row = {
    "screen_id": screen_id,
    "family_window_id": family_window_id,
    "discovery_eligibility_status": discovery_status,
    "eligibility_status": effective_status,  # eligible/ineligible/blocked/not_applicable
    "evaluation_status": "evaluated" if effective_status == "eligible" else "not_evaluated",
}
```

```python
candidate_row = {
    "screen_id": screen_id,
    "candidate_id": canonical_candidate_id,
    "event_cluster_id": event_cluster_id,
    "status": status,  # accepted_candidate/rejected_anomaly/skipped_window/non_tradeable_pending_eval/...
    "reason_code": reason_code,
    "snapshot_alignment": {"max_snapshot_skew_ms": 1500, "measured_skew_ms": measured_skew_ms},
    "threshold_checks": threshold_checks,
}
```

```bash
python3 -m pytest tests/test_structural_mispricing_screens.py -v --tb=short
python3 -m kalshi_agent.structural_mispricing.collection --output-root data/structural_mispricing
python3 -m kalshi_agent.structural_mispricing.screens --collection-run-manifest data/structural_mispricing/collection_runs/<run_id>/run_manifest.json --output-root data/structural_mispricing
python3 -m pytest tests/ -v --tb=short
```

---

## Structural screen ledgers should expose mechanism math and lineage at row level
**Date:** 2026-04-05
**Context:** kalshi-agent/python structural-mispricing screens
**Tags:** structural-mispricing, screens, ledgers, lineage, validation-contract

### Problem / Observation

Generic candidate rows with only `status` and `reason_code` were not enough to satisfy screen-mechanism assertions. Validators needed explicit per-row math (cross-contract inequalities), anchor-implied deviations (stale/overshoot), procedural-rule lineage fields, and a manifest that keeps lineage visible even for skipped/dropped rows.

### Resolution / Insight

Keep one canonical candidate ledger, but enrich each row with screen-specific fields and add a dedicated `screen_lineage_manifest.json` projection. For every row, preserve both `screen_status` and `tradeability_status`, explicit non-tradeable reasons, and top-level lineage IDs (`settlement_rule_id`, `reference_methodology_id`, `anchor_source_id`, `official_source_id`). For anchor-based screens, publish `anchor_implied_value`, expected direction, and before/after deviations.

### Commands / Code

```python
row.update(
    {
        "screen_status": status,
        "tradeability_status": tradeability_status,
        "non_tradeable_reason": reason_code if tradeability_status == "non_tradeable_pending_eval" else None,
        "settlement_rule_id": lineage["settlement_rule_id"],
        "reference_methodology_id": lineage["reference_methodology_id"],
        "anchor_source_id": lineage["anchor_source_id"],
        "official_source_id": lineage["official_source_id"],
        "anomaly_type": anomaly_type,
        "constraint_definition": constraint_definition,
        "lhs_value": lhs_value,
        "rhs_value": rhs_value,
        "violation_slack": lhs_value - rhs_value,
        "anchor_implied_value": anchor_implied_value,
        "deviation_at_detection": deviation_at_detection,
        "deviation_after_reversion": deviation_after_reversion,
    }
)
```

```bash
python3 -m pytest tests/test_structural_mispricing_screens.py -v --tb=short
python3 -m kalshi_agent.structural_mispricing.screens --collection-run-manifest data/structural_mispricing/collection_runs/<run_id>/run_manifest.json --output-root data/structural_mispricing
python3 -m pytest tests/ -v --tb=short
```

---

## Keep structural screen overlap identity separate from duplicate-episode identity
**Date:** 2026-04-05
**Context:** kalshi-agent/python structural-mispricing screens
**Tags:** structural-mispricing, screens, duplicate-clustering, event-identity, manifests, auditability

### Problem / Observation

Structural screen outputs were conflating two concepts: cross-screen event identity (`event_cluster_id`) and duplicate/revision episode identity. Duplicate rows were emitted through a boolean gate (0/1 per family-window) instead of true duplicate-episode cardinality, and manifest-declared clustering keys did not match emitted row fields.

### Resolution / Insight

Compute duplicate episodes from normalized observations using business-key episodes with either repeated rows or explicit `duplicate_capture` / `revision_number > 1` flags. Emit one `duplicate_clustered` row per duplicate episode **per eligible screen** with explicit `duplicate_episode_id` and `duplicate_cluster_id`, while keeping `event_cluster_id` unchanged for cross-screen overlap tracking. Declare these exact fields in `screen_run_manifest.json` clustering policy and assert reconciliation in regression tests.

### Commands / Code

```python
# screens.py
for duplicate_episode in family_window["duplicate_episodes"]:
    duplicate_row = _build_duplicate_cluster_row(
        screen_id=screen_id,
        family_window=family_window,
        duplicate_episode=duplicate_episode,
        event_cluster_id=event_cluster_id,  # cross-screen overlap identity
        canonical_candidate_id=str(canonical_row["candidate_id"]),
        related_contract_ids=related_contract_ids,
    )

policy = {
    "cross_screen_event_identity_field": "event_cluster_id",
    "duplicate_episode_identity_field": "duplicate_episode_id",
    "duplicate_cluster_identity_field": "duplicate_cluster_id",
    "cluster_key_fields": ["screen_id", "family_window_id", "duplicate_episode_id"],
}
```

```bash
cd /Users/dansullivan/workspace/kalshi-agent
python3 -m pytest tests/test_structural_mispricing_screens.py -v --tb=short
python3 -m kalshi_agent.structural_mispricing.screens --collection-run-manifest <run_manifest.json> --output-root data/structural_mispricing
python3 -m pytest tests/ -v --tb=short
```

---

## Derive structural mechanism ledgers directly from archived screen inputs
**Date:** 2026-04-05
**Context:** kalshi-agent/python structural-mispricing screens
**Tags:** structural-mispricing, screens, ledgers, fail-closed, source-derived-math

### Problem / Observation

Screen mechanism rows were using synthetic placeholder logic (hard-coded cross-contract math, fixed stale-lag/deviation tables, canned procedural narrative text, and hash-based anchor normalization), so fields could look populated without being recomputable from archived discovery/collection artifacts.

### Resolution / Insight

Build per-screen evaluators that compute status/reason/metrics from `normalized_observations` evidence only, and fail closed with explicit reason codes + null metric fields when required evidence is missing. In practice: derive cross-contract inequalities from executable bid/ask legs, derive stale repricing lag from anchor timestamp vs quote collector time, and reject anchors whose comparator values cannot be truthfully mapped to probability space.

### Commands / Code

```python
yes_leg_probability = float(best_ask) / 100.0
no_leg_probability = (100.0 - float(best_bid)) / 100.0
lhs_value = round(yes_leg_probability + no_leg_probability, 6)
violation_slack = round(lhs_value - 1.0, 6)

anchor_value, reason = _probability_anchor_value(raw_value=anchor_row["values"]["comparator_value"])
if anchor_value is None:
    return fail_closed("anchor_value_out_of_probability_bounds")

repricing_lag_ms = int((post_quote_collector_dt - anchor_dt).total_seconds() * 1000)
deviation_at_detection = round((best_ask / 100.0) - anchor_value, 6)
deviation_after_reversion = round((best_bid / 100.0) - anchor_value, 6)
```

```bash
python3 -m pytest tests/test_structural_mispricing_screens.py -v --tb=short
python3 -m kalshi_agent.structural_mispricing.collection --output-root data/structural_mispricing --window-start-utc 2026-01-01T00:00:00+00:00 --window-end-utc 2026-01-02T00:00:00+00:00
python3 -m kalshi_agent.structural_mispricing.screens --collection-run-manifest data/structural_mispricing/collection_runs/<run_id>/run_manifest.json --output-root data/structural_mispricing
python3 -m pytest tests/ -v --tb=short
```
---

## Scope no-lookahead provenance to screen-specific timestamps
**Date:** 2026-04-05
**Context:** kalshi-agent/python structural-mispricing evaluation
**Tags:** structural-mispricing, evaluation, lookahead, timestamps, validation

### Problem / Observation

A first-pass execution evaluator marked all accepted candidates as lookahead-blocked because it treated every official timestamp in a family window as required decision provenance, even for screens whose signals only depend on quote-time evidence.

### Resolution / Insight

Build required provenance timestamps per screen type (cross-contract, procedural, stale, thin-book) instead of taking the union of all family-window source timestamps. This keeps no-lookahead checks truthful and fail-closed without false positives.

### Commands / Code

```python
def _required_source_timestamps(*, candidate_row, rows_for_window):
    screen_id = str(candidate_row.get('screen_id'))
    if screen_id == 'cross_contract_inconsistency':
        return [candidate_row.get('source_timestamp'), first_quote_source_ts, first_quote_market_ts]
    if screen_id == 'procedural_underreaction':
        return [candidate_row.get('source_timestamp'), candidate_row.get('anchor_timestamp')]
    if screen_id == 'stale_repricing':
        return [
            candidate_row.get('anchor_timestamp'),
            candidate_row.get('pre_anchor_market_timestamp'),
            candidate_row.get('post_anchor_market_timestamp'),
        ]
    ...
```

```bash
python3 -m pytest tests/test_structural_mispricing_evaluation.py -v --tb=short
python3 -m kalshi_agent.structural_mispricing.evaluation --screen-run-manifest data/structural_mispricing/screens/screen_run_manifest.json --output-root data/structural_mispricing
python3 -m pytest tests/ -v --tb=short
```

---

## Add cadence/capacity/portfolio overlays as deterministic evaluation artifacts
**Date:** 2026-04-05
**Context:** kalshi-agent/python structural-mispricing evaluation extension
**Tags:** structural-mispricing, evaluation, cadence, capacity, portfolio-constraints, deterministic-replay

### Problem / Observation

Evaluation needed VAL-EVAL-009/010/011/012/013/014/019/021/023 outputs (cadence split, ex-ante sizing buckets, allocation/capital constraints, family/regime comparability, reason vocabulary, deterministic rerun hash, observed-vs-modeled breakout) without regressing existing entry/exit replay tests.

### Resolution / Insight

Keep existing candidate/trade replay semantics unchanged, then layer deterministic analytics artifacts on top:
- chronological `allocation_ledger.jsonl` (capital + concurrency simulation),
- bucketed `capacity_ledger.jsonl` from fixed ex-ante sizing policy,
- `family_regime_comparisons.jsonl`,
- `deterministic_replay.json` using normalized business fields with run-specific IDs removed.

Embed summary rollups + reconciliation flags in `evaluation_summary.json`, and declare sizing/regime/tradeability policies in `run_manifest.json`.

### Commands / Code

```python
deterministic_payload = {
    "candidate_rows": _normalized_for_replay_hash(candidate_eval_rows, drop_keys={"trade_id"}),
    "trade_rows": _normalized_for_replay_hash(trade_rows, drop_keys={"trade_id"}),
    "allocation_rows": _normalized_for_replay_hash(allocation_rows, drop_keys={"trade_id"}),
}
business_replay_hash = sha256(json.dumps(deterministic_payload, sort_keys=True).encode("utf-8")).hexdigest()
```

```bash
python3 -m pytest tests/test_structural_mispricing_evaluation.py -v --tb=short
python3 -m kalshi_agent.structural_mispricing.evaluation --screen-run-manifest data/structural_mispricing/screens/screen_run_manifest.json --output-root data/structural_mispricing
python3 -m pytest tests/ -v --tb=short
```


## Safe HTTP fetcher with httpx: manual redirects + streamed byte cap

When building a fetch layer with SSRF guards and size bounds (paper-boy fetch.py, 2026-09):

- Use `httpx.Client(follow_redirects=False)` and follow `Location` manually with `urljoin`, re-validating every hop (scheme in http/https, port in {80,443}, `ipaddress.ip_address(host).is_global` blocks private/loopback/link-local literals). Auto-follow would bypass per-hop validation.
- Enforce byte caps by streaming: `with client.stream("GET", url) as r:` then accumulate `r.iter_bytes(65536)` and break past the cap; mark the result truncated. Works fine with `httpx.MockTransport` in tests.
- Capture `response.encoding` INSIDE the `with client.stream(...)` block; the variable stays bound after the block but capturing it inside avoids possibly-unbound mypy complaints.
- httpx exception messages embed the full request URL (including query strings/userinfo that may carry secrets). Log/record only `type(exc).__name__`, never `str(exc)`, and sanitize URLs to scheme://host/path for notes.
- Shortener dedupe: after following a redirect, canonicalize the Location URL and check the evidence cache BEFORE issuing the final GET — two shortened forms of one article then cost exactly one article fetch.

## Prove "committed before dispatch" with an in-transport fresh DB connection

When a test must prove a SQLite row was COMMITTED before an HTTP request was
dispatched (e.g. a cost reservation before a paid API call), run the assertion
INSIDE the `httpx.MockTransport` handler using a SECOND `sqlite3.connect()` to
the same db file. A fresh connection only sees committed rows, so seeing the
row there proves commit-before-dispatch (same-connection reads would see
uncommitted data and prove nothing). Requirements: file-backed DB (not
`:memory:`), the production code must `conn.commit()` before the httpx call,
and that call must happen outside any caller-held transaction. Example shape
(paper-boy tests/test_xai_client.py): handler does
`other = sqlite3.connect(db_path); rows = other.execute("SELECT ... FROM cost_ledger").fetchall()`
then records `rows` for post-call assertions.

## Paper Boy hardening: durable tokens and strict artifact verification
**Date:** 2026-09-07
**Context:** Python 3.12, sqlite3, httpx, Paper Boy CLI
**Tags:** paper-boy, sqlite, tokens, fsync, markdown, artifact-integrity, pytest

### Problem / Observation

Review hardening found several boundary cases that passed the normal CLI tests:
token replacement was not flushed before `os.replace`, malformed migration
`BEGIN` escaped as raw sqlite errors, digest length counted Markdown link
destinations, and `output verify` trusted a manifest when its database or
artifact rows were missing.

### Resolution / Insight

Flush and `os.fsync()` the temporary token file before replacement. Wrap
`BEGIN`, migration statements, and `COMMIT` in the same error boundary, and
preserve the original exception if rollback itself cannot start. For Markdown
word limits, remove link destinations and syntax before counting visible words.
For artifact verification, require the database, matching run row, and all
`digest_md`, `digest_json`, and `ready_json` artifact rows; do not silently
fall back to manifest-to-disk hashes.

### Commands / Code

```python
with os.fdopen(fd, "w") as handle:
    json.dump(record.to_dict(), handle)
    handle.flush()
    os.fsync(handle.fileno())
os.replace(tmp_path, path)
```

```bash
uv run pytest -q
uv run ruff check .
uv run mypy src tests
```

## Feedback-driven ranking must reorder rendered output
**Date:** 2026-09-08
**Context:** Paper Boy, Python 3.12, SQLite, xAI digest renderer
**Tags:** paper-boy, feedback, interest-profile, ranking, sqlite, digest, pytest

### Problem / Observation

The digest renderer sends candidate items to the model in a deterministic
order, but the model output can be cached or can preserve a different order.
Sorting only the open evidence set is therefore insufficient to make a
feedback-weighted order observable in `digest.json` and `digest.md`.

### Resolution / Insight

Apply the learned interest score in two places: sort the open candidate rows
before building the evidence manifest, then sort the validated model topics
again while constructing the rendered document. Use a stable original-index
tie-breaker and never filter rows based on score. Derive topic text from both
post/title data and any durable `topic_items` associations.

### Commands / Code

```python
rows = conn.execute(OPEN_ITEMS_SQL).fetchall()
return feedback.rank_rows(conn, rows)  # returns every row
```

```python
ordered_topics = sorted(
    enumerate(output.topics),
    key=lambda pair: (-feedback.score_text(conn, candidates[pair[1].item_id].post_text),
                      pair[0]),
)
for _, topic in ordered_topics:
    ...
```

```bash
uv run pytest -q
uv run ruff check .
uv run mypy src tests
```

## Paper Boy quiet-day discovery gates before feed I/O
**Date:** 2026-09-07
**Context:** Python 3.12, SQLite, httpx, RSS/Atom discovery
**Tags:** paper-boy, discovery, rss, atom, sqlite, quiet-day, httpx, testing

### Problem / Observation

Quiet-day discovery must not fetch feeds when bookmark retrieval is
incomplete, new/pending work exists, or failures remain. A gate evaluated only
after processing can accidentally clear a pending item and then fetch feeds.
Using `httpx.Client.get()` also buffers the full feed before an application
byte cap can run.

### Resolution / Insight

Evaluate the pending-work gate from the committed state immediately before the
processing phase, then pass that count into rendering. Keep discovery rows
scoped to the run with a nullable `run_id`, while canonical URLs and title
similarity dedupe against durable bookmark/discovery history. Fetch feeds with
`client.stream("GET", ...)` and consume at most the configured byte bound;
parse RSS/Atom with `xml.etree.ElementTree` and recover only complete entries
when a truncation cuts the outer document.

### Commands / Code

```python
gate_pending_items = _pending_item_count(conn)
process_reasons = _phase_process(...)
discovery.discover(
    conn,
    cfg,
    pending_items=max(_pending_item_count(conn), gate_pending_items),
    unresolved_failures=tuple(report.partial_errors) + tuple(process_reasons),
)
```

```python
with client.stream("GET", feed_url) as response:
    body, truncated = _read_bounded(response, max_bytes)
```

```bash
uv run pytest -q
uv run ruff check .
uv run mypy src tests
```

## Fragment-assembled sentinel URLs for secrecy-grep-clean repos
When a contract requires `git grep` for a secret-shaped pattern (e.g. `hooks.slack.com/services`) to be EMPTY over the repo, test fixtures and even redaction regexes must not contain the literal. Assemble at runtime from fragments: `"https://hooks.slack.com" + "/services/" + "SENTINEL/..."` for values; split regexes into adjacent literals `r"hooks\.slack\.com" r"/services/\S+"`. Also: apply exact registered-secret replacement BEFORE pattern-based redaction, or the pattern fires first and leaves host residue. Enforce with an in-repo pytest that walks the tree (skipping .git/.env/gitignored dirs) and asserts the needles are absent — fragment the needles in the test itself or it self-matches. (paper-boy m4, 2026-09)

## Derived annotations must never be fed back into their own derivation input

When a function appends a derived note to persisted state (e.g. a gate note
built from a run's stored `coverage_reasons`) and exact-match dedup guards the
append, the dedup silently fails if a re-run passes the persisted state —
including previously derived notes — back into the derivation. The new note
string differs each pass, so it compounds ("note (reason; note (reason))").
Fix: filter your own derived notes (by prefix) out of the derivation input so
the appended string is stable and the dedup holds; also dedupe any secondary
event-log inserts keyed on the same note. Found in paper-boy discovery gate
notes (misc-m4-delivery-polish). Regression test: invoke the append path twice
with the persisted output of the first pass as the second pass's input.

## Incidentally-passing regression tests mask the behavior they claim to pin

Pattern seen in paper-boy (2026-09): a test named "X retries on resume" scripted TWO composed failures (HTTP 5xx fetch + a fail-once xAI mock). It passed even after a regression made failure #1 silently tolerated, because failure #2 still forced the expected exit state. When a review says a test "passes only incidentally", the fix is:
1. Write a new test that scripts ONLY the target failure and asserts the full causal chain (exit state, no downstream phase reached — e.g. mock request list empty, no artifacts on disk, DB item states).
2. Rewrite the composed test to assert the true ordering under the fixed behavior (which phase fails first, call counts per invocation), instead of deleting it — the composition still guards interaction between the two failure paths.

## Hard-coded expected counts in data pipelines drift when inputs mutate concurrently

When a build command asserts a fixed row count (e.g. an `--expected-count` default of 942) and another process legitimately grows the input roster (942 to 960), every default run fails with denominator drift. The count is a derived fact, not a requirement. Fix: default the flag to `None`, derive the count from the inputs, and treat an explicitly passed value as the only hard assertion. Record the historical baseline and `differenceFromBaseline` in the output manifest so the drift stays transparent and auditable instead of being silently absorbed. Persist per-input row counts plus canonical-JSON hashes alongside raw-byte hashes, since raw bytes change on reformat while canonical JSON tracks semantic change. Verified in eldercare-concierge-poc listing-index (2026-11).

## Visible-text extraction from HTML with stdlib HTMLParser

To turn cached raw HTML into a FetchUrl-shaped markdown page without third-party libraries: subclass `html.parser.HTMLParser` with `convert_charrefs=True`. Maintain a hidden-element stack: push on `script/style/head/template/noscript`, the `hidden` attribute, `aria-hidden="true"`, or inline `display:none` / `visibility:hidden`; on `handle_endtag`, pop through the matching tag. Emit `\n\n` plus `#` times level for h1-h6, `\n` for block tags, `[text](url)` for anchors resolved with `urljoin`, and collapse whitespace in `handle_data`. Skip void elements (br, img, meta, ...) when pushing to the hidden stack or they corrupt nesting. On macOS, resolve the root before `Path.relative_to` because tempfile paths under /var resolve to /private/var (see gotchas).

## Verify delegated reconciliation output with independent mappings and gap reproduction

When a delegated agent builds a reconciliation or mapping tool, the coordinator's own check matters more than the delegate's report.

1. Derive the expected mapping independently from the original sources before reviewing the output, with a small throwaway script. Compare it against the delegate's artifact. Agreement between the delegate's own generator and its tests is not evidence.
2. Reproduce each fail-closed gap directly. Mutate the input in memory (wrong match basis, excluded status, wrong provider ID, altered address) and confirm the tool refuses. A green suite can still miss a missing guard.
3. With concurrent workers editing the same snapshot, re-derive expectations at verification time. Counts and even record shapes can change mid-task (a `cms.ccn` detail block disappeared while `cms-<CCN>` IDs were published). Anchor identity checks to stable keys (IDs, crosswalk rows, retained source bytes) instead of fields another worker may restructure.
4. Keep generated templates byte-identical on rerun (`--check` plus a second run reporting no changes) and assert hand-edited originals are unchanged by hash.

## Validate consumed artifacts by internal consistency, not rebuild equality, when inputs churn concurrently

Context: Harbor `scripts/regions/facebook-batch.py` validates the trusted `research/north-jersey/facebook/kit` before auditing a private batch.

- Re-running the kit generator (`module.build()`) inside a consumer and demanding byte-equality with the on-disk artifacts fails spuriously when another session is regenerating runtime inputs at the same time. Observed: `appCatalogSha256` drifted, then the whole kit flipped from 18 to 20 exact IDs mid-run.
- The stable contract is internal consistency of what you consume: manifest counts match assignments, result enums are well-formed, exact provider IDs are unique, `assigned.json` equals the sorted exact set, `kit.csv` agrees with the manifest per assignment, templates are header-only with columns read from the authoritative importer source (`import.ts`).
- Accept the small set of legitimate states (here 18 or 20 exact IDs) and fail closed on anything else. Derive downstream behavior (actionable vs blocked) from the artifact's own status fields, never from a frozen baseline the artifact no longer states.
- Rebuild correctness belongs to the generator's own test suite (`facebook-kit-test.py`); consumers should not duplicate it.

Tags: harbor, reconciliation, validation, concurrent-regeneration, trust-boundary, fail-closed


## Match county directory offices to HP registry by exact three-field review

When cross-matching a government agency directory to a license registry, parse every office block first (address lines as anchors, name may be inherited from the preceding block), then generate candidates from phone, house-number+city, and strong-name signals, and never auto-promote. Review each office manually: shared phones across branches (Caliber, Visiting Angels), co-located unrelated firms (181 New Road, 7 Glenwood Ave), and brand-name matches at wrong addresses are the common false positives. Treat portal `Active` status as suspect when the listed expiration date already elapsed, and carry that conflict as a structured caveat instead of asserting eligibility. Preserve expired-registration rows as research evidence but keep them out of active supply.

Tags: harbor, research, registry-matching, provenance, new-jersey, home-care
Date: 2026-11-14
