# Cloudflare deployment status

- Status: **quality gate failed before Cloudflare deploy**
- Source commit: `a304090de8360d58f017c4bca03ff15a439d2087`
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
- Recorded: 2026-12-25T17:57:01Z

## Quality gate failure context

```text

--- tail ---
✔ all configured free ticket providers run in parallel instead of fallback order (0.451333ms)
✔ ticket price groups always progress cheapest to most expensive (1.27101ms)
✔ SeatGeek event summaries normalize and sort by lowest price first (4.7822ms)
✔ ticket purchase URLs fail closed to the official SeatGeek Titans page (0.197167ms)
✔ Ticket Center explains comparison scope instead of inventing individual seat listings (4.116984ms)
✔ Ticket Center is first-class, searchable, PWA packaged, and in responsive production coverage (1.57267ms)
✔ Home has a prominent Ticket Finder entry without changing the five-action mobile dock (0.662562ms)
✔ transaction chronology is newest-first without trusting provider order (1.332956ms)
✔ equal transaction dates keep source order stable (0.256209ms)
✔ latest transaction requires a real date instead of promoting an undated row (0.190957ms)
✔ shared runtime publishes the canonical transaction chronology helpers (0.245132ms)
✔ base Home and Transactions normalize transaction truth through core ownership (0.222848ms)
✔ Transactions enhancement sorts rows before rendering while preserving fail-soft behavior (0.167581ms)
✔ Fantasy latest move uses shared chronology and only dated fallback rows (0.133478ms)
✔ transaction chronology repair adds no provider persistence or lifecycle owner (0.345729ms)
✔ transaction calendar dates preserve the supplied date instead of browser-local rollover (14.328964ms)
✔ transaction feed refresh timestamp is explicitly Nashville time (0.17942ms)
✔ transaction calendar formatter keeps invalid and missing dates safe (0.093035ms)
✔ fan, player, team-room, source-activity and responsive assets are loaded (2.153295ms)
✔ service worker keeps API responses out of cache and versions current shell (0.219001ms)
✔ core router degrades malformed dates and render failures instead of trapping navigation (0.25644ms)
✔ shared feed time helpers never expose NaN labels (0.148031ms)
✔ fan-facing base pages prefer live/backup language over storage implementation jargon (0.170296ms)
✔ roster team-room switcher has plain button semantics, keyboard cycling and safe source links (0.271643ms)
✔ rich player pages use the server player endpoint (0.216047ms)
✔ fan status UI uses reader-friendly coverage language instead of implementation jargon (0.150004ms)
✔ source activity distinguishes checked rows from new rows in fan-readable language (0.144495ms)
✔ production data runtime no longer carries the retired warehouse adapter (0.30184ms)
✔ visual archive uses audited metadata instead of ambiguous legacy aliases (0.991124ms)
✔ responsive layer covers phone, tablet and wide desktop and hides unverified legacy first paint (0.204068ms)
✔ visual source registry includes official, specialist and Wikipedia cross-checks (0.496364ms)
✔ active visual catalog never uses quarantined legacy aliases (0.22429ms)
✔ representative and composite art cannot masquerade as exact official logos (1.260173ms)
✔ 2018 is treated as a uniform and wordmark change, not a new primary logo (0.132035ms)
✔ Tennessee Oilers transition preserves alternate-logo nuance (0.163524ms)
✔ current Shield receives exact current-brand treatment (0.081126ms)
✔ Week 1 opponent intel records a Sep 6 source audit without inventing new football facts (0.5909ms)
✔ Sep 6 audit preserves the qualified kicker and availability truth boundaries (0.226683ms)
✔ Sep 6 audit preserves exact Week 1 game identity and official-source bounds (0.167021ms)
✔ Week 1 opponent intelligence matches the scheduled Jets opener (0.476021ms)
✔ opponent roster spine uses post-cutdown active-roster evidence (0.46218ms)
✔ source truth qualifies stale unofficial depth-chart claims (0.199962ms)
✔ pre-game-week availability cannot masquerade as an injury designation (0.864827ms)
✔ consumer clones cannot mutate the frozen source snapshot (0.457433ms)
✔ external workflow actions are pinned to immutable commit SHAs (2.682389ms)
✔ Node-powered release workflows explicitly use Node 24 without package-manager caching (0.328582ms)
✔ security-sensitive workflows retain least-privilege repository permissions (0.385661ms)
✔ read-only workflow checkouts do not persist repository credentials (0.237611ms)
✔ Cloudflare status writer syncs to current main before committing its generated report (0.175193ms)
✔ cancelled Cloudflare releases never publish generated deployment status (1.263118ms)
✔ critical workflow dependencies stay on the reviewed pinned releases (0.613155ms)
ℹ tests 1935
ℹ suites 0
ℹ pass 1934
ℹ fail 1
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 6753.349836

✖ failing tests:

test at tests/player-headshots.test.mjs:9:1
✖ nflreadpy headshot manifest has useful current Titans coverage (17.385585ms)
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
