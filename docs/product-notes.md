# 9-Cat Draft Assistant — product & design notes

> Carried over from the original Replit-hosted project's `replit.md`; the Replit runtime has since been removed. Treat the code as the source of truth. Mentions of "published"/"preview" below refer to the old Replit workflow; the app now runs on any host (see `docs/DEPLOYMENT.md`).

A personal draft and weekly-lineup companion for Yahoo Fantasy Basketball head-to-head nine-category leagues.

## Run & Operate

- Local dev: `pnpm dev` (API on :8080, web on :5173 with `/api` proxied). Production: `pnpm build && pnpm start` (one server on `PORT`). See `README.md` and `docs/DEPLOYMENT.md`.
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (only needed for the optional legacy Yahoo sessions table)
- Manual drafting stays browser-local and requires no Yahoo credentials. The API server supplies public ESPN projections/injuries and standard Yahoo eligibility from public Draft Analysis data. Legacy OAuth is not a setup step.
- Weekly and Trades screenshot import share the same review flow and require the server-only `GEMINI_API_KEY` environment variable. They call Gemini 3.5 Flash-Lite directly, not a managed AI proxy. Images are transient (no file/database/localStorage storage); only the reviewed roster is saved. Trades import replaces only the selected saved partner, never Weekly; active and bench players both count as regular, and IL requires explicit Yahoo confirmation (or an explicit IL slot read in a clean one-step import; see below). The endpoint is bounded to two concurrent reads and 60 requests/hour per server process, with no automatic paid retries. Screenshot recognition is not Yahoo authentication.
- `pnpm --filter @workspace/api-server run test:yahoo` — synthetic-provider security, state, encryption and HTTP flow tests; no real Yahoo calls
- `pnpm --filter @workspace/api-server run test:draft-data` — current-season forecast parsing, zero-three centers, shooting validation, report freshness and request caching
- `pnpm --filter @workspace/api-server run test:eligibility` — anonymous public Yahoo discovery, actual eligibility, season/format checks, complete pagination, caching and denied-access failures
- `pnpm --filter @workspace/draft-assistant run test:draft` — nine-category scoring, manual pick correction, eligibility overrides, refresh-safe identities and draft persistence
- `pnpm --filter @workspace/draft-assistant run test:weekly` — weekly game-weighted totals, shooting ratios, availability, exhaustive lineup selection and weekly backups
- `pnpm --filter @workspace/draft-assistant run test:trades` — bilateral trade fit, fair-value checks, ownership, capacity, injuries, IL, locks, backups and refresh safety
- `pnpm --filter @workspace/api-server run test:schedule` — inclusive date windows, Eastern game dates, season/status validation, complete schedule retrieval and cache behavior
- `pnpm --filter @workspace/api-server run test:screenshot` — image bounds, Gemini request contract, safe failures and structured response validation
- `pnpm --filter @workspace/api-server run test:actuals` — current-season actual totals, real GP, strict split selection, missing-data handling and cache behavior

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/draft-assistant/src/lib/draft-types.ts` — domain contracts
- `artifacts/draft-assistant/src/lib/draft-engine.ts` — nine-category ranking and roster matching
- `artifacts/draft-assistant/src/lib/weekly-engine.ts` — weekly projections and exhaustive legal-lineup optimization under an explicitly simplified model
- `artifacts/draft-assistant/src/lib/projections.ts` — CSV and draft backup validation
- `artifacts/draft-assistant/src/hooks/use-draft.ts` — shared browser state and persistence
- `artifacts/draft-assistant/src/pages/` — live draft, roster, weekly matchup and settings

## Architecture decisions

- Keep all nine categories positively weighted; increase attention to weak categories only within a cap. **Why:** the user explicitly does not want a punt strategy.
- Use a client-side shared store and downloadable JSON backups for the personal manual draft assistant. **Why:** it should be usable during a draft without accounts, network latency, or a successful Yahoo connection. Browser storage is device/origin-specific, not cloud sync.
- Clearly separate illustrative demo data from supplied season forecasts. **Why:** made-up or stale projections can cause irreversible bad draft picks. Importing a CSV validates its structure, not its forecasting accuracy.
- Use stable draftable-pool baselines rather than renormalizing after each player is taken. **Why:** changing baselines would make roster category strength shift even when the user's roster has not changed.
- Prioritize manual Mine/Taken tracking independently of snake order. **Why:** the user explicitly abandoned Yahoo API connection attempts and wants an easy second-screen companion during the Yahoo live draft. Do not restart Yahoo integration work unless asked.
- Preserve existing draft picks when current data is refreshed, with explicit provenance and separate injury-report times. **Why:** a feed update during a live draft must not erase selections or misrepresent retrieval time as a newly published forecast.
- Use Yahoo for position eligibility and ESPN for projections, injuries and ADP. Manual position corrections take priority. **Why:** the user explicitly chose Yahoo eligibility after the public, no-sign-in route was verified; ESPN eligibility differs from the Yahoo draft.
- Keep any legacy Yahoo credentials/tokens secure and out of draft backups; do not delete them as part of a manual-mode UI change. **Why:** abandoning setup is not consent to delete an existing connection.
- Weekly starters lock for the entire matchup; each category win counts separately in the standings. **Why:** the user confirmed both league rules. Optimize the sum of nine equally valued expected category points, not the chance of at least five wins.
- Keep the current weekly roster separate from draft history after initially seeding from Mine picks. **Why:** the draft is over and the user now needs week-to-week management, including roster changes; editing the weekly team must not rewrite draft picks.
- Keep manually selected weekly slots separate from the optimizer's recommendation. **Why:** the user wants to tweak both lineups, see projections for those exact starters, and explicitly apply the optimal own lineup with a button; recommendations must not silently overwrite edits.

## Product

The `/trades` workspace reads the current Weekly own roster (draft picks only when no Weekly planner exists) and saves separate named partner rosters. Copying a Weekly opponent is a snapshot, not a link or modification to Weekly. Trade partners, confirmed reserve assignments, package filter and untouchables are browser-local and included in normal JSON backups. Projection refresh preserves missing partner identities with a warning instead of deleting roster members. Changing rosters or player inputs hides prior suggestions until a new scan. Trade proposals can be copied but are never sent or applied. Importing a replacement CSV is blocked while saved rosters would be orphaned; current-feed refresh remains supported.

Manual Mine/Taken tracking (with optional legacy snake mode), roster-aware nine-category recommendations, positional filters, shortlist, undo and correction of prior picks, league settings, current ESPN season projections, separately refreshed injury reports, CSV projection imports, and browser persistence with JSON backup/restore. This app neither submits Yahoo picks nor promises calibrated win odds or mathematically optimal picks. Yahoo syncing is out of the current product scope.

The Weekly page supports compact positional editors for both teams, flexible weekly benching and two separate IL slots, matchup dates, injury-aware expected-game overrides and recommended weekly starters. Players move using a desktop drag handle, click/keyboard selection then a slot label, or the dropdown in player Details. Drop targets preview eligibility through the same rules as saved moves; cross-team transfers are blocked. Games stay directly editable; schedule, injury notes, eligibility confirmation and remove controls expand in Details. Source metadata and methodology are collapsed by default; errors remain visible. The sticky action bar keeps Apply optimal and the current model score accessible. Additional bench spaces appear as needed, up to the regular-roster limit; this never increases the 12-player non-IL capacity. Moves to occupied slots are atomic swaps only if both players fit; IL requires manual confirmation of actual Yahoo IL eligibility, not an ESPN Out label. Existing manually selected IL placements migrate as prior user confirmations. Slot maps and confirmations are backed up; incompatible legacy players remain visible for repair rather than being discarded. Counting stats are per-game projections multiplied by expected active games. FG% and FT% are total projected makes divided by total projected attempts; neither player percentages nor season GP are averaged into weekly totals. Only the exact currently selected active players score. Schedules use Eastern game dates; postponed/canceled and non-regular-season games are excluded. Matchup dates are user-specified (1–14 inclusive days) to accommodate shortened/extended Yahoo weeks.

Weekly optimization exhaustively searches legal active subsets, allowing intentional vacancies and more than two benched players, using independent Poisson counting and conditional-binomial shooting normal approximations. Non-IL roster capacity is validated independently of starter/bench allocation. Zero-game players remain on the roster but need not start; IL placements remain fixed during optimization. Current lineup totals are separate from recommended totals; Apply optimal lineup changes only the own active/bench slots and preserves opponent slots, IL and game overrides. It is optimal only under that simplified stated objective/model, not calibrated real-world odds. Out/injured players conservatively default to zero games; questionable/day-to-day default to the schedule with a warning. The user can override availability; no injury label or return date is medical clearance. Weekly state is included in existing browser persistence and JSON backups. Failed or partial schedule windows must never be presented as valid zero-game forecasts. The tool does not submit lineups or change already-locked Yahoo starters.

The Weekly Stats basis control can instead overlay ESPN current-season actual per-game rates on both teams and the optimizer. Draft rankings and saved projection rates remain untouched. `/api/draft-data/actuals` validates source=0, full-season split=0, period=0 and exact current season; explicit totals divide by actual GP. Zero/no-game or incomplete players are excluded from that feed and receive visibly marked projection fallbacks, never artificial zero stats. Under-10-GP samples are flagged. Forecast counting totals and shooting volumes then use the chosen rates times expected weekly games, with bench and IL excluded as before. Selection persists with the weekly planner and in JSON backups. Actuals refresh on focus/periodically with a 15-minute server cache; feed failure or season mismatch disables estimates until recovery or an explicit switch back. ESPN does not publish a last-included-game date in this aggregate feed; retrieval time is labeled separately and the unknown date is explicit. Past-week exploration uses today's retrieved season averages, not historical as-of-week statistics.

## User preferences

The user plays a standard Head-to-Head 9 Category Yahoo Fantasy Basketball league and does not want to punt any categories.
The user's currently requested draft season is 2026–27, explicitly confirmed by the user. Reconfirm for later drafts rather than assuming this remains current.

## Gotchas

- Never represent demo player stats, teams, eligibility, ADP, or availability as verified current-season data.
- Projection CSV numbers are per-game averages; include projected games and makes/attempts for both shooting percentages.
- Changing draft order or replacing a CSV pool after drafting requires an explicit reset; export a backup first. Current-feed refreshes preserve picks and player identities.
- Yahoo eligibility is layered independently over ESPN stats and applied by unique normalized player identity. Source labels distinguish Yahoo, manual corrections and unverified fallbacks. Corrections on the board and roster survive refreshes and resets.
- Use only actual `eligible_positions`, never `eligible_positions_to_add`. Generic G/F/Util roster slots must not be expanded into new PG/SG/SF/PF/C eligibility. Validate the current season, complete pagination and standard position format.
- If new eligibility would invalidate the already-drafted roster, preserve picks and previous positions and visibly flag the affected players; do not silently drop or unassign them.
- Public Yahoo data needs no user sign-in, but is not a guaranteed stable API. On failure keep saved positions, show an error, and never relabel ESPN fallbacks as Yahoo-verified. Standard eligibility may differ from commissioner-specific league overrides.
- Public projection retrieval time is not a forecast publication date. The current ESPN feed does not supply the latter. Show that limitation rather than inventing a date.
- Injury reports are checked separately every five minutes while the board/settings screen is visible. Absence from the report is unknown, not medical clearance.
- Moving to a different URL/domain changes the browser storage origin. Export the existing draft backup and restore it on the new site before drafting there (see `docs/DEPLOYMENT.md`, "Moving your saved session").
- Yahoo setup needs a published HTTPS callback ending in `/api/yahoo/callback`, a Yahoo Web Application with private Fantasy Sports Read (`fspt-r`), `YAHOO_CLIENT_ID`, `YAHOO_CLIENT_SECRET`, `YAHOO_REDIRECT_URI`, and a strong `SESSION_SECRET`. Configure credentials through server environment variables, not source files. Start authorization from the published app in its own browser tab, not an embedded preview.
- Legacy Yahoo OAuth/NBA reads remain implemented but Fantasy access was refused after successful sign-in. Do not claim automatic pick sync or resume troubleshooting as a prerequisite for manual use.

## Pointers

- `docs/maintenance-notes/` — earlier decision notes (league rules, screenshot provider choice, data-source checks).

## Actuals-only players (added after the Replit migration)

When Weekly's Stats basis is season-to-date averages, players with real current-season games but no ESPN projection (so absent from the saved pool) can be found in Weekly/Trades search and matched in screenshot imports. The actuals feed now carries optional `team` and `positions`; a feed player is offered only if both are present and no pool player matches by id or normalized name. A candidate is saved into `state.players` (flag `actualsOnly`, `projectionUnavailable`) only in the same commit as a Weekly/Trades roster that uses him; the draft board, rankings and baselines ignore `actualsOnly` players, and the next projection refresh drops any that no roster uses. Their saved rates are the season-to-date averages when added (never zeros); the actuals basis refreshes them live. Trade suggestions skip `projectionUnavailable` players, so they can be rostered but not proposed. Yahoo positions apply at the next eligibility refresh (until then they are ESPN, unverified).

The actuals feed reads ESPN's player list in pages of 700 (up to three pages, best-effort): ESPN ranks players by draft rank, so players with real games but no ranking/projection can sit beyond the first 700. Later pages that fail, return nothing new, or repeat the first page (offset ignored) are skipped without error. The projections feed is still a single page of 700.

## Single refresh control

Every screen (Live draft, Weekly, Trades, Settings) shows one `Refresh data` button (`components/refresh-all-button.tsx`, logic in `hooks/use-refresh-all.ts`). One click runs the existing combined refresh (ESPN projections, Yahoo positions, injuries) and refetches whichever schedule and season-to-date queries the current screen has mounted. Per-source buttons were removed; failures still appear in the existing per-feed messages and never discard saved data. Background refresh (every few minutes while visible) is unchanged. With imported (non-ESPN) stats the button asks for confirmation before replacing them with ESPN projections.

## One-step screenshot import
Pasting (Ctrl/Cmd+V anywhere on Weekly or Trades outside a text field), dropping or choosing a screenshot reads it immediately; there is no separate "Read screenshot" click, so Gemini receives the image at paste time. If the read is clean it is applied at once: every row uniquely matched by exact name and not flagged uncertain, no model warnings, every slot valid, validation passes, and at least `rosterSlots.length` non-IL players. Rows read from explicit IL slots are treated as confirmed IL (a deliberate relaxation of the earlier per-import IL checkbox). The lock/replace confirmation checkbox is gone; the dialog shows "Imported N players" with **Undo import**, which restores the exact pre-import Weekly matchup or trade workspace. Anything not clean (unmatched or uncertain names, warnings, incomplete roster, invalid slots) opens the review list as before, with multi-screenshot merging and the IL checkbox. The only extra control is "Retry reading" after a failed read.
