# Latency improvements (this update)

Two files changed: **server.py** and **client.html**. Drop them into your repo
(same folder Render builds from), commit, and Render redeploys. No new env vars required.

## What changed
1. **Streaming answers (biggest win).** The answer now appears word-by-word as it's written
   instead of after the whole thing finishes. Time-to-first-word drops from ~several seconds
   to ~1–2s. New endpoint `/ask_stream`; the old `/ask` stays as a fallback.
2. **Retrieval instead of the whole manual.** Each question now sends only the ~10 most
   relevant manual chunks to the model, not the entire manual — about **75–90% less input**
   (Posimat: ~24k → ~2.4k tokens). Lower latency and lower cost, answers stay grounded.
3. **max_tokens 2048 → 1024.** Answers are concise; this trims worst-case generation time.

## Optional tuning (env vars on Render — all have sensible defaults)
- `USE_RETRIEVAL` = `1` (default). Set `0` to always send the full manual (max accuracy,
  slower first token). Small manuals already send in full automatically.
- `TOP_K` = `10` (default). Chunks sent per question. Raise to 14–16 if an answer ever
  misses something; lower to 6–8 for even faster/cheaper.
- `MAX_TOKENS` = `1024` (default). Raise if you want longer answers.
- `MODEL` — for the lowest latency, try a faster model id (e.g. a Haiku-class model) here;
  for the richest answers keep your current Sonnet-class model. It's a one-line env change.

## If the FIRST answer after a quiet period is very slow
That's a Render **cold start** (the instance was idle). Fixes:
- Use an always-on instance type (Render Starter and above don't sleep; Free does).
- Or ping `/health` every few minutes with a free uptime monitor to keep it warm.

Streaming also makes cold starts feel better, because text appears as soon as the model
starts responding.
