<html><head></head><body><h1>Home</h1>
<p>Welcome to the <strong>Predicting‑Mobile‑Map‑Interactions‑with‑a‑Context‑Enriched‑Sequential‑Fusion‑Model</strong> wiki. This project studies how real‑world mobile map interaction can be <strong>predicted</strong> from a marriage of two information streams:</p>
<ol>
<li>
<p><strong>Sequential behavior</strong> (tappigraphy time series; LSTM backbone)</p>
</li>
<li>
<p><strong>Context</strong> (urban form metrics + individual traits)</p>
</li>
</ol>
<p>The central question is simple to state and rich to answer: <em>does context help us anticipate when a person will interact with a mobile map app?</em> Here you will find a practical guide to the codebase, data formats, training routines, explainability tools, and ablation studies.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li>
<p>[[Overview]]</p>
</li>
<li>
<p>[[Quickstart]]</p>
</li>
<li>
<p>[[Data &amp; File Layout]]</p>
</li>
<li>
<p>[[Models &amp; Architecture]]</p>
</li>
<li>
<p>[[Fusion Context Module]]</p>
</li>
<li>
<p>[[Training &amp; Evaluation]]</p>
</li>
<li>
<p>[[Explainability (SHAP)]]</p>
</li>
<li>
<p>[[Ablation Studies]]</p>
</li>
<li>
<p>[[Results Artifacts]]</p>
</li>
<li>
<p>[[Reproducibility &amp; Environment]]</p>
</li>
<li>
<p>[[Troubleshooting &amp; FAQ]]</p>
</li>
<li>
<p>[[Contributing]]</p>
</li>
<li>
<p>[[Citation]]</p>
</li>
<li>
<p>[[License]]</p>
</li>
<li>
<p>[[Changelog]]</p>
</li>
</ul>
<hr>
<h1>Overview</h1>
<p>The repository implements a <strong>context–sequence fusion</strong> approach for binary classification at the session/window level (MAP vs NON‑MAP). A compact <strong>LSTM</strong> summarizes temporal interaction windows; a small <strong>context head</strong> (with or without an <strong>autoencoder</strong> bottleneck) supplies complementary information from <strong>urban morphology</strong> and <strong>individual differences</strong>.</p>
<h3>Why this design?</h3>
<ul>
<li>
<p>The <strong>LSTM</strong> captures <em>when</em> and <em>how</em> users tap, a signature of interaction intensity and rhythm.</p>
</li>
<li>
<p>The <strong>context branch</strong> encodes <em>where</em> and <em>who</em>: street‑network structure (e.g., orientation entropy, betweenness, circuity) and participant traits (SBSOD, spatial anxiety, gender).</p>
</li>
<li>
<p><strong>Fusion</strong> allows the model to weigh both streams, improving prediction under the ecological variability of the field.</p>
</li>
</ul>
<hr>
<h1>Quickstart</h1>
<pre><code class="language-bash"># 1) Clone your code repository
git clone https://github.com/&lt;YOU&gt;/&lt;REPO&gt;.git
cd &lt;REPO&gt;/projects/computational/"Fusion Context"

# 2) (Optional) create environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt  # or: pip install -r ../../requirements.txt

# 3) Check data are in place (see “Data &amp; File Layout”)
ls data

# 4) Run the main experiment (AE vs Non‑AE)
python fusion_run.py

# 5) Generate SHAP explanations
python fusion_explainability.py
python fusion_shap_posneg.py

# 6) (Optional) Ablation variants
python fusion_ablation_study.py
</code></pre>
<p>To deactivate the environment later:</p>
<pre><code class="language-bash">deactivate
</code></pre>
<hr>
<h1>Data &amp; File Layout</h1>
<p>This module expects <strong>preprocessed</strong> pickles in <code inline="">projects/computational/"Fusion Context"/data/</code>:</p>

File | Purpose
-- | --
aligned_train_sessions.pkl | List of (session_id, T×F tensor, label) for training windows
aligned_dev_sessions.pkl | Same for development/validation
aligned_test_sessions.pkl | Same for held‑out test
fusion_context_train.pkl | List of (session_id, 8‑D context vector, label) for train
fusion_context_dev.pkl | Same for dev
fusion_context_test.pkl | Same for test


<p><strong>Context vector (8‑D, fixed order):</strong></p>
<pre><code>[ betweenness, closeness, degree, orientation_entropy, circuity,
  Sense_of_Direction, Spatial_Anxiety, Gender ]
