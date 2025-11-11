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