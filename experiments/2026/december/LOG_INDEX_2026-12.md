# Project log index — December 2026

Project: Comparative study of SFT, RLHF-style (PPO) and GRPO for Windows PE malware classification with small language models (target: GFM@ICML 2026). Work done at CNDS, VJTI Mumbai.

## Date-wise files

| Date | File | What it covers |
|---|---|---|
| 19 Dec | `2026-12-19_dataset_and_split_audit.md` | Cleaned dataset, 60:20:20 split, prompt format, checksums |
| 20 Dec | `2026-12-20_plan_and_decisions.md` | Research design, 3x3 grid, decisions taken |
| 20-21 Dec | `2026-12-20_21_baseline_pilot_and_trainer.md` | SFT baseline check, TRL pilot, shared-prompt trainer and its verification |
| 21-22 Dec | `2026-12-21_22_smoke_runs_and_drive_problems.md` | Smoke runs that hung, Google Drive rate limits, diagnosis |
| 23 Dec | `2026-12-23_drive_fix_and_deepseek_grpo_run.md` | Own Google OAuth client, smoke test passed, full DeepSeek GRPO and SFT-control run, results |

## Standing rules
- The test set is not touched for training or tuning. One final evaluation per arm, after the checkpoints are fixed.
- Preferences for the RLHF-style arm are automatic and derived from ground-truth labels. The paper must call this "RLHF-style training with automatic, ground-truth-derived preferences", not RLHF with human feedback and not RLAIF.
- No secrets (tokens, client secrets, rclone config) in this repository or in notebook outputs that get committed. Clear cell outputs before committing notebooks.

## Limitations to state in the paper
- Duplicate feature vectors across splits (twin rows); results are also reported on no-twin rows.
- 216 conflicting-label rows were removed from the original file.
- Possible `TimeDateStamp` shortcut; 18 redundant feature columns.
- Qwen SFT adapter is the step-600 checkpoint (about 0.54 epoch) trained with full-sequence loss.
- The three models use different completion formats in SFT (Qwen answers include an "Evidence:" section); RL stages use label-only output.
- Drive uploads lag training by a minute or two, so the newest Drive checkpoint can be slightly behind.
- Checkpoint selection and per-epoch comparisons use a 499-row validation subset (noise of about 2 points).

## Pending (as of 23 Dec)
- DeepSeek GRPO re-run with linear learning-rate decay (`grpo_v4`), both arms.
- Full-validation evaluation and confusion matrices for the chosen DeepSeek checkpoints; then one test-set evaluation per arm.
- RLHF-style (PPO) pipeline: preference pairs, reward model, PPO; pilot on DeepSeek first.
- Qwen2.5-Coder 1.5B and Llama-3.2-3B: GRPO, control and PPO arms.
- DeepSeek ablations if budget allows: KL strength, reward type, group size.
- Confirm with the manager that automatic ground-truth preferences are acceptable for the RLHF side.
