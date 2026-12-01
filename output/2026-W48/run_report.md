# READY TO POST (2026-W48)

- **PASS** Labels complete: Zero unknown values on company, weights, country, family, release_date, price_tier, reasoning, input_type, size
- **PASS** Sources complete: Every label has a source
- **PASS** Same input, same output: Re-aggregating the same data gave identical numbers
- **PASS** Long tail disclosed: Top-50 coverage for the footer: 94.7%
- **PASS** Coverage: Labeled tokens are 94.7% of all tokens in the latest week (warn under 80%)
- **PASS** Big jump: Open share moved -3.7 points in the latest week (warn over 10)
- **PASS** History restated: No past week's share moved more than 1 point
- [ ] Dan: on the first Monday of the month, the top 5 match openrouter.ai/rankings (token totals within 1%)

## New models this week

- liquid/d1-ultra-20261015: Liquid AI, closed (manual: https://openrouter.ai/api/v1/models/liquid/d1-ultra/endpoints (API only: catalog hugging_face_id is null, only provider is Liquid; LiquidAI Hugging Face has open d1-2B, d1-3B and d1-omni-600M but no d1-ultra; https://www.liquid.ai/blog/open-d1 opens only the small edge models))
- openai/gpt-6.2-astra-20261117: OpenAI, closed (rule: labs.csv default for openai)
- perplexity/pplx-decider-v1.3-20261112: Perplexity, open (rule: lab's Hugging Face account has https://huggingface.co/perplexity-ai/pplx-decider-v1.3 (same name))

## Blank registry fields

- None

## Low-confidence labels to re-check monthly

- inclusionai/ling-3.2-flash-20261113
- qwen/qwen3-coder-plus
- qwen/qwen3.5-flash-20260224
- qwen/qwen3.5-plus-20260216
- qwen/qwen3.6-flash
- qwen/qwen3.8-max-20260803
- qwen/qwen3.8-max-20260902
- z-ai/glm-5.3-flashx-20260918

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

Task snapshots saved so far: 12 (the task mix change column needs one from about 4 weeks earlier)
