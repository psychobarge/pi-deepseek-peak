# Changelog

## 1.3.9 (2026-12-18)

- `/dsp-cost` says "N entries without a rate entry" instead of "N messages": since pi's `pi.appendUsage()`, a `usage` entry can be an extension's usage (e.g. a subagent run), not a message
- Documentation only, no change in the numbers: `usage` entries are no longer described as cache keep-warm requests only. pi stamps them when appended, so a long subagent run is priced at its completion time, not its start (a keep-warm request is maxTokens 1, start ≈ end). DeepSeek models are still re-priced; other models keep pi's stored cost

## 1.3.8 (2026-11-06)

- 2027 Chinese public holidays added to `CHINA_HOLIDAY_RANGES` from the official State Council notice (国办发明电〔2026〕10号, 2026-11-05, <https://www.gov.cn/zhengce/content/202611/content_7085101.htm>); the table previously expired on 2027-01-01, a holiday weekday that would have shown as peak and been billed double
- `npm test` now also requires next year's holidays from November on, so the yearly refresh is flagged before New Year instead of on it. Holiday source moved from publicholidays.cn to gov.cn
- `/dsp-cost` now counts pi's `usage` entries (cache keep-warm requests, on by default), re-priced from their model and timestamp; they are real billed requests and were missing from the total
- `/dsp-cost` keeps pi's stored cost for tool results and compaction/branch summaries instead of re-pricing them with the previous assistant's model, so it matches the footer (`message_end` only patches assistant replies). The `lastModel` guess is gone, and those entries no longer count as "without a rate entry"
- `npm test` now covers the `message_end` handler (the one that rewrites `usage.cost` in the session file): known model re-priced with `responseModel` winning, original message untouched, unknown model and non-assistant messages left alone
- The price formula (input + cache hit + output) now lives in one place, shared by `message_end` and `/dsp-cost`, so the footer and the command cannot drift apart. No change in the numbers
- Config save is atomic (written to `deepseek-peak.json.tmp` then renamed), so pi being killed mid-write no longer leaves a truncated file that silently resets the settings to defaults. The config directory is created if missing, so `/dsp-countdown` and `/dsp-refresh` no longer fail when `PI_CODING_AGENT_DIR` points to a directory that does not exist yet
- `requestCost` returns the cost as a plain number instead of `{ cost, known }`: `known` was only read by the tests
- `ratesFor` removed: it only returned `RATES[model]`, which the three callers now read directly
- Documentation only, no behavior change: the peak/off-peak rate is picked at the instant the request **started** (pi's `timestamp`), which is what the code has always done since 1.3.2. The README, the `message_end` comment and the 1.3.2/1.3.3/1.3.6 entries said "when the request completed", which would need `durationMs` — the wording was wrong, the numbers were not
- The two instants only differ for a request that straddles 01:00/04:00/06:00/10:00 UTC, and DeepSeek does not document whether it bills at receipt or at completion, so the request start is kept

## 1.3.7 (2026-10-01)

- Chinese public holidays are now off-peak in full, per DeepSeek's rule ("peak hours … excluding Chinese public holidays"): status, countdown, `message_end` cost patching and `/dsp-cost` all treat holiday weekdays as off-peak
- Holiday dates are bundled in `extensions/deepseek-peak.ts` (`CHINA_HOLIDAY_RANGES`), taken from <https://publicholidays.cn/> (official 2026 State Council dates). Only the yearly bump is needed, in November when the next year's notice lands; `npm test` fails with a reminder once the table stops covering the current year. Make-up workdays (调休) need no entry — they are always Sat/Sun, already off-peak
- Countdown for long off-peak stretches now uses days: "8d22h" instead of "206h"; gaps under 48h are unchanged ("27h", "1h30m")
- `nextPriceChange` scans 21 days ahead (was 4) so the countdown spans a multi-day holiday instead of going blank
- Status label, commands and config file unchanged (no new key)

## 1.3.6 (2026-09-16)

- Fix silently wrong costs on V4 Pro: the pro→flash routing has been retracted (DeepSeek keeps serving `deepseek-v4-pro` after 2026-09-14 with unchanged billing), so pro messages are billed at the pro rates ($1.32 / $0.044 / $3.96 per 1M at peak, half off-peak) at any date, in `message_end` as well as `/dsp-cost`; the `(routed to flash)` suffix is gone
- Rate table reduced to the two models DeepSeek serves: `deepseek-flash` (V4.1-Flash) and `deepseek-v4-pro` (V4-Pro-0813), with no date-dependent cutover — only the peak/off-peak split varies
- Retired ids (`deepseek-v4-flash`, `deepseek-v4-flash-vision-exp`) and the historical flash rates (pre-2026-09-10: $0.44 / $0.014 / $1.32) are out of the table: those messages keep pi's bundled cost and are listed by `/dsp-cost`. Retired ids still price correctly in practice because the API reports `responseModel: "deepseek-flash"`, which is resolved first
- README: two served models, retired ids, pro billing unchanged, and a note that pro messages written under the old routing keep a flash-based stored cost (footer/`/session`) while `/dsp-cost` recomputes them

## 1.3.5 (2026-09-16)

- Config file now honors `PI_CODING_AGENT_DIR`: it is read from and written to `$PI_CODING_AGENT_DIR/deepseek-peak.json` when that env var is set (leading `~` expanded, matching pi's own agent-dir resolution), and falls back to `~/.pi/agent/deepseek-peak.json` when unset (Thanks kralonur for pointing that out)
- Changing `PI_CODING_AGENT_DIR` does not move an existing config: the extension starts from defaults at the new location and leaves the old file in place
- Selfcheck now asserts the config-path resolution (env unset/empty/absolute/`~`/relative); README wording follows the env var (with the `~/.pi/agent` default called out)

## 1.3.4 (2026-09-10)

- Fix silently wrong costs on V4.1 Flash: the API now reports `responseModel: "deepseek-flash"` for every request (including `deepseek-v4-flash`), and that id was missing from the rate table — `message_end` and `/dsp-cost` fell back to pi's bundled flat rate ($0.14/$0.28/$0.0028 per 1M). `deepseek-flash` is now priced at the V4.1 flash table ($0.30/$0.006/$1.20 at peak, half off-peak)
- Resolve the rate from the id the API reported (`responseModel`) and fall back to the requested id instead of discarding the message when the reported id is unknown
- V4 Pro is routed to V4.1 Flash server-side: from 2026-09-14 12:00 Beijing (= 04:00 UTC) `deepseek-v4-pro` messages are billed at the flash table. `/dsp-cost` shows `pro ... (routed to flash)` from that instant
- `/dsp-cost` lists the unknown model ids when a message keeps pi's bundled cost (`N message(s) without a rate entry (id1, id2) — kept at pi's bundled cost`)
- README: how pi's bundled catalogue lacks `deepseek-flash`, and a `~/.pi/agent/models.json` snippet to add it (needed for vision under the V4.1 id)

## 1.3.3 (2026-09-09)

- Flash series price cut (effective 2026-09-10 12:00 Beijing = 04:00 UTC): `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` messages completing at/after the cutover are priced at the new rates — $0.30 input / $0.006 cache hit / $1.20 output per 1M tokens at peak (half off-peak); messages before it keep the old $0.44 / $0.014 / $1.32 table
- `/dsp-cost` and the stored-cost patch price each message with the table in effect at its completion time, so resumed sessions stay correct across the cutover; pro rates and the peak/off-peak windows are unchanged

## 1.3.2 (2026-08-27)

- `/dsp-refresh`: pick the status auto-refresh interval from a menu — 30s, 1m or 5m (default 5m, unchanged). Saved to `~/.pi/agent/deepseek-peak.json` (`refresh`, in seconds) and applied immediately; the countdown refreshes at the same interval
- `/dsp-countdown` now picks on/off from a menu (no argument needed), mirroring `/dsp-refresh`
- `/dsp-offset` removed: the windows are UTC, so the offset field is dropped from the config
- Correct DeepSeek session pricing: each DeepSeek V4 assistant reply's stored `usage.cost` is patched at `message_end` with the rate in effect when the request completed (peak/off-peak, per model) — pi's footer and `/session` cost totals now reflect the real price
- Add `/dsp-cost`: recomputes the whole session (peak/off-peak split, per-model tokens and cost) from stored messages, correct for sessions resumed from disk; nested tool usage and compaction summaries are attributed to the nearest preceding assistant message
- Add DeepSeek V4 rate table (flash $0.44/$0.014/$1.32, pro $1.32/$0.044/$3.96 per 1M tokens; off-peak = exactly half); legacy `deepseek-chat`/`deepseek-reasoner` messages keep pi's bundled cost
- Selfcheck now covers `requestCost`/`sessionCost` (`npm test`)

## 1.3.1 (2026-08-25)

- Countdown next to the status dot is now on by default (`/dsp-countdown off` to disable); existing configs with `countdown: false` are respected
- Fix crash on session replacement or `/reload`: status timer no longer holds a stale extension ctx (crash reported in #1)
- Timer now tracks the current session's ctx (refreshed on `session_start`, cleared on `session_shutdown`) and stops itself if the ctx ever goes stale

## 1.3.0 (2026-08-24)

- Off-peak all day on weekends (Saturdays/Sundays, Beijing time), per DeepSeek's updated billing rules (effective 2026-08-23)
- Peak windows now match DeepSeek's published rule exactly: Mon-Fri 01:00-04:00 and 06:00-10:00 UTC; `/dsp-offset` no longer shifts the windows (kept for compatibility)
- Add `/dsp-countdown on|off` option: shows the time until the next price change next to the status dot ("DS Peak for 1h30m", "DS Normal for 27h"), refreshed with the 5-minute status check
- Add `scripts/selfcheck.ts` for the peak/countdown logic (`npm test`)

## 1.2.0 (2026-07-28)

- Switch install to `pi install npm:pi-deepseek-peak`
- Add screenshot preview for pi.dev gallery

## 1.1.1 (2025-07-25)

- Fix export format: default export is now the factory function directly (not wrapped in an object)
- Resolves `"Extension does not export a valid factory function"` error

## 1.1.0 (2025-07-25)

- Add `/dsp-offset` command to configure UTC offset
- Persist offset to `~/.pi/agent/deepseek-peak.json`
- Default UTC+2

## 1.0.0 (2025-07-25)

- Initial release
- Status bar indicator for DeepSeek peak hours (UTC)
- Auto-refresh every 5 minutes
