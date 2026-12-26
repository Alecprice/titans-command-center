# Cloudflare deployment status

- Status: **quality gate failed before Cloudflare deploy**
- Source commit: `4cc5a783b8049e2cd1dfbb836697efd829cd2aa2`
- Quality gate: failure
- Cloudflare credentials available: true
- Source still current main: unknown
- Neon warehouse deployment secret required: false (D1 primary)
- YouTube Data API configured: true
- Ticket providers staged in GitHub: SeatGeek=false, Ticketmaster=false, StubHub=false
- Fan Event secrets staged in GitHub: Eventbrite=false, Eventbrite org IDs=false, Skiddle=false
- Fan Event runtime readiness: see the production regression evidence below; direct Worker secrets may be configured even when GitHub staging is false
- Deploy outcome: skipped
- Canonical front door: skipped
- Production regression: skipped
- Fan Events production regression: skipped
- Browser navigation regression: skipped
- Listen Watch browser regression: skipped
- Market Pulse browser regression: skipped
- Ticket Center browser regression: skipped
- Command Intelligence browser regression: skipped
- Player Intelligence / Game Day browser regression: skipped
- Ask Titans browser regression: skipped
- Change Intelligence browser regression: skipped
- Runtime / 365 Mode browser regression: skipped
- Data freshness browser regression: skipped
- Account / Guest browser regression: skipped
- Advanced analytics browser regression: skipped
- Player headshot browser regression: skipped
- Production URL: https://titans.alecjprice.com
- Rollback Worker URL: existing deployment remains unchanged
- Recorded: 2026-12-26T16:59:13Z

## Quality gate failure context

```text

--- tail ---
✔ all configured free ticket providers run in parallel instead of fallback order (1.031137ms)
✔ ticket price groups always progress cheapest to most expensive (0.96485ms)
✔ SeatGeek event summaries normalize and sort by lowest price first (1.268135ms)
✔ ticket purchase URLs fail closed to the official SeatGeek Titans page (0.142079ms)
✔ Ticket Center explains comparison scope instead of inventing individual seat listings (7.588433ms)
✔ Ticket Center is first-class, searchable, PWA packaged, and in responsive production coverage (2.177974ms)
✔ Home has a prominent Ticket Finder entry without changing the five-action mobile dock (0.802201ms)
✔ transaction chronology is newest-first without trusting provider order (1.832826ms)
✔ equal transaction dates keep source order stable (0.192983ms)
✔ latest transaction requires a real date instead of promoting an undated row (0.289185ms)
✔ shared runtime publishes the canonical transaction chronology helpers (0.287443ms)
✔ base Home and Transactions normalize transaction truth through core ownership (0.143622ms)
✔ Transactions enhancement sorts rows before rendering while preserving fail-soft behavior (0.089362ms)
✔ Fantasy latest move uses shared chronology and only dated fallback rows (0.121178ms)
✔ transaction chronology repair adds no provider persistence or lifecycle owner (0.290788ms)
✔ transaction calendar dates preserve the supplied date instead of browser-local rollover (17.71519ms)
✔ transaction feed refresh timestamp is explicitly Nashville time (0.174927ms)
✔ transaction calendar formatter keeps invalid and missing dates safe (0.122941ms)
✔ fan, player, team-room, source-activity and responsive assets are loaded (2.11398ms)
✔ service worker keeps API responses out of cache and versions current shell (0.216388ms)
✔ core router degrades malformed dates and render failures instead of trapping navigation (0.291539ms)
✔ shared feed time helpers never expose NaN labels (0.168618ms)
✔ fan-facing base pages prefer live/backup language over storage implementation jargon (0.233654ms)
✔ roster team-room switcher has plain button semantics, keyboard cycling and safe source links (0.308694ms)
✔ rich player pages use the server player endpoint (0.25869ms)
✔ fan status UI uses reader-friendly coverage language instead of implementation jargon (0.205863ms)
✔ source activity distinguishes checked rows from new rows in fan-readable language (0.203419ms)
✔ production data runtime no longer carries the retired warehouse adapter (0.381881ms)
✔ visual archive uses audited metadata instead of ambiguous legacy aliases (1.093198ms)
✔ responsive layer covers phone, tablet and wide desktop and hides unverified legacy first paint (0.17689ms)
✔ visual source registry includes official, specialist and Wikipedia cross-checks (0.668143ms)
✔ active visual catalog never uses quarantined legacy aliases (0.254725ms)
✔ representative and composite art cannot masquerade as exact official logos (1.136682ms)
✔ 2018 is treated as a uniform and wordmark change, not a new primary logo (0.196149ms)
✔ Tennessee Oilers transition preserves alternate-logo nuance (0.198121ms)
✔ current Shield receives exact current-brand treatment (0.124293ms)
✔ Week 1 opponent intel records a Sep 6 source audit without inventing new football facts (0.826226ms)
✔ Sep 6 audit preserves the qualified kicker and availability truth boundaries (0.301543ms)
✔ Sep 6 audit preserves exact Week 1 game identity and official-source bounds (0.206153ms)
✔ Week 1 opponent intelligence matches the scheduled Jets opener (0.561746ms)
✔ opponent roster spine uses post-cutdown active-roster evidence (0.493546ms)
✔ source truth qualifies stale unofficial depth-chart claims (0.181637ms)
✔ pre-game-week availability cannot masquerade as an injury designation (1.019129ms)
✔ consumer clones cannot mutate the frozen source snapshot (1.178583ms)
✔ external workflow actions are pinned to immutable commit SHAs (2.594267ms)
✔ Node-powered release workflows explicitly use Node 24 without package-manager caching (0.328112ms)
✔ security-sensitive workflows retain least-privilege repository permissions (0.308003ms)
✔ read-only workflow checkouts do not persist repository credentials (0.228446ms)
✔ Cloudflare status writer syncs to current main before committing its generated report (0.200886ms)
✔ cancelled Cloudflare releases never publish generated deployment status (0.851072ms)
✔ critical workflow dependencies stay on the reviewed pinned releases (0.494508ms)
ℹ tests 1935
ℹ suites 0
ℹ pass 1934
ℹ fail 1
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 7901.667156

✖ failing tests:

test at tests/player-headshots.test.mjs:9:1
✖ nflreadpy headshot manifest has useful current Titans coverage (7.721449ms)
  AssertionError [ERR_ASSERTION]: The expression evaluated to a falsy value:
  
    assert.ok(names.has('amanihooker'))
  
      at TestContext.<anonymous> (file:///home/runner/work/titans-command-center/titans-command-center/tests/player-headshots.test.mjs:30:10)
      at Test.runInAsyncScope (node:internal/test_runner/test:882:14)
      at Test.run (node:internal/test_runner/test:1432:25)
      at Test.start (node:internal/test_runner/test:1292:17)
      at startSubtestAfterBootstrap (node:internal/test_runner/harness:358:17) {
    generatedMessage: true,
    code: 'ERR_ASSERTION',
    actual: false,
    expected: true,
    operator: '==',
    diff: 'simple'
  }
```

Generated automatically by `.github/workflows/cloudflare-deploy.yml`.
