# READY TO POST (2026-W49)

- **PASS** Labels complete: Zero unknown values on company, weights, country, family, release_date, price_tier, reasoning, input_type, size
- **PASS** Sources complete: Every label has a source
- **PASS** Same input, same output: Re-aggregating the same data gave identical numbers
- **PASS** Long tail disclosed: Top-50 coverage for the footer: 93.4%
- **PASS** Coverage: Labeled tokens are 93.4% of all tokens in the latest week (warn under 80%)
- **PASS** Big jump: Open share moved -6.0 points in the latest week (warn over 10)
- **PASS** History restated: No past week's share moved more than 1 point
- [ ] Dan: on the first Monday of the month, the top 5 match openrouter.ai/rankings (token totals within 1%)

## New models this week

- amazon/ergo-1.0-20261201: Amazon, open (catalog: hugging_face_id Amazon-FMR/Ergo)
- minimax/minimax-m4-20261203: MiniMax, closed (manual: https://minimax.io/blog/m4 (low confidence: API-only for now; MiniMax promised open weights "soon" with no date, after safety reviews; switch to open with size Large (2.74T total parameters) once they are on Hugging Face under MiniMaxAI))
- qwen/qwen4-35b-a3b-20261203: Alibaba, open (catalog: hugging_face_id Qwen/Qwen4-35B-A3B)
- scaledown/toolcall-20261201: ScaleDown, closed (rule: labs.csv default for scaledown)
- stealth/tinsel-alpha: Stealth (undisclosed), stealth (rule: labs.csv default for stealth)
- upstage/solar-mini-4-5-20261125: Upstage, closed (manual: https://openrouter.ai/upstage/solar-mini-4-5 (API-only; OpenRouter calls it proprietary; Upstage Hugging Face has only the solar-mini-4-5-tokenizer, no weights))
- z-ai/glm-5.4-20261202: Z.ai, closed (manual: https://www.implicator.ai/zai-glm-5-4-loop-transformer/ (low confidence: API-only for now; catalog lists zai-org/GLM-5.4 but that repo is not public on Hugging Face as of Dec 7; Z.ai says it will open the weights after safety hardening, no date; switch to open with size Large (about 750B total parameters) once they are on Hugging Face under zai-org))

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

Task snapshots saved so far: 13 (the task mix change column needs one from about 4 weeks earlier)
