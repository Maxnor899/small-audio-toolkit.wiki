# How To Use the Audio Analysis Toolkit (this doc is in progress)

This document provides a **practical, end‑to‑end guide** to using the toolkit: from configuration to execution and result inspection.

It complements:

* *Adding a New Analysis*
* *Adding Visualizations*

and focuses on **how to operate the system**, not how to extend it.

---

## High‑Level Workflow

```
Input Audio
   ↓
YAML Configuration
   ↓
Runner Execution
   ↓
Analyses
   ↓
Results (JSON)
   ↓
Optional Visualizations
```

---

## before all

copy the entire 'small-audio-toolkit' repository to some place of your convenience

let's say C:\

so you got a c:\small-audio-toolkit\...

then copy the c:\small-audio-toolkit\Analysis_examples at the same level and rename it c:\small-audio-toolkit\Analysis


## Step 1 — Prepare the Input Audio

The toolkit expects:

* one or more audio files,
* readable by the underlying audio backend,
* mono or multi‑channel (handled transparently).
input audio should be placed in 

No preprocessing (resampling, channel folding, normalization) is assumed unless explicitly configured.

---

## Step 2 — Configure the Analyses (YAML)

The YAML configuration defines **what is executed**.

please, please, please read [the yaml doc](https://github.com/Maxnor899/small-audio-toolkit/blob/main/docs/technical/01_ANALYSIS_PROTOCOL.md) to understand how important it is

Typical structure:

```yaml
analyses:
  spectral:
    enabled: true
    methods:
      - name: "fft"
        params:
          window: hann
          n_fft: 4096

  time_frequency:
    enabled: true
    methods:
      - name: "stft"
        params:
          hop_length: 512
```

Rules:

* disabled categories are skipped entirely,
* parameters override method defaults,
* execution order follows the configuration order.

---

## Step 3 — Configure Visualization (Optional)

Visualization is globally controlled via configuration:

```yaml
visualization:
  enabled: true
  formats: [png]
  dpi: 150
  figsize: [10, 4]
```

If disabled:

* analyses still compute `visualization_data`,
* no figures are generated.

---

## Step 4 — Run the Pipeline

Execution is handled by the runner:

* loads configuration,
* builds the execution context,
* dispatches analyses via the registry,
* collects results,
* optionally triggers visualization.

The runner performs **no analysis logic**.

---

## Step 5 — Inspect Results

### JSON Results

All outputs are exported as structured JSON:

* one entry per analysis method,
* raw measurements preserved,
* metrics and optional anomaly scores included.

The JSON is the **primary, authoritative output**.

---

### Visual Outputs (If Enabled)

Generated plots:

* are strictly descriptive,
* never influence results,
* are reproducible from the JSON data.

Directory layout typically follows:

```
output/
 ├─ results.json
 └─ plots/
     ├─ spectral/
     └─ time_frequency/
```

---

## Common Usage Patterns

### Run Without Visualization

Use this mode for:

* batch processing,
* statistical post‑analysis,
* automated pipelines.

### Run With Visualization

Use this mode for:

* exploratory analysis,
* sanity checks,
* reporting and documentation.

---

## Design Constraints to Keep in Mind

* analyses never depend on visualizations,
* visualizations never recompute data,
* the runner only orchestrates,
* interpretation is always external to the toolkit.

---

## Troubleshooting Checklist

* analysis not executed → check registry + YAML name
* empty plots → verify `visualization_data`
* missing channels → inspect `context.audio_data`
* inconsistent results → confirm parameters and defaults

---

## Summary

| Task             | Responsibility      |
| ---------------- | ------------------- |
| Define what runs | YAML configuration  |
| Compute data     | Analyses            |
| Orchestrate      | Runner              |
| Store results    | JSON export         |
| Display data     | Visualization layer |

---

This guide describes **the correct way to use the toolkit**, while keeping its architectural guarantees intact.
