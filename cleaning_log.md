# Cleaning log — Loom vibration data

Rules were applied in the order specified in `field-notes.md`.

- Missing WAV file: LV-0223, LV-0224.
- Exact duplicate files dropped (kept earlier recording ID): LV-0217 duplicate of LV-0156, LV-0218 duplicate of LV-0163, LV-0219 duplicate of LV-0003, LV-0220 duplicate of LV-0126, LV-0221 duplicate of LV-0017, LV-0222 duplicate of LV-0132.
- No technician condition; reserved for prediction: LV-0006, LV-0008, LV-0052, LV-0058, LV-0104, LV-0180.
- Near-flat signal (standard deviation below 0.01 g): LV-0009, LV-0141, LV-0166, LV-0184.
- Saturated signal (three or more consecutive samples at a 16-bit limit): LV-0046, LV-0076, LV-0121, LV-0136, LV-0176.

All remaining labelled recordings were converted from counts to g using 4096 counts per g. The sample rate was read from each WAV header. No `note` field was used as a model input.
