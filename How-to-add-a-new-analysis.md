<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Adding a New Analysis</h1><p>This document describes <strong>step by step</strong> how to add a new analysis method to the project, in a way that is compatible with the existing architecture, configurable, and optionally visualizable.</p><p>The goals are to guarantee:</p><ul><li><p><strong>objective measurements only</strong> (no automatic interpretation),</p></li><li><p>full integration into the pipeline,</p></li><li><p>results usable by the visualization layer <strong>without tight coupling</strong>.</p></li></ul><hr><h2>Pipeline Overview</h2><pre><code>YAML Configuration
   ↓
Registry (identifier → function)
   ↓
Runner (orchestration)
   ↓
Analysis Method
   ↓
AnalysisResult
   ↓
JSON Export (+ optional visualization)
</code></pre><hr><h2>Involved Files</h2><p>When adding a new analysis, the following files may be involved:</p><ul><li><p><code inline="">audio_toolkit/analyses/&lt;category&gt;.py</code> → method implementation</p></li><li><p><code inline="">audio_toolkit/engine/registry.py</code> → method registration</p></li><li><p><code inline="">audio_toolkit/engine/context.py</code> → input data structure</p></li><li><p><code inline="">audio_toolkit/engine/results.py</code> → result structure</p></li><li><p><code inline="">audio_toolkit/engine/runner.py</code> → execution + visualization trigger</p></li><li><p><code inline="">audio_toolkit/visualization/plots.py</code> → graph generation (if needed)</p></li></ul><hr><h2>Step 1 — Choose a Category</h2><p>The category determines:</p><ul><li><p>the Python file to modify,</p></li><li><p>the key used in the YAML configuration.</p></li></ul><p>Existing categories:</p><ul><li><p><code inline="">temporal</code></p></li><li><p><code inline="">spectral</code></p></li><li><p><code inline="">time_frequency</code></p></li><li><p><code inline="">modulation</code></p></li><li><p><code inline="">information</code></p></li><li><p><code inline="">inter_channel</code></p></li><li><p><code inline="">steganography</code></p></li><li><p><code inline="">meta_analysis</code></p></li></ul><p>➡️ Implement the method in the corresponding file.</p><hr><h2>Step 2 — Implement the Analysis Function</h2><h3>Expected Signature</h3><pre><code class="language-python">def my_analysis(context, params) -&gt; AnalysisResult:
    ...
</code></pre><ul><li><p><code inline="">context</code> is <strong>immutable</strong></p></li><li><p><code inline="">params</code> comes from the configuration (merged defaults + overrides)</p></li></ul><h3>Best Practices</h3><ul><li><p>Explicitly validate input parameters</p></li><li><p>Process all channels present in <code inline="">context.audio_data</code></p></li><li><p>Never call another analysis method</p></li><li><p>Never produce conclusions or automatic labels</p></li></ul><hr><h2>Step 3 — Build the AnalysisResult</h2><h3>Available Fields</h3><ul><li><p><code inline="">method</code>: method identifier</p></li><li><p><code inline="">measurements</code>: <strong>raw, serializable data</strong></p></li><li><p><code inline="">metrics</code>: derived scalars (optional)</p></li><li><p><code inline="">anomaly_score</code>: optional numeric indicator</p></li><li><p><code inline="">visualization_data</code>: plot-ready data (optional)</p></li></ul><h3>Important Rules</h3><ul><li><p><strong>Critical information must always be stored in <code inline="">measurements</code></strong></p></li><li><p><code inline="">visualization_data</code> may be dropped during export</p></li><li><p>Avoid booleans such as <code inline="">detected / encoded / in_phase</code></p></li></ul><hr><h2>Step 4 — Add Visualization Data (Optional)</h2><h3>Principle</h3><p><code inline="">visualization_data</code> must contain only <strong>ready-to-plot structures</strong>:</p><ul><li><p>axes</p></li><li><p>series</p></li><li><p>matrices</p></li></ul><p>No computation should be redone in the visualization layer.</p><h3>Example Structures</h3><h4>Time Series</h4><pre><code class="language-python">visualization_data[channel] = {
    "time": t,
    "value": y
}
</code></pre><h4>Spectrum</h4><pre><code class="language-python">visualization_data[channel] = {
    "frequencies": freqs,
    "magnitudes": mags
}
</code></pre><h4>Time-Frequency Representation</h4><pre><code class="language-python">visualization_data[channel] = {
    "times": times,
    "frequencies": freqs,
    "matrix": tf
}
</code></pre><hr><h2>Step 5 — Register the Method</h2><p>In the registry, define:</p><ul><li><p><code inline="">identifier</code>: unique string (used in YAML)</p></li><li><p><code inline="">category</code></p></li><li><p><code inline="">function</code></p></li><li><p><code inline="">default_params</code></p></li></ul><p>Without this step, the method <strong>cannot be executed</strong>.</p><hr><h2>Step 6 — Enable via Configuration</h2><pre><code class="language-yaml">analyses:
  &lt;category&gt;:
    enabled: true
    methods:
      - name: "my_analysis"
        params:
          ...
</code></pre><hr><h2>Step 7 — Verify Full Integration</h2><p>Checklist:</p><ul><li><p>the method runs without visualization</p></li><li><p>the method runs with <code inline="">visualization.enabled = true</code></p></li><li><p>results are present in <code inline="">results.json</code></p></li><li><p>no critical information is lost</p></li></ul><hr><h2>Summary</h2>
Element | Location
-- | --
Computation | analyses/*.py
Activation | registry.py + YAML
Data | AnalysisResult
Plots | plots.py via the runner

<hr><p>This guide defines <strong>the contract</strong> that every new analysis must respect.</p></body></html><!--EndFragment-->
</body>
</html>