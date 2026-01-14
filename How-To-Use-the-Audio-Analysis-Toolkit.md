<html>
<body>
<!--StartFragment--><html><head></head><body><h1>How To Use the Audio Analysis Toolkit</h1><p>This document provides a <strong>practical, end-to-end guide</strong> to using the toolkit: from configuration to execution and result inspection.</p><p>It complements:</p><ul><li><p><em>Adding a New Analysis</em></p></li><li><p><em>Adding Visualizations</em></p></li></ul><p>and focuses on <strong>how to operate the system</strong>, not how to extend it.</p><hr><h2>High-Level Workflow</h2><pre><code>Input Audio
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
</code></pre><hr><h2>Step 1 — Prepare the Input Audio</h2><p>The toolkit expects:</p><ul><li><p>one or more audio files,</p></li><li><p>readable by the underlying audio backend,</p></li><li><p>mono or multi-channel (handled transparently).</p></li></ul><p>No preprocessing (resampling, channel folding, normalization) is assumed unless explicitly configured.</p><hr><h2>Step 2 — Configure the Analyses (YAML)</h2><p>The YAML configuration defines <strong>what is executed</strong>.</p><p>Typical structure:</p><pre><code class="language-yaml">analyses:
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
</code></pre><p>Rules:</p><ul><li><p>disabled categories are skipped entirely,</p></li><li><p>parameters override method defaults,</p></li><li><p>execution order follows the configuration order.</p></li></ul><hr><h2>Step 3 — Configure Visualization (Optional)</h2><p>Visualization is globally controlled via configuration:</p><pre><code class="language-yaml">visualization:
  enabled: true
  formats: [png]
  dpi: 150
  figsize: [10, 4]
</code></pre><p>If disabled:</p><ul><li><p>analyses still compute <code inline="">visualization_data</code>,</p></li><li><p>no figures are generated.</p></li></ul><hr><h2>Step 4 — Run the Pipeline</h2><p>Execution is handled by the runner:</p><ul><li><p>loads configuration,</p></li><li><p>builds the execution context,</p></li><li><p>dispatches analyses via the registry,</p></li><li><p>collects results,</p></li><li><p>optionally triggers visualization.</p></li></ul><p>The runner performs <strong>no analysis logic</strong>.</p><hr><h2>Step 5 — Inspect Results</h2><h3>JSON Results</h3><p>All outputs are exported as structured JSON:</p><ul><li><p>one entry per analysis method,</p></li><li><p>raw measurements preserved,</p></li><li><p>metrics and optional anomaly scores included.</p></li></ul><p>The JSON is the <strong>primary, authoritative output</strong>.</p><hr><h3>Visual Outputs (If Enabled)</h3><p>Generated plots:</p><ul><li><p>are strictly descriptive,</p></li><li><p>never influence results,</p></li><li><p>are reproducible from the JSON data.</p></li></ul><p>Directory layout typically follows:</p><pre><code>output/
 ├─ results.json
 └─ plots/
     ├─ spectral/
     └─ time_frequency/
</code></pre><hr><h2>Common Usage Patterns</h2><h3>Run Without Visualization</h3><p>Use this mode for:</p><ul><li><p>batch processing,</p></li><li><p>statistical post-analysis,</p></li><li><p>automated pipelines.</p></li></ul><h3>Run With Visualization</h3><p>Use this mode for:</p><ul><li><p>exploratory analysis,</p></li><li><p>sanity checks,</p></li><li><p>reporting and documentation.</p></li></ul><hr><h2>Design Constraints to Keep in Mind</h2><ul><li><p>analyses never depend on visualizations,</p></li><li><p>visualizations never recompute data,</p></li><li><p>the runner only orchestrates,</p></li><li><p>interpretation is always external to the toolkit.</p></li></ul><hr><h2>Troubleshooting Checklist</h2><ul><li><p>analysis not executed → check registry + YAML name</p></li><li><p>empty plots → verify <code inline="">visualization_data</code></p></li><li><p>missing channels → inspect <code inline="">context.audio_data</code></p></li><li><p>inconsistent results → confirm parameters and defaults</p></li></ul><hr><h2>Summary</h2>
Task | Responsibility
-- | --
Define what runs | YAML configuration
Compute data | Analyses
Orchestrate | Runner
Store results | JSON export
Display data | Visualization layer

<hr><p>This guide describes <strong>the correct way to use the toolkit</strong>, while keeping its architectural guarantees intact.</p></body></html><!--EndFragment-->
</body>
</html>