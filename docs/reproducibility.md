# Continuous analysis and reproducibility protocol

These conventions apply when the proposed study moves into implementation.

1. **Freeze local inputs.** Preserve the acquired source files and keep a backup. Track a manifest containing the provider, series, units, coverage, adjustment convention, retrieval time and SHA-256 hashes. Record the transformation commit. The analysis must be able to rebuild from the frozen inputs offline.
2. **Record information availability.** Each forecast row carries its issue time, input cutoff, risk limit, both predicted probabilities, target interval and label availability time. Keep estimated break time and warning issue time separate. Verify that truncating later inputs reproduces the historical forecast.
3. **Separate exploration and confirmation.** Reserve chronological evaluation dates before outcome-oriented plots. Fit and tune using development data and labels available by each fit cutoff. Freeze the primary hypothesis, comparison and split in a protocol commit before inspecting holdout results. Record any subsequent amendment and the dates that informed it.
4. **Track each run.** Record hypothesis, purpose, resolved configuration, seeds, snapshot and split identifiers, Git commit, dependency versions, status and artifacts. Score both models on the same rows. Preserve failures and negative results alongside successful runs.
5. **Trace each published result.** Link every table and figure to its run ID, forecast ledger, rendering code and settings. Check the designated outputs from a clean checkout with local inputs. Record numerical tolerances and identify the verified study release by a Git tag.
