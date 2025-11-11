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