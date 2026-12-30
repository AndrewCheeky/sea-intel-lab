# Sea Intel Lab – handover

The full picture of the lab (the marlin "strike grid" live map), for anyone picking up development. Keep this file
current: when a change alters how something works, update the matching section in the same pull request.

Last full review: 27 December 2026 (state of `main` after change #56). Protected areas added 30 December 2026.

---

## 1. What it is

A live fishing map for Jamaican waters, for the owner's own boat and crews he invites:

- shaded ~0.6 NM squares showing where conditions look best for marlin and other pelagics today (a **relative**
  ranking of conditions, not a probability or a fish forecast, and not for navigation);
- the boat's position from the phone's GPS, a "Today's plan" card and a best-times strip;
- strike, catch and release logging and birds/bait/weed sightings from the boat, shared or kept private by boat code;
- a **track record** that checks each logged strike against the grid published *before* it, to see whether the map
  actually works.

It is deliberately **separate from the Sea Intelligence site** (repo `jamaica-marine-currents`), which it reads from
but never changes. It covers **Jamaican waters only**, not the wider Caribbean.

| | |
|---|---|
| Public address | https://labs.andrewcheeky.com (GitHub Pages custom domain, set in the repo's Pages settings) |
| Repo | `AndrewCheeky/sea-intel-lab` (public) |
| Search engines | kept out on purpose: `<meta name="robots" content="noindex">` in `web/index.html` (#56) |
| Owner's standing goals | data fresh by about **3 AM**, when fishermen decide whether and where to go out |

---

## 2. Repo layout

| Path | What it does |
|---|---|
| `scripts/build_grid.py` | The whole data build: reads the inputs, scores every square, writes all the JSON/KML/GPX files into `site/`, updates the track record. ~900 lines; sections are marked `# ----------------`. |
| `scripts/smoke_test.py` | Opens the built site in a headless phone-sized Chromium (Playwright) with a seeded boat code and logs; the build fails if the page has errors or the key pieces don't work. |
| `web/index.html`, `web/app.js`, `web/app.css` | The live map (Leaflet 1.9.4, no framework). `app.js` is one IIFE; sections are commented. |
| `web/sky.js` | Sun and moon times and feeding periods, worked out on the phone. |
| `web/sw.js` | Service worker: keeps the page and the latest data usable offshore with no signal. |
| `web/manifest.webmanifest` | Installable app (Add to Home Screen). |
| `apps-script/StrikeLog.gs` | **Copy** of the logging code that runs in the **marine** Apps Script project (see §6). Editing it here changes nothing until it's pasted into that project and redeployed. |
| `data/releases.json` | Seed/legacy release logs read by the build (live logs come from the Apps Script). |
| `data/extra-banks.json` | Banks the lab adds itself (the Sea Intelligence list can't be changed from here). Joined to the main list in the build; skipped if the main list gets the same key or name. |
| `data/protected.geojson`, `tools/make_protected.py` | Marine protected areas shaded on the map. Edit the points in the script, run it (it prints each area's size against the official one), and commit both. Never edit the geojson by hand. |
| `data/coast.geojson`, `tools/make_coast.py` | Coastline for the land mask and map. |
| `.github/workflows/build.yml` | Build, smoke test, save the track-record snapshot, publish to Pages. |

Branches: `main` (code) and **`history`** (orphan branch written by the build: one grid snapshot per build in
`grids/`, plus cached depth data in `depth/`). Never delete `history`: the track record depends on it.

---

## 3. How a build runs and gets published

**Trigger:** started by the **marine Apps Script refresh chain** (`RefreshChain.gs` / `GitHubKickoff.gs` in the
marine project) after the Sea Intelligence maps update, through `workflow_dispatch`. GitHub's own cron timer is
**off** because it ran hours late (#48). Any push to `main` also rebuilds.

**Steps** (`.github/workflows/build.yml`):

1. Python 3.12 + numpy, scipy, pillow, matplotlib.
2. Restore the depth cache (Actions cache, then the `history` branch's `depth/` folder).
3. Check out the `history` branch into `history/` (for the track record).
4. `python scripts/build_grid.py` → writes `site/`.
5. Copy `web/*` into `site/` and add Leaflet from npm.
6. **Smoke test** (`scripts/smoke_test.py site`). A failing smoke test stops the publish.
7. Save `site/snapshot.json` to `history/grids/<UTC timestamp>.json` and refresh the depth cache; push `history`.
8. Upload and publish to GitHub Pages: wait 60 s first, retry the publish once after another 60 s (#55; GitHub
   sometimes reports "Found 0 artifacts" when publishing too soon).

**Secrets and variables used** (values live only in GitHub settings, never in the code):

| Name | Kind | Purpose |
|---|---|---|
| `STRIKELOG_URL` | secret | The marine Apps Script web-app address the build reads logs from |
| `STRIKELOG_KEY` | secret | Read key; must equal `STRIKELOG_READ_KEY` in the marine project's Script Properties |
| `SOURCE_SITE` | variable (optional) | Sea Intelligence site to read; default `https://andrewcheeky.github.io/jamaica-marine-currents/` |

---

## 4. Inputs (what the score is built from)

| Input | Source | Notes |
|---|---|---|
| Banks | `banks.json` from the Sea Intelligence site, plus the lab's own in `data/extra-banks.json` | Squares more than 35 NM from every bank aren't scored (`BANK_REACH_NM`). |
| Chlorophyll front and zooplankton | `chlorophyll-latest.png` (traced: white = front, pink = zooplankton) + `chlorophyll.json` | Image extent fixed by the source site's `composite.py`: −79.5…−74.5 E, 16…20 N. |
| Convergence lines, temperature breaks | `ocean-features.geojson` from the Sea Intelligence site | |
| Sea temperature and anomaly | Open-Meteo marine API | Also used for the comfortable range check. The free limit is 600 points a minute, so requests are paced (`SST_CHUNK`, `SST_PAUSE_S`), a refusal waits 65 s, and each point's last good reading (`cache/sst-last.json`, kept in `history/depth`) stands in for up to 36 h. |
| Depth / drop-off | ETOPO 1 arc-minute via NOAA ERDDAP (fetched in 1° bands from two mirrors, cached in `history/depth`) | Fallbacks: Natural Earth 200 m / 1000 m lines, then a hand-drawn south-coast drop-off line (`DROP_FALLBACK`). |
| Weed (floating algae) | NOAA AOML ERDDAP (AFAI index) | Shown as dots; also feeds confidence. |
| Wind, sea, current at banks and top spots | Open-Meteo forecast and marine APIs | `conditions.json`. |
| Logged strikes, releases, sightings | Marine Apps Script (sheet "Strike grid logs") via `STRIKELOG_URL` + key | Privacy rules in §6. |
| Coast | Natural Earth 10 m land (cached) | Land mask: no score on land or within 0.5 NM of it. |

**Banks added by the lab (27 Dec 2026):** more water southeast of Morant Cays is scored from this date, so the track
record's ocean share (the baseline) shifts here.
- Albatross Bank, 17°40'N 75°42'W: US Sailing Directions (Pub. 147).
- Salmon Bank, 17°15'N 75°24'W: shallowest point of the rise in the ETOPO depth data (about 32 m), 2.2 NM from an
  approximate mark the owner was given (17°13.0'N 75°25.0'W). Not yet checked by sounder; correct it when it is.
- Negril (18°18'N 78°22'W) and Ocho Rios (18°25'N 77°07'W): reference pins, like the Mobay and Falmouth ones, so
  "North & west" could be split into Ocho Rios, Montego Bay and Negril. More water off Negril is scored from this date.
- Pedro Bank is **information only** (`"info": true`; owner's decision, sports fishers don't fish it). Three pins cover
  its edge: Pedro Cays (17°03'N 77°46'W), southwest edge (16°53'N 78°30'W) and west end (17°20'N 79°00'W); the last two
  were picked from the depth data. Water nearest an info pin is shaded and has its own view, but is left out of top
  spots, Today's plan, "Best nearby", the KML and the track record, and doesn't affect how other areas are ranked.
- Not added, no confirmed position: 8-Mile Bank ("13 mi. west of Morant Cays") and Decca Ridge.

**Protected areas (checked 30 Dec 2026).** Legal information for guidance only; the page tells people to check with the NFA or NEPA.

- *Fish sanctuaries* (Special Fishery Conservation Areas, no fishing except under licence and the Minister's directions). The 2026
  Overarching Policy for Jamaica's Protected Areas System (Appendix V) lists 20.
  - Nine drawn from the points in the 2012 Regulations (https://faolex.fao.org/docs/pdf/jam167437.pdf), shore side from the government's 2011
    parish map: South West Cay, Bluefields Bay, Discovery Bay, Galleon (St Elizabeth), Montego Bay Point, Oracabessa Bay, Orange Bay,
    Sandals Boscobel, Sandals Whitehouse. Sizes match the official ones within 10%, except South West Cay (14% smaller than the official figure).
  - Sandals Whitehouse: the printed law puts points C and D at 19°N 78°W (open sea). Corrected to 18° and 77°, which fits the size.
  - Galleon Harbour, Salt Harbour, Three Bays: government map layer "Sanctuaries_in_PBPA", which agrees with the 2012 points.
  - Bogue Islands Lagoon: the law gives words only; NEPA's outline is used and is about half the official size, so the popup says to treat the
    whole lagoon as closed.
  - Edges not found, so shown as a "?" pin and never outlined: East Portland, White River, Lucea Harbour, Grange Pen, Port Morant (Bowden).
    Pins are approximate. Boscobel East and West (2016) are only mentioned in the Boscobel note. The NFA should have the gazetted points for all of these.
- *Marine parks* (NEPA's map layer "Jamaica_Protected_Areas", checked against the park orders): Montego Bay (1992), Negril (1998), Ocho Rios (1999,
  out to the 1,000 m line). The 1992 Marine Parks Regulations, reg. 8, ban fishing in a marine park without the park manager's written permission.
  Ocho Rios was declared as a protected area rather than a marine park, so whether that rule applies there isn't settled: the page says to check with NEPA.
- *Other protected areas*, no overall fishing ban found: Pedro Cays (2023), Portland Bight (1999), Palisadoes and Port Royal (1998). Black River (2021) is
  nearly all land and swamp, so it isn't drawn. Nothing was found for Morant Cays.
- NEPA's outlines are simplified slightly to keep the file small; sizes stay within 0.5%. NEPA asks that its shapes not be distorted, so don't redraw them.
- Effect on the build: fish sanctuaries are left out of numbered spots, area ratings and "Best nearby" (no shaded squares fell inside one when this was
  added). Marine parks are **not** left out; the plan, spots and squares carry a warning instead. Scores, weights and thresholds are unchanged.

---

## 5. The score

Grid: area −79.5…−74.5 E, 16…20 N, cell 0.01° (~0.6 NM). Regions: South coast, Morant Cays (with Albatross Bank), Salmon Bank (its own area: a special run for the sport fishers), Portland, Ocho Rios, Montego Bay (with Falmouth), Negril. A square belongs to its nearest bank's region (`bank_region`). Each area's rating is the class of its best square (`areas` in `meta.json`); top spots need a score of 0.5, so an area can have a rating but no numbered spot.

Each signal becomes 0–1 by distance (Gaussian falloff, widths in `SIGMA_NM`), then a weighted blend
(`WEIGHTS`, renormalised over whichever signals are available that day):

| Signal | Weight |
|---|---|
| Drop-off (steep slope between 40 m and 2,200 m) | 0.27 |
| Chlorophyll front (colour change) | 0.27 |
| Recent releases/strikes nearby | 0.18 |
| Zooplankton | 0.12 |
| Temperature break | 0.12 |
| Convergence | 0.04 |

Then: **+0.12** for fresh shared sightings (birds, bait, busting fish, weedline, debris; half-life 6 h, only 18 h
back), **+0.06** where a temperature break lines up with the drop-off or front, **+0.04** on the cooler side of a
break, and **×0.7** where the sea is outside 23–30.5 °C.

Shading classes (same thresholds everywhere, including the track record): **Highest ≥ 0.90, High ≥ 0.77,
Good ≥ 0.62, Medium ≥ 0.47, Low ≥ 0.32**; below that, not shaded. The public page shows classes, not numbers (#27),
and public files don't describe how the score is made (#13).

**Comparison versions** kept only for the track record (not shown on the map):
- `no_temp`: the same score without sea temperature (#15);
- `drop_boost`: the daily signals decide and the drop-off only boosts them by up to 30% (`DROP_BOOST`) (#49).

- `trial`: zooplankton reaches 8 NM at half weight, temperature counts once, and the picture is averaged with the last
  build of each of the two days before (`TRIAL_ZOO`, `trial_day` in the snapshots). Move it to the main score only if the
  track record shows it does better.

**Day rating:** `strength` (the best 1% of fishing squares before scaling) is saved in every snapshot. After 14 days the
plan shows Strong / Average / Weak against the last 60 days (`day_rating`).

**Privacy:** the "boats reported fish" note and the per-area track record use shared logs only, because a small area
would give a private spot away.

**Track record** (`track_record()`): every non-sighting log is scored against the latest snapshot built **before**
it (within 36 h), never a later one. Reports strikes in High+ and Good+, quiet spots below Good, the share of ocean
in each class (the baseline to beat), results by region, and the two comparisons. Private logs count in the totals
but are never listed.

---

## 6. Logging, boat codes and sharing (marine Apps Script)

The logging back end is `StrikeLog.gs`, running inside the **marine** Apps Script project (the one behind
marine.islandsoutside.com), moved there from Wx-Exercise5day (#19). The app sends to `LOG_URL` in `web/app.js`
(the marine web-app `/exec` address).

- **Routes:** `action=strikelog` (add a log; `del=1` delete; `op=share | create | team | boattype | captain`) and
  `action=strikelogs` (the build's read, needs `STRIKELOG_READ_KEY`). Wired into the marine `Code.gs` `doGet` with
  `if (mw8Action === 'strikelog' || mw8Action === 'strikelogs') return strikeLogRoute_(e);`
- **Sheet:** "Strike grid logs" (created automatically), plus a **Boats** tab:
  Boat | Code | Sharing | Changed | Created by | Captain code | Boat type.
- **Boat codes:** captains create their own in the app (More → Boat code → Create); boat names must be unique.
  Logging needs a boat code (#40) and a live GPS fix (#47). Each boat also has a **captain code**, shown once,
  needed to change sharing, boat type, or delete crew logs (#44).
- **Boat type:** private / sports charter / commercial (as the NFA licences them), set by the captain (#50).
- **Sharing levels:** `research` (default: nobody else sees; used privately to improve the map) · `crew` (the boat's
  crew sees exact spots) · `bank` (**Tournament Mode**: others see species, boat and nearest bank only) · `all`
  (exact spot public).
- **Species list:** Blue marlin, White marlin, Sailfish, Wahoo, Dolphin (mahi), Tuna, No strikes here, Other, and six
  sightings (Birds working, Bait surface, Bait sounder, Fish busting, Weedline, Debris/log). Strike / Landed /
  Released boxes and optional approximate weight (lb) (#52).
- **Limits:** 300 logs a day, 30 new boats a day, positions inside 15.5–20.5 N, −80…−73.5 E.
- Log notes stay private; the public page shows species, count and position only (#7).
- **After editing `StrikeLog.gs`:** paste it into the marine project, then Deploy → Manage deployments → edit →
  New version → Deploy. Helper functions: `makeStrikeLogReadKey()`, `fillCaptainCodes()`, `testStrikeLog()`.

---

## 7. The live map (web app)

- **Views:** South, Morant, Salmon Bank, Portland, Ocho Rios, Montego Bay, Negril, Pedro (information only), All (`VIEWS` in `app.js`); Morant Cays and Portland are separate (#31).
- **Map layers:** plain dark coast by default; detailed map = Esri World Street Map (no key) with OpenStreetMap
  fallback (#46); depth contours on/off (#11); protected areas on/off, on by default (`zones` in `app.js`; own map pane, taps pass through to the squares); bank pins and weed dots on their own tappable layer (#28).
- **Header:** "sea data current" (coloured, up to 2 days old) or "awaiting fresh sea data" (#32).
- **Best times strip:** island-wide timetable of major/minor feeding periods, dawn/dusk, tide and current turns;
  shows what's on and what's next, marks those at dawn/dusk, the rest behind "+N more" (#22–#26). Sun and moon are computed on the
  phone (`sky.js`); tides and current turns come from `times.json`.
- **Today's plan card:** best spot, best time, sea conditions and the confidence badge in one card (#27, #29).
- **Bottom bar:** My boat · Follow · Strike · Birds/bait · More. More: track record, boat code, sharing, share my
  logs as text (KML/GPX downloads removed, #30).
- **Phone storage keys** (`localStorage`, prefix `sil.`): arrows, boat, btype, caps, code, contours, deletes, dev,
  hidden, logs, share, team, tiles, view, weed, zones. Logs queue on the phone and send when there's signal.
- **Offline:** `sw.js` caches the shell and the data files. **When changing `app.js` or `app.css`, bump the
  `?v=` numbers in `index.html` and `sw.js` and the `CACHE` name (`sil-vNN`)**, or phones keep the old version.
  The page shows "New version ready · tap to refresh" when a new one is installed (#27).

---

- **Plan times:** only feeding periods within fishing hours (5:30 AM to 6 PM) are offered. All times are Jamaica time,
  whatever the phone is set to. The track record tallies strikes inside feeding periods against chance (`feeding_test`).
- **Sea notes on the plan:** Rough = seas 2 m, wind 20 kn or gusts 28 kn at any time in that fishing day; Choppy = 1.5 m
  or 16 kn. These are the lab's own limits, not official warnings.
- **Picture Poor** takes the area's rating on the plan down one step. The shading isn't changed.
- **Clear-sky check:** an empty satellite image means it hasn't arrived, so the day before is used.

---

## 8. Making a change safely (the routine used so far)

1. Branch from `main`; small, focused changes, plain-language commit and PR titles (they are the change log).
2. For page changes, bump the cache/version numbers (§7). For score changes, keep the class thresholds unless the
   track record is updated to match.
3. Run the build locally if possible (`python scripts/build_grid.py` then copy `web/*` into `site/`); otherwise rely
   on the workflow.
4. Open a PR, squash-merge, and **watch the Actions run**: the smoke test must pass and the publish must succeed.
5. If a change needs the Apps Script, say so clearly and give the owner the updated `StrikeLog.gs` plus the redeploy
   steps; it doesn't update itself.

**Rules that stay fixed:** keys and tokens only in Script Properties or GitHub secrets, never in code or chat; logs
private by default; plain language on the page; the lab never writes to the Sea Intelligence site; Jamaica only.

---

## 9. Open ideas and threads (as of 27 Dec 2026)

- **Fishing Logs merge:** the owner's separate site fishing-logs.andrewcheeky.com (anonymous trip reports, Cloudflare
  Worker + database, repo `jamaica-fishing-logs`, deploys from GitHub via Cloudflare's Git connection) may move into
  the lab's log system to drop the Cloudflare database.
- **Report for the fisheries agency:** a combined report from Fishing Logs and the lab's strike logs for Jamaica's
  National Fisheries Authority; the boat type field was added with that in mind.
- **Circle hook training:** an illustrated 72-second bait-and-switch training video (raise → switch → free spool and
  short drop-back → ease to strike, no hook set → back down → fight → release) was made for the lab's app; not yet
  added to the site. A "Training" item in the More menu is the likely home.
- **3 AM freshness:** the marine refresh chain should finish (and start this build) early enough for the data to be
  current by about 3 AM.
- **Validating the score:** keep collecting strikes and "No strikes here" logs; compare the main score with the
  `no_temp` and `drop_boost` versions in the track record before changing the weights.

---

## 10. Related systems

| System | Relation |
|---|---|
| Sea Intelligence site (`jamaica-marine-currents`) | Source of banks, chlorophyll map, ocean features. Read-only from here. |
| Marine Apps Script (behind marine.islandsoutside.com) | Runs `StrikeLog.gs` and the refresh chain that starts this build. |
| Marine Weather Jamaica (`marine-weather`, marine.islandsoutside.com) | Sister site for bank forecasts; same Apps Script project. |
| One Caribbean We Outside (islandsoutside.com, active.islandsoutside.com) | The owner's public weather sites; separate from the lab. |
