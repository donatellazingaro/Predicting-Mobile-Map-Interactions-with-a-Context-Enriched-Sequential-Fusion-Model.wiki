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