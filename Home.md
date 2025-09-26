Welcome to the Log-Driven-Gas-Optimization-for-Smart-Contract wiki!
# Overview

**Smart Contract Analyzer** is a lightweight Python tool that scans XES / XES.GZ event logs and highlights optimization opportunities and anti-patterns in your process data. It produces a clean, self-contained **PDF report** with grouped findings, small charts, and (optionally) discovered **process models** and basic **conformance metrics**.

> Works with standard XES attributes and lets you remap keys (activity, timestamp, user, status, gas, etc.) via `config.yaml`.

---

## What it does

- **Parse logs**: reads `.xes` and `.xes.gz`, groups by trace and (optionally) by user.
- **Run detectors** (see [[Detectors]]):
  - **Merge candidates**: consecutive user events occurring within a short time window.
  - **Redundancy**: identical activities repeated back-to-back.
  - **Short-time sequences**: frequent activity windows (length 3…N) that finish within the threshold.
  - **Long traces**: traces longer than a configurable percentile threshold (always on).
  - **Out-of-gas exception** (for EVM-style logs): failed tx (`status=0x0`) where `gas == gasLimit`.
- **Score severity**: buckets findings into **Low/Medium/High** using thresholds in `config.yaml`.
- **Render report**: page-1 summary + grouped bullets, charts; optional pages with **process models** (Alpha / Heuristics / Inductive Miner) and a small **conformance** table (fitness/precision/generalization).

---

## Inputs & Outputs

**Input**
- XES log: `.xes` or `.xes.gz`
- `config.yaml`: paths, attribute keys, feature flags, thresholds, and optional miners toggles

**Output**
- **PDF report** (path set in `PDF_OUTPUT_PATH`)
- Temporary PNGs for charts and (optionally) miner visualizations

---

## How it works (high level)

1. **Load config** → set paths, attribute keys, features, thresholds.
2. **Parse XES** → iterate traces; optionally derive **user** from a fallback *trace* attribute when missing.
3. **Per-user sequence scan** (inside each trace):
   - Mark **redundancy** when `activity[t] == activity[t-1]`.
   - Mark **merge** when consecutive events are within `TIME_THRESHOLD_SECONDS`.
   - Count sliding **sequences** of length `3..MAX_SEQUENCE_LENGTH` that complete within the threshold.
4. **Global checks**
   - **Out-of-gas** (if enabled): `status == "0x0"` and `gas == gasLimit`.
   - **Long traces**: length > `percentile(PERCENTILE)`, list top `NUM_LONGEST_TRACES`.
5. **Severity mapping**  
   Counts → `Low/Medium/High` via limits defined under `Severity_limits` in `config.yaml`.

---

## Next steps

- See [[Config]] for all keys and examples.  
- See [[Detectors]] for precise definitions and examples of each detector.
