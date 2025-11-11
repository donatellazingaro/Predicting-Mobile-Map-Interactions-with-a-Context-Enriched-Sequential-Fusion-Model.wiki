<h3>1) Train or reuse the Context AE (once)</h3>
<p>If you don’t yet have an encoder checkpoint, use your AE training script to produce <code inline="">models/context_encoder.pt</code>. The encoder must accept <strong>8‑D</strong> inputs and produce a <strong>3‑D</strong> latent.</p>
<h3>2) Run the fusion experiment</h3>
<pre><code>python fusion_run.py
</code></pre>
<p>This will:</p>
<ul>
<li>
<p>Load the frozen LSTM backbone</p>
</li>
<li>
<p>Run <strong>Non‑AE</strong> (raw 8‑D) and <strong>AE</strong> (8→3 latent) branches</p>
</li>
<li>
<p>Train a fusion head for each branch with early stopping on dev loss</p>
</li>
<li>
<p>Evaluate on <strong>dev</strong> (for threshold tuning) and <strong>test</strong> (for final metrics)</p>
</li>
<li>
<p>Save:</p>
<ul>
<li>
<p><code inline="">models/fusion_head_noae.pt</code>, <code inline="">models/fusion_head_ae.pt</code></p>
</li>
<li>
<p><code inline="">outputs/ae_vs_noae_test_overall.csv</code></p>
</li>
<li>
<p><code inline="">outputs/ae_vs_noae_test_perclass.csv</code></p>
</li>
<li>
<p><code inline="">outputs/shap_cache_noae_dev.npz</code>, <code inline="">outputs/shap_cache_ae_dev.npz</code></p>
</li>
</ul>
</li>
</ul>
<hr>