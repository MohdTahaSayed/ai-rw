# Project log index — December 2026

Project: Comparative study of SFT, RLHF-style (PPO) and GRPO for Windows PE malware classification with small language models. Work done at CNDS, VJTI Mumbai. Target venue: to be confirmed with the manager (the ICML 2027 page lists: main conference abstract 14 Jan 2027 and full paper 22 Jan 2027, workshop application deadline 29 Jan 2027, suggested workshop submission date 30 Apr 2027).

## Date-wise files

| Date | File | What it covers |
|---|---|---|
| 18-19 Dec | `18-12-2026.md`, `19-12-2026.md` | Cleaned dataset, 60:20:20 split, prompt format, checksums |
| 20 Dec | `20-12-2026.md` | Research design, 3x3 grid, decisions taken |
| 21 Dec | `21-12-2026.md` | SFT baseline check, TRL pilot, shared-prompt trainer and its verification |
| 22 Dec | `22-12-2026.md` | Smoke runs that hung, Google Drive rate limits, diagnosis |
| 23 Dec | `23-12-2026.md` | Own Google OAuth client, smoke test passed |
| 24 Dec | `24-12-2026.md` | Full DeepSeek GRPO v3 and SFT-control run, results, v4 decided |
| 24-26 Dec | `26-12-2026.md` | v4 results, Drive-full issue, tokenizer-loader bug, full-validation evaluation of baseline / control / GRPO, decision to freeze v4 and skip v5 |
| 27-28 Dec | `27-12-2026.md` | Reward model (epochs 1 and 2), PPO design and run on DeepSeek, full-validation evaluation of PPO |
| 28-29 Dec | `29-12-2026.md` | Dataset audit, provenance, and the correction of the class names for codes 1, 2 and 4 |
| 29-30 Dec | `30-12-2026.md` | Qwen setup checks (data format, no truncation, prompts rebuilt exactly), Qwen SFT baseline on full validation (0.7119 / 0.6797), lost row-level predictions |
| 30-31 Dec | `31-12-2026.md` | Qwen GRPO and SFT control (250 updates), Drive quota problem and resume, full-validation results for the three Qwen arms |

## Correction (29 Dec)
The class names for codes 1, 2 and 4 in all logs up to 27 Dec are wrong: code 1 is Downloader (not RedLineStealer), code 2 is BankingTrojan (not Downloader), code 4 is RedLineStealer (not BankingTrojan). Metrics are unaffected. Details in `29-12-2026.md`.

## Standing rules
- The test set is not touched for training or tuning. One final evaluation per arm, after the checkpoints are fixed. Report the final update of each arm, not the best checkpoint.
- Preferences for the RLHF-style arm are automatic and derived from ground-truth labels. The paper must call this "RLHF-style training with automatic, ground-truth-derived preferences", not RLHF with human feedback and not RLAIF.
- No secrets (tokens, client secrets, rclone config) in this repository or in notebook outputs that get committed. Clear cell outputs before committing notebooks.
- Every script that tokenizes prompts loads the SFT-time tokenizer files and asserts the token counts of 25 prompts against the dataset's `prompt_tokens` before using the GPU (see 26 Dec).

## Results so far (DeepSeek-Coder 1.3B, full validation, 5,862 rows)
| Arm | Accuracy | Macro-F1 |
|---|---|---|
| Baseline SFT | 0.7409 | 0.7281 |
| SFT-control @250 | 0.7462 | 0.7269 |
| GRPO v4 @250 | 0.7337 | 0.7089 |
| PPO @250 | 0.7131 | 0.6877 |

GRPO is not better than the baseline and is worse than the control (macro-F1 -1.8 points, p < 0.0001 for accuracy). PPO against the learned reward model is significantly worse than the baseline (accuracy -2.8 points, macro-F1 -4.0 points), the control and GRPO (all p < 0.0001). All three continued-training arms push SnakeKeyLogger rows into Spyware; the SFT control does it too. Details in `26-12-2026.md` and `27-12-2026.md`.

## Limitations to state in the paper
- Duplicate feature vectors across splits (twin rows); results are also reported on no-twin rows.
- 216 conflicting-label rows were removed from the original file.
- Possible `TimeDateStamp` shortcut; 18 redundant feature columns.
- Qwen SFT adapter is the step-600 checkpoint (about 0.54 epoch) trained with full-sequence loss.
- The three models use different completion formats in SFT (Qwen answers include an "Evidence:" section); RL stages use label-only output.
- Drive uploads lag training by a minute or two, so the newest Drive checkpoint can be slightly behind.
- GRPO designs v1-v4 were iterated against the validation set (development iterations). Checkpoint monitoring during training used a 499-row validation subset (noise of about 4 points).
- Tokenizer-loader pitfall in transformers 5.20.2 (see 26 Dec).
- The learned reward model is weaker than the SFT policy (held-out accuracy 0.686 against 0.714) and ranks Spyware above SnakeKeyLogger for most true SnakeKeyLogger rows (pairwise 0.39); PPO results are conditional on it.
- PPO makes two passes per batch (500 optimiser steps against 250 for GRPO and the control); LoRA dropout is off during PPO updates; the PPO run was resumed from its update-100 checkpoint after a session restart (not bit-identical to an uninterrupted run).
- One seed per arm; hyper-parameters of PPO were not tuned.

## Pending (as of 28 Dec)
- Qwen2.5-Coder 1.5B and Llama-3.2-3B: GRPO, control, reward model and PPO arms.
- One test-set evaluation per final arm (baseline, control, GRPO, PPO) per model.
- DeepSeek ablations if budget allows: KL strength, reward type, group size; the dropped v5 idea (hard-prompt mining plus confusion-aware reward).
- Confirm with the manager: target venue, and that automatic ground-truth preferences are acceptable for the RLHF side.