</code></pre>
<hr>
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
<h1>Training &amp; Evaluation</h1>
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
<h1>Explainability (SHAP)</h1>
<pre><code>python fusion_explainability.py
python fusion_shap_posneg.py
</code></pre>
<ul>
<li>
<p>Uses the dev SHAP caches produced by <code inline="">fusion_run.py</code>.</p>
</li>
<li>
<p>Produces summary plots and tables of <strong>mean |SHAP|</strong> per feature.</p>
</li>
<li>
<p><code inline="">fusion_shap_posneg.py</code> separates positive vs negative contributions for clearer storytelling.</p>
</li>
</ul>
<hr>
<h1>Ablation Studies</h1>
<pre><code>python fusion_ablation_study.py
</code></pre>
<p>The script mirrors <code inline="">fusion_run.py</code> and tests three context variants:</p>
<ol>
<li>
<p><strong>Full</strong>: all 8 context features</p>
</li>
<li>
<p><strong>Urban‑only</strong>: first five (street‑network metrics)</p>
</li>
<li>
<p><strong>Traits‑only</strong>: last three (SBSOD, spatial anxiety, gender)</p>
</li>
</ol>
<p>For each variant it trains <strong>Non‑AE</strong> and <strong>AE</strong> fusion heads and reports metrics at the operating point <strong>τ = 0.80</strong> (plus a dev‑tuned τ for diagnostics). Outputs:</p>
<ul>
<li>
<p><code inline="">outputs/ablation_overall.csv</code></p>
</li>
<li>
<p><code inline="">outputs/ablation_perclass.csv</code></p>
</li>
<li>
<p><code inline="">outputs/ablation_map_recall_compare.png</code></p>
</li>
</ul>
<hr>
<h1>Results Artifacts</h1>
<p>Expect to find in <code inline="">outputs/</code>:</p>
<ul>
<li>
<p><code inline="">ae_vs_noae_test_overall.csv</code> — summary metrics (Accuracy, Precision, Recall, F1, PR‑AUC, ROC‑AUC) for both branches</p>
</li>
<li>
<p><code inline="">ae_vs_noae_test_perclass.csv</code> — per‑class Precision/Recall/F1 and supports</p>
</li>
<li>
<p><code inline="">shap_cache_*.npz</code> — cached arrays for reproducible SHAP runs</p>
</li>
<li>
<p><code inline="">shap_*_posneg_*.png</code> — contribution plots</p>
</li>
<li>
<p><code inline="">ablation_*.csv</code> and <code inline="">ablation_map_recall_compare.png</code> — sensitivity analyses</p>
</li>
</ul>
<hr>
<h1>Reproducibility &amp; Environment</h1>
<ul>
<li>
<p>Set seeds for NumPy and PyTorch; disable nondeterministic CuDNN features.</p>
</li>
<li>
<p>Pin library versions via <code inline="">requirements.txt</code> or <code inline="">environment.yml</code>.</p>
</li>
<li>
<p>Log the <strong>device</strong>, <strong>checkpoints</strong>, and <strong>output paths</strong> into a run manifest (the code does this automatically).</p>
</li>
</ul>
<p><strong>Virtual environment basics</strong></p>
<pre><code class="language-bash">python -m venv venv
source venv/bin/activate   # enter
deactivate                 # exit
</code></pre>
<hr>
<h1>Troubleshooting &amp; FAQ</h1>
<p><strong>Q1. “Size mismatch for encoder weights (expected 3 or 8)”.</strong><br>
You are probably loading an encoder whose <code inline="">input_dim</code> doesn’t match your context vectors.</p>
<ul>
<li>
<p>Verify the saved checkpoint: <code inline="">python -c "import torch; s=torch.load('models/context_encoder.pt'); print(list(s.keys()))"</code></p>
</li>
<li>
<p>Ensure the loader wraps bare keys with <code inline="">encoder.</code> and strips any <code inline="">decoder.</code> keys. The provided <code inline="">_load_context_encoder_strict</code> already does this.</p>
</li>
<li>
<p>Confirm that the AE was trained on <strong>8‑D</strong> inputs and the fusion script calls <code inline="">_load_context_encoder_strict(..., input_dim=8, latent_dim=3, ...)</code>.</p>
</li>
</ul>
<p><strong>Q2. “My changes don’t take effect.”</strong><br>
You may be running an old bytecode or a different copy of the script.</p>
<ul>
<li>
<p>Call with an absolute path, or run as a module: <code inline="">python -m fusion_run</code></p>
</li>
<li>
<p>Print the function you changed at runtime:<br>
<code inline="">python -c "import inspect, sys; sys.path.append('projects/computational/Fusion Context'); import fusion_run; print(inspect.getsource(fusion_run._load_context_encoder_strict))"</code></p>
</li>
<li>
<p>Clear stale <code inline="">.pyc</code> files: <code inline="">find . -name "*.pyc" -delete</code>.</p>
</li>
</ul>
<p><strong>Q3. “How do I exit the Python REPL?”</strong><br>
<code inline="">exit()</code> or <code inline="">Ctrl‑D</code> (Unix/macOS) / <code inline="">Ctrl‑Z</code> then Enter (Windows).</p>
<p><strong>Q4. “How do I leave the virtualenv?”</strong><br>
<code inline="">deactivate</code>.</p>
<hr>
<h1>Citation</h1>
<p>If you use this code or datasets, please cite:</p>
<pre><code class="language-bibtex">@misc{zingaro2025fusion,
  title  = {Predicting Mobile Map Interactions with a Context-Enriched Sequential Fusion Model},
  author = {Zingaro, Donatella and collaborators},
  year   = {2025},
  note   = {GitHub repository},
  howpublished = {\url{https://github.com/&lt;YOU&gt;/&lt;REPO&gt;}}
}
</code></pre>
<p>Replace <code inline="">&lt;YOU&gt;/&lt;REPO&gt;</code> with your actual GitHub path. If a journal article is available, prefer that citation.</p>
<hr>

<h1>Changelog</h1>
<ul>
<li>
<p><strong>v1.0</strong> — Initial public release: fusion baselines (AE &amp; Non‑AE), SHAP pipeline, ablation scripts, and reproducibility manifest.</p>
</li>
</ul>
<hr>
