<h1>Models &amp; Architecture</h1>
<ul>
<li>
<p><strong>LSTM backbone</strong>: summarizes a sliding window of tappigraphy into a fixed‑length embedding (last hidden state). The LSTM is trained separately; its best checkpoint is reused (“frozen”) during fusion.</p>
</li>
<li>
<p><strong>Context branch (Non‑AE)</strong>: a small MLP projects the raw 8‑D context into the fusion space.</p>
</li>
<li>
<p><strong>Context branch (AE)</strong>: an <strong>autoencoder encoder</strong> compresses the 8‑D context to a 3‑D latent; the latent then feeds the same MLP.</p>
</li>
<li>
<p><strong>Fusion head</strong>: concatenates <code inline="">[LSTM_repr ; Context_repr]</code> → MLP → <code inline="">logit</code> → sigmoid.</p>
</li>
</ul>
<p>Typical AE bottleneck: <strong>8 → 16 → 3</strong> (encoder), with a symmetrical decoder for training.</p>
<hr>