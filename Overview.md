The repository implements a context–sequence fusion approach for binary classification at the session/window level (MAP vs NON‑MAP). A compact LSTM summarizes temporal interaction windows; a small context head (with or without an autoencoder bottleneck) supplies complementary information from urban morphology and individual differences.

Why this design?
The LSTM captures when and how users tap, a signature of interaction intensity and rhythm.

The context branch encodes where and who: street‑network structure (e.g., orientation entropy, betweenness, circuity) and participant traits (SBSOD, spatial anxiety, gender).

Fusion allows the model to weigh both streams, improving prediction under the ecological variability of the field.

