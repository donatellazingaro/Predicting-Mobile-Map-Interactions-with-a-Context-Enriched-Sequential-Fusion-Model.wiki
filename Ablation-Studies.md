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