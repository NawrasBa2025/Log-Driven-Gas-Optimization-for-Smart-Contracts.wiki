# Detectors

## Merge candidates

**To enable this detector, set `merge: true` under the `features` section of `config.yaml`.**

### Required config
- `TIMESTAMP_KEY` — used to compute the elapsed time between consecutive events; the merge window is compared against `TIME_THRESHOLD_SECONDS`.
- `USER_KEY` — scopes detection to the same performer; only back-to-back events by the **same user** are considered mergeable.
- `ACTIVITY_KEY` — identifies which two activities are being merged; used to avoid merging across unrelated steps and for labeling results.
- `TIME_THRESHOLD_SECONDS` — maximum allowed gap (in seconds) between two consecutive events to consider them merge candidates.

### Description
Detects when the same user performs two specific activities in quick succession, suggesting they could be merged into a single transaction.

---

## Redundancy

**To enable this detector, set `redundancy: true` under the `features` section of `config.yaml`.**

### Required config
- `ACTIVITY_KEY` — compares adjacent events; if the **same activity** occurs back-to-back it’s flagged as redundant.

**Optional but helpful**
- `USER_KEY` — when present, redundancy is evaluated per user, preventing cross-user duplicates from being flagged.

### Description
Detects identical activities executed back-to-back within the same trace (often by the same user), indicating potential unnecessary repetition.

---

## Short-time sequences

**To enable this detector, set `sequence: true` under the `features` section of `config.yaml`.**

### Required config
- `TIMESTAMP_KEY` — provides the timing needed to ensure the entire subsequence completes within the time window.
- `ACTIVITY_KEY` — defines the symbols for sequence mining; sequences are patterns of these activity labels.
- `TIME_THRESHOLD_SECONDS` — maximum duration allowed for the **whole** subsequence (from first to last event).
- `MAX_SEQUENCE_LENGTH` — upper bound on subsequence length (e.g., search for 3…N where N = this value).

**Optional but helpful**
- `USER_KEY` — when present, sequences are mined per user to avoid stitching events from different performers.

### Description
Detects frequent subsequences of activities (length 3…N) that start and finish within the configured time window, highlighting candidates for batching, automation, or UI streamlining.

---

## Long traces

**To enable this detector, set `trace_length: true` under the `features` section of `config.yaml`.**

### Required config
- `PERCENTILE` — sets the dynamic cutoff; any trace with event count above this percentile is considered “long.”
- `NUM_LONGEST_TRACES` — controls how many of the longest traces are listed for inspection.

### Description
Flags traces whose length (number of events) exceeds the configured percentile threshold and lists the top longest traces to investigate outliers and complexity hotspots.

---

## Out-of-gas exception (EVM)

**To enable this detector, set `out_of_gas_exception: true` under the `features` section of `config.yaml`.**

### Required config
- `STATUS_KEY` — identifies failed transactions (`"0x0"` typically means failure).
- `GAS_KEY` — actual gas consumed; compared to the limit.
- `GAS_LIMIT_KEY` — gas cap for the event/tx; if `gas == gasLimit` alongside a failure status, it’s treated as out-of-gas.

### Description
Detects events where `status == "0x0"` and `gas == gasLimit`, indicating an out-of-gas failure typical in EVM-style execution logs.
