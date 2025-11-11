<h1>Fusion Context Module</h1>
<p>This folder houses the end‑to‑end fusion workflow:</p>
<pre><code>Fusion Context/
├── data/
├── models/
├── outputs/
├── fusion_run.py                # AE vs Non‑AE experiment
├── fusion_explainability.py     # SHAP summaries
├── fusion_shap_posneg.py        # Positive/negative SHAP plots
├── fusion_ablation_study.py     # Ablations consistent with fusion_run
└── README.md
</code></pre>
<p>Key expectations:</p>
<ul>
<li>
<p><code inline="">models/context_encoder.pt</code> is the <strong>encoder only</strong> (not the full AE), with keys like <code inline="">encoder.0.weight</code>, etc.</p>
</li>
<li>
<p><code inline="">.. /LSTM/models/best_lstm.pt</code> contains the trained LSTM (the head is ignored when loading).</p>
</li>
</ul>
<hr>