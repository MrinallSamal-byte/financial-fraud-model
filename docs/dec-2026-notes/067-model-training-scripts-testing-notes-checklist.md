# Model training scripts — testing notes: companion checklist

> Companion to [067-model-training-scripts-testing-notes.md](067-model-training-scripts-testing-notes.md) — Financial Fraud Detection Model, 2026-11-29.

## Checklist

- Identify the existing automated tests that already cover this area.
- Note the manual happy-path steps a reviewer can run in a few minutes.
- List edge cases worth adding a test for next (empty, large, and invalid input).
- Record how to run just this area's tests without running the full suite.
- Note any fixtures or seed data the tests depend on.
