# Config

This page documents the `config.yaml` used by **XES Analyzer** and shows which keys each detector relies on.

---

## File paths

- `LOG_FILE_PATH`: Path to input XES / XES.GZ log.  
- `PDF_OUTPUT_PATH`: Where the PDF report will be written.

---

## Detector timing & attribute keys

- **Attribute remapping**  
  - `TIMESTAMP_KEY`: Event timestamp attribute (e.g., `time:timestamp`)  
  - `ACTIVITY_KEY`: Event label / activity (e.g., `concept:name`)  
  - `USER_KEY`: Actor / performer (e.g., `org:resource` or `requester`)  
  - `STATUS_KEY`: Tx status (EVM logs)  
  - `GAS_KEY`: Gas used (EVM logs)  
  - `GAS_LIMIT_KEY`: Gas limit (EVM logs)
  - `LONG_TRACE_IDENTIFIER`: Trace identifier attribute (e.g., `ident:piid`)

- **Timing / limits**  
  - `TIME_THRESHOLD_SECONDS`: Window for **merge** and **sequence** detectors  
  - `MAX_SEQUENCE_LENGTH`: Max length for short-time sequence mining  
  - `MAX_SEQ_SUGGESTIONS`: Cap for “top-N sequences” shown  
  - `PERCENTILE`: Percentile cutoff for long-trace detection  
  - `MAX_LONG_TRACE_SUGGESTIONS`: How many longest traces to list
  - `MAX_OUT_OF_GAS_SUGGESTIONS`: Cap for “top-N out-of-gas” shown

- **User fallback (when `USER_KEY` is missing)**  
  - `FALLBACK_USER_FROM_TRACE`: If true, pull a trace-level attribute as “user”  
  - `TRACE_USER_ATTR`: Trace attribute to use when fallback is enabled

---

## Feature flags & limits

- **Detectors**
  - `features.merge`: Detect close-in-time consecutive events per user
  - `features.redundancy`: Detect back-to-back duplicate activities
  - `features.sequence`: Mine short-time frequent sequences
  - `features.trace_length`: Flag unusually long traces
  - `features.out_of_gas_exception`: EVM-style: `gas == gasLimit` & `status == 0x0`

- **Severity bucketing**
  ```yaml
  Severity_limits:
    high: 3   # NOTE: key name is intentionally "high" (used by code)
    medium: 2
  ```

---

## Miners & process models

Optional pages in the report and (if Inductive Miner is enabled) a small conformance table.

- `miners.alpha_miner`
- `miners.heuristics_miner`
- `miners.inductive_miner`

> Miner visualizations require Graphviz installed on your system.

---

## Example `config.yaml`

```yaml
# --- File paths ---
LOG_FILE_PATH: "./augur.xes"
PDF_OUTPUT_PATH: "./report.pdf"

# --- XES attribute keys (remap to match your log) ---
TIMESTAMP_KEY: "time:timestamp"
ACTIVITY_KEY: "concept:name"
USER_KEY: "requester"
STATUS_KEY: "txSuccessful"
GAS_KEY: "gasUsed"
GAS_LIMIT_KEY: "gas"
LONG_TRACE_IDENTIFIER: "ident:piid"

# --- Feature flags (enable/disable detectors) ---
features:
  merge: true
  redundancy: true
  trace_length: true
  sequence: true
  out_of_gas_exception: false

# --- Miner toggles (optional process models pages) ---
miners:
  alpha_miner: false
  heuristics_miner: false
  inductive_miner: true

# --- Severity bucketing (counts -> Low/Medium/High) ---
Severity_limits:
  high: 220
  medium: 70

# --- Detector thresholds & limits ---
TIME_THRESHOLD_SECONDS: 60
MAX_SEQUENCE_LENGTH: 7
MAX_SEQ_SUGGESTIONS: 5
PERCENTILE: 99
MAX_LONG_TRACE_SUGGESTIONS: 5
MAX_OUT_OF_GAS_SUGGESTIONS: 5

# --- User fallback (when USER_KEY is missing) ---
FALLBACK_USER_FROM_TRACE: false
TRACE_USER_ATTR: "concept:name"
```


---

## Which keys each detector uses

| Detector | Enable flag | Required attribute keys | Other required config | Notes |
|---|---|---|---|---|
| **Merge candidates** | `features.merge` | `TIMESTAMP_KEY`, `USER_KEY` (recommended), `ACTIVITY_KEY` (for counts by activity) | `TIME_THRESHOLD_SECONDS` | Consecutive events by the same user within the time window. |
| **Redundancy** | `features.redundancy` | `ACTIVITY_KEY` (required), `USER_KEY` (recommended) | — | Back-to-back identical activities (often per user when available). |
| **Short-time sequences** | `features.sequence` | `TIMESTAMP_KEY`, `ACTIVITY_KEY`, `USER_KEY` (recommended) | `TIME_THRESHOLD_SECONDS`, `MAX_SEQUENCE_LENGTH`, `MAX_SEQ_SUGGESTIONS` | Frequent windows (length 3..N) that complete within the time window. |
| **Long traces** | `features.trace_length` | — | `PERCENTILE`, `MAX_LONG_TRACE_SUGGESTIONS`, `LONG_TRACE_IDENTIFIER` | Trace length vs percentile threshold; lists longest traces. |
| **Out-of-gas exception** | `features.out_of_gas_exception` | `STATUS_KEY`, `GAS_KEY`, `GAS_LIMIT_KEY` | — | EVM-style: `status == "0x0"` and `gas == gasLimit`. |


## Next steps
 
- See [[Detectors]] for precise definitions and examples of each detector.