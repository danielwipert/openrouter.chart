# READY TO POST (2026-W51)

- **PASS** Labels complete: Zero unknown values on company, weights, country, family, release_date, price_tier, reasoning, input_type, size
- **PASS** Sources complete: Every label has a source
- **PASS** Same input, same output: Re-aggregating the same data gave identical numbers
- **PASS** Long tail disclosed: Top-50 coverage for the footer: 95.0%
- **PASS** Coverage: Labeled tokens are 95.0% of all tokens in the latest week (warn under 80%)
- **PASS** Big jump: Open share moved +6.9 points in the latest week (warn over 10)
- **PASS** History restated: No past week's share moved more than 1 point
- [ ] Dan: on the first Monday of the month, the top 5 match openrouter.ai/rankings (token totals within 1%)

## New models this week

- deepseek/deepseek-v4.1-flash-20261214: DeepSeek, open (catalog: hugging_face_id deepseek-ai/DeepSeek-V4.1-Flash-1214)
- langchain/raven-1-20261208: LangChain, closed (manual: https://hol.org/blog/langchain-raven-1 (weights not released by LangChain; API-only, fine-tuned from open Qwen3.6-35B-A3B))
- mistralai/mistral-5-flash-20261217: Mistral AI, open (catalog: hugging_face_id mistralai/NemoChonk-Flash-422B-A24B-Preview)
- mistralai/mistral-5-nano-20261217: Mistral AI, open (catalog: hugging_face_id mistralai/NemoChonk-Nano-95B-A7B-Preview)
- prime-intellect/intellect-4-20261218: Prime Intellect, open (catalog: hugging_face_id PrimeIntellect/INTELLECT-4)
- recursive/flint-v1.1-20261202: Recursive, open (catalog: hugging_face_id RecursiveSI/flint-v1.1)
- typesafe/jev-1.16-20261216: TypeSafe AI, closed (rule: labs.csv default for typesafe)

## Blank registry fields

- None

## Low-confidence labels to re-check monthly

- minimax/minimax-m4-20261203
- qwen/qwen3-coder-plus
- qwen/qwen3.5-flash-20260224
- qwen/qwen3.5-plus-20260216
- qwen/qwen3.6-flash
- qwen/qwen3.8-max-20260803
- qwen/qwen3.8-max-20260902
- z-ai/glm-5.3-flashx-20260918
- z-ai/glm-5.4-20261202

## Charts

- charts/weights_share_square.png
- charts/weights_share_portrait.png
- charts/price_tier_share_square.png
- charts/price_tier_share_portrait.png
- charts/free_share_square.png
- charts/free_share_portrait.png
- charts/input_type_share_square.png
- charts/input_type_share_portrait.png
- charts/reasoning_share_square.png
- charts/reasoning_share_portrait.png
- charts/size_share_square.png
- charts/size_share_portrait.png
- charts/company_leaderboard_square.png
- charts/company_leaderboard_portrait.png
- charts/country_leaderboard_square.png
- charts/country_leaderboard_portrait.png
- charts/company_race_square.png
- charts/company_race_portrait.png
- charts/family_race_square.png
- charts/family_race_portrait.png
- charts/company_ranks_square.png
- charts/company_ranks_portrait.png
- charts/family_ranks_square.png
- charts/family_ranks_portrait.png
- charts/launch_curve_square.png
- charts/launch_curve_portrait.png
- charts/task_mix_square.png
- charts/task_mix_portrait.png

Task snapshots saved so far: 17 (the task mix change column needs one from about 4 weeks earlier)
