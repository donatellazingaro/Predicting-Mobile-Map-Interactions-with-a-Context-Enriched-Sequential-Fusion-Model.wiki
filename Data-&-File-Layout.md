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
