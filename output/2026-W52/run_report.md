# READY TO POST (2026-W52)

- **PASS** Labels complete: Zero unknown values on company, weights, country, family, release_date, price_tier, reasoning, input_type, size
- **PASS** Sources complete: Every label has a source
- **PASS** Same input, same output: Re-aggregating the same data gave identical numbers
- **PASS** Long tail disclosed: Top-50 coverage for the footer: 94.4%
- **PASS** Coverage: Labeled tokens are 94.4% of all tokens in the latest week (warn under 80%)
- **PASS** Big jump: Open share moved +4.3 points in the latest week (warn over 10)
- **PASS** History restated: No past week's share moved more than 1 point
- [ ] Dan: on the first Monday of the month, the top 5 match openrouter.ai/rankings (token totals within 1%)

## New models this week

- anthropic/claude-opus-5.6-20261221: Anthropic, closed (rule: labs.csv default for anthropic)
- anthropic/claude-sonnet-5.6-20261221: Anthropic, closed (rule: labs.csv default for anthropic)
- google/gemini-helium-20261218: Google, closed (rule: labs.csv default for google)
- meta/muse-glimmer-1.5-20261218: Meta, open (catalog: hugging_face_id meta-models/Muse-Glimmer-1.5-30B)
- moonshotai/kimi-k3.2-flash-20261221: Moonshot AI, closed (manual: https://www.kimi.com/en/blog/kimi-k3-2-flash (low confidence: API-only for now; Moonshot AI promised open weights "in the coming weeks" on Dec 22, 2026, no date; total parameters not disclosed; switch to open, with the size tier from the Hugging Face parameter count, once they are on Hugging Face under moonshotai))
- perplexity/pplx-decider-flash-v1.3-20261112: Perplexity, open (rule: lab's Hugging Face account has https://huggingface.co/perplexity-ai/pplx-decider-flash-v1.3 (same name))
- tencent/hy4.1-flash-20261224: Tencent, open (catalog: hugging_face_id tencent/Hy4.1-flash)

## Blank registry fields

- None

## Low-confidence labels to re-check monthly

- minimax/minimax-m4-20261203
- moonshotai/kimi-k3.2-flash-20261221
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

Task snapshots saved so far: 18 (the task mix change column needs one from about 4 weeks earlier)
