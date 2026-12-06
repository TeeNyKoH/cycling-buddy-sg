# FlappyGo port spec: Cycling Buddy SG web app to native iOS

Status: draft v1, written 2026-12-06 from the code at commit `7e71352` (cbsg-v57).
Audience: the owner of FlappyGo (the target iOS app).
Rule: every item below is traced to a source file, a data file, the audit, or a cited web page. Anything I could not verify is marked "UNVERIFIED".

## 0. Read first

### 0.1 Licence blocker

`LICENSE` says the source is "source-available" only. It grants no right to copy, modify, merge, publish or reuse the code in another project, commercial or not, without written permission from Lin Jiaen (contact in `LICENSE`). Branding (name, logo, icons, images) is also reserved.

What this means for FlappyGo:
- Get written permission before porting code, or reimplement from the public data and your own design.
- Do not reuse the name, logo, icons or social images.
- The data is separate. NParks and LTA data (Singapore Open Data Licence), NEA feeds (data.gov.sg) and OpenStreetMap derived files (ODbL 1.0, attribution and share-alike) each keep their own terms. See section 9.
- This document describes behaviour so it can be rebuilt. It is not legal advice.

### 0.2 Assumptions

- FlappyGo is a native iOS app (Swift). I have not seen its code. Anything about its structure is an assumption.
- "Minimum 1 to 1 port" means every user-visible behaviour in section 3 exists in FlappyGo, with the same data and the same routing results for the same inputs.
- The audit recommendations (turn-by-turn, Live Activity, lookouts) are additions on top, in sections 5 to 7.
- Legend for the Status column in section 3: **P** port as is. **P+** port and fix a known defect. **N** needs a native replacement. **X** drop, not applicable on iOS.

### 0.3 What I could not verify

- The Swift stack, minimum iOS version and map engine of FlappyGo.
- Whether `MKDirections` can return real cycling routes. Apple docs list a `cycling` constant, but a forum report says a `.cycling` request returned an automobile route on the iOS 26 simulator, with no Apple reply found ([thread](https://developer.apple.com/forums/thread/836096)). Plan on your own router.
- A live Singapore roadworks feed. I could not find a source.
- A Singapore elevation data source. None is in the repo.
- Picture in picture for a map or turn card. I could not find a source.

## 1. Product summary

Cycling Buddy SG is a free offline-first cycling map for Singapore. It shows the 7 Park Connector (PCN) loops, LTA cycling paths, the Rail Corridor, parks and nature reserves, NParks mountain bike trails and LTA bike racks. It plans offline routes that prefer park connectors, adds live NEA rain, UV and PM2.5, records rides to GPX, and has a community feedback page.

Numbers from the code and data metadata:

| Layer | Count and size | Source file |
|---|---|---|
| PCN loops | 7 loops, 334.8 km, 1,177 segments | `data/pcn.lines.geojson`, `pcn.meta.json` |
| Cycling paths (LTA) | 432.9 km, 8,527 segments | `data/cpn.lines.geojson` |
| Rideable gap fill (OSM) | routable paths the LTA layer lacks | `data/rideable.lines.geojson` |
| Rail Corridor | 24.2 km (README), open and closed states | `data/rail.lines.geojson` |
| Parks and reserves | 305 areas, 64.7 km2, 7 reserves | `data/parks.polys.geojson` |
| Bike racks | 396 racks, 19,329 spaces (README) | `data/racks.points.geojson` |
| MTB trails | 16.8 km, 33 features, Chestnut and Ketam | `data/mtb.lines.geojson` |
| Closures | 1 active (Gardens by the Bay, Bay South) | `data/closures.geojson` |
| Crossings | 235 bridges, 56 underpasses | `data/crossings.json` |
| Routing graph | 7.6 MB, contracted OSM | `data/graph.json` |
| Postcodes | packed 7-byte records, 178 KB | `data/postcodes.bin` |
| MRT and LRT | station list | `data/mrt.json` |
| Rain zones | NEA forecast area polygons | `data/wx.zones.geojson` |

## 2. Source layout (for whoever ports it)

| File | Role |
|---|---|
| `app.js` | All UI and state: map layers, popups, legend, location, weather, planner, nav, recording, share |
| `router.js` | A* router, option selection, directions. Also runs in Node. Pure, no DOM |
| `index.html`, `style.css` | Shell, panels, About sheet, theme tokens |
| `feedback.html`, `feedback.js`, `worker/` | Community feedback page and the Cloudflare Worker with D1 |
| `what-we-collect.html` | Privacy page, English and Simplified Chinese, plus the pledge |
| `metrics.js` | Weekly-active counts, event names only |
| `sw.js`, `manifest.webmanifest`, `handoff.js` | PWA offline, install, domain move. Not needed natively |
| `build/` | Scripts that produce `data/` from agency and OSM sources |
| `contracts/v1/` | Route request and result schemas plus fixtures. Use these as your port test oracle |
| `docs/architecture/PLATFORM_EVOLUTION.md` | The author's own plan for a native adapter behind the v1 contracts |

## 3. Feature inventory for the 1 to 1 port

### 3.1 Map and layers

| ID | Feature | Web behaviour (reference) | Status |
|---|---|---|---|
| M1 | Vector basemap, light and dark | OpenFreeMap `positron` and `dark` styles, no API key (`app.js:10-11`). Start centre 103.85, 1.36, zoom 10.4, max zoom 19 | N |
| M2 | Camera rules | Top-down only (max pitch 0), two-finger rotate allowed, compact attribution and metric scale bar bottom left (`app.js:66-75`) | P |
| M3 | Fit to PCN on first load | Fit to PCN bounds with padding top 80, bottom 180, sides 40, unless a locate was tapped first (`app.js:420-427`) | P |
| M4 | Layer stack, bottom to top | Parks fill and outline, LTA cycling path casing and line, rideable casing and line, MTB casing, dashed trail, solid route, Rail Corridor casing, open dashed, closed dotted at 55 percent opacity, PCN casing and line, diversion risk glow, nearest-connector line and point, ride track, planned route casing and line, direction arrows, rain zones (below cycling paths), bike rack symbols, closure marker (`app.js:174-320`) | P |
| M5 | Loop colours | `#FFD23F #F59029 #CF3A22 #F26FC8 #A76BFF #37BA66 #14A6C2`, other `#8894A0` (`app.js:5-6`) | P |
| M6 | Zoom-dependent line widths | PCN 1.4 at z10, 2.6 at z13, 5 at z16. Cycling path 0.8 at z11 to 3.4 at z17. Route 3.5 at z11 to 7.5 at z16 | P |
| M7 | Route line colours by kind | Cycling uses accent, road `#F79009`, foot `#94A3B8` (`app.js:6-8`) | P |
| M8 | Park fill | Reserves 0.20 opacity light, 0.22 dark. Other parks 0.13 and 0.14 (`app.js:189`) | P |
| M9 | Bike rack icons | Sheltered racks solid circle with P, open-air hollow. Shown from z13.5 only, drawn in code (`app.js:344-364`, `:303-309`) | P |
| M10 | Diversion marker and glow | Amber warning triangle always visible. Red 45 percent glow under the affected loop stretch (`app.js:244-258`, `:321-341`) | P |
| M11 | Theme switch | Light or dark, saved, defaults to system. Switching reloads the style and re-adds every layer (`app.js:1067-1080`) | P |
| M12 | Rain zone overlay | Toggle button. Fill opacity storm 0.40, heavy 0.34, rain 0.28, dry 0. Emoji icons at zone centres. Caption "showers to thundery, elsewhere clear" plus "until HH:MM" (`app.js:277-298`, `:860-875`) | P |
| M13 | Attribution | OpenStreetMap contributors, OpenFreeMap, agencies. See section 9 | P |

### 3.2 Tap to identify

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| T1 | Hit priority | While planning with a point missing, a tap sets the point. Otherwise: closure, then rack, then line layers (PCN, rail, MTB, cycling path, rideable), then rain zone if overlay on, then park (`app.js:97-119`) | P |
| T2 | PCN popup | Loop colour swatch, segment name, park name if any | P |
| T3 | Rail popup | Open: "Open, former KTM railway trail". Closed: "Closed for improvement works, reopening 2027" (hard coded, see B9) | P+ |
| T4 | Cycling path popup | "Cycling path" plus area | P |
| T5 | MTB popup | Trail name, NParks designated, park, length, grade text (Blue Square, Black Diamond, Double Black Diamond) or "Grade not published", link to NParks mountain biking page | P |
| T6 | Rack popup | Spaces, sheltered or open-air, tier type (yellow box, n-tier) | P |
| T7 | Park popup | Name, "Nature reserve" or "Park", size in ha or km2 (switch at 100 ha) | P |
| T8 | Closure popup | Title, note, official diversion map link, or source if no link | P |
| T9 | Rain popup | Area, forecast, "until HH:MM" or "next 2h"; dry shows "Clear, good to ride" | P |

### 3.3 Layer legend panel

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| L1 | Per-loop toggle | Seven rows with colour swatch, name, km. Toggle hides that loop and also removes it from nearest-connector search | P |
| L2 | Per-loop frame | Tap name or frame icon to fit that loop, max zoom 15 | P |
| L3 | Extra layer rows | Rail Corridor, Cycling paths, NParks MTB trails (default off, lazy load), Parks and reserves, Bike parking, Diversions. Each has toggle and frame; diversions fly to the marker at zoom 15.2 | P |
| L4 | Collapse | Panel collapses, starts collapsed on screens 560 px wide or less | P |
| L5 | MTB closure link | Row note "Designated, check closures" linking to NParks | P |

### 3.4 Location and nearby

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| G1 | Locate button | High accuracy, 15 s timeout, 2 s max age. Fit with zoom cap 16 and offset so the dot sits about 40 percent from the top. Second tap fully turns location off (`app.js:77-86`, `:1083-1102`) | N |
| G2 | Permission errors | "Location permission denied" or "Couldn't get your location" | N |
| G3 | User arrow | Blue dot with heading arrow, updates coalesced to one write per frame, ignores heading changes under 1 degree | N |
| G4 | Nearest park connector | Point-to-segment distance in a local flat projection over visible loops only. Card shows "N m away" (km from 1000 m) and loop name. Dashed line and dot drawn on the map. Tap flies to zoom 15.5 or current if higher (`app.js:470-503`) | P |
| G5 | Nearest bike rack | Nearest of 396. Card shows only within 2 km: distance, spaces, sheltered or open. Tap flies to zoom 16 (`app.js:505-531`) | P |
| G6 | Dock peek text | Collapsed handle shows rain emoji (if wet), "Nearest connector, N m" or "Locate to find your nearest connector" | P |
| G7 | Leaving location mode | Clears nearest line, both cards and the fix, except while recording | P |

### 3.5 Weather and air

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| W1 | NEA 2-hour forecast | `https://api-open.data.gov.sg/v2/real-time/api/two-hr-forecast`, no key. Cache 10 min, stale after 35 min, "delayed" if NEA's own update is over 2 h old. Last snapshot saved for offline (`app.js:542-583`) | P |
| W2 | Forecast to severity | Regex map: thundery = storm, heavy rain or shower = heavy, rain or shower = rain, fog or mist, haze, windy, partly cloudy, cloudy, night, else clear, each with an emoji (`app.js:545-557`) | P |
| W3 | Which forecast to show | Located: nearest forecast area. Not located: most severe condition covering at least 25 percent of areas, else the most common (`app.js:590-598`) | P |
| W4 | Go label | Storm "Thundery, hold off". Heavy "Heavy rain, take care". Rain "Showers about". Haze "Hazy air". Mist "Misty out". Else "Good to ride" | P |
| W5 | Air temperature | `.../air-temperature`, nearest station to rider, rounded, shown big in the header | P |
| W6 | UV index | `.../uv`, first index value. Bands: 8 and up bad (v.high), 6 high, 3 mod, below 3 low. Overnight null keeps last daytime value, shows "night" | P |
| W7 | PM2.5 | `.../pm25`, `pm25_one_hourly`, nearest region. Over 150 bad (high), over 55 warn (mod), else good | P |
| W8 | Feed stall banner | "Rain forecast delayed, NEA feed not updating", neutral colour. Temperature, UV and PM2.5 stay live | P |
| W9 | Refresh button | Reloads forecast and readings with spin | P |
| W10 | Refresh on foreground | Reload when app returns and data is older than 10 min | N |
| W11 | Offline flag | "offline" appended to the sub line when stale | P |

### 3.6 Route planner

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| R1 | Start and destination fields | Search by park, MRT or LRT station, 6-digit postcode, or tap the map. Start also has a "use current location" button; if no fix yet, it arms and sets the start when the fix lands (`app.js:1609-1620`) | P |
| R2 | Guided order | Unset field glows; destination dims until start set. A map tap only sets a point while one is missing, so a stray tap never wipes a route | P |
| R3 | Draggable pins | Start green `#22B573`, end red. Dragging recomputes if both set. Dropped pins are labelled "Dropped pin" | P |
| R4 | Swap | Swap start and destination, only for a plain two-point trip | P |
| R5 | Multi-stop | Up to 5 stops (`MAX_VIAS`). "Add stop" turns the current destination into stop N and clears the destination. Each stop is searchable, can move up or down, or be removed. Numbered pins. Directions get "Stop N, name" rows | P |
| R6 | Route options | Up to three labelled options, see section 4.4. Recommended card plus a fold-out for the others | P |
| R7 | Option card content | Distance, minutes at 16 km/h, percent on paths, coloured bar (paths, quiet roads and footways, through-roads), "N km on through-roads" or "on quiet roads" | P |
| R8 | Helmet warning | Toast "Heads up: this route uses roads, wear a helmet (required on Singapore roads)" plus a notice banner while the route has any road metres | P |
| R9 | Route weather | Samples the route every 700 m, finds the worst forecast, says "X along your route" if over 60 percent of samples are wet, else "X near AREA, drier elsewhere", or "Clear along your route, good to go". Hidden if forecast is delayed | P |
| R10 | Bridge and underpass markers | See section 3.7 | P |
| R11 | Turn list | Start "Head NE", turns, stops, "Arrive at destination", with icons and distances (`router.js:193-207`). Rule in section 4.6 | P+ |
| R12 | Saved and recent places | Saved up to 12, recent up to 6, stored as references (name, kind, key), never coordinates. Chips show saved first, then recent, up to 6, only while no destination is set. Save from the "more" menu, only for named places | P |
| R13 | Download GPX | Route as a GPX track | P+ |
| R14 | Share route image | 1080 by 1080 card, see 3.9 | P |
| R15 | Clear route | Stops nav, clears points, stops, results, fields | P |
| R16 | Error messages | "No cycling path near there, tap closer to a route" when a point is over 250 m from any node; "No route found between those points" | P |
| R17 | Recompute triggers | Any change to start, destination or stops recomputes in place | P |
| R18 | Planner blocked while recording | "Stop recording first" | P |
| R19 | Route summary in dock peek | "Route, 12.3 km, 78% cycling" | P |

### 3.7 Bridge and underpass markers

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| X1 | Detection | Each structure is a pair of ends from OSM bridge and tunnel ways. A structure counts if either end or the midpoint is within 30 m of the route (`app.js:740-769`) | P |
| X2 | Icon position | At the end the rider reaches first, so it flips with route direction | P |
| X3 | De-duplication | Same kind and name within 120 m along the route collapse to one | P |
| X4 | Labels | "Bridge over NAME", "Canal bridge" or "Underpass" | P |
| X5 | Visibility | Shown at zoom 14.2 and above, or always during GO | P |
| X6 | Approach notice | During GO, once, at 120 m ahead, "Underpass ahead" style toast | P+ |

### 3.8 Live navigation (GO)

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| V1 | GO and End | GO starts guidance, turns on facing-direction follow, folds the planner, shows banner. Button becomes "End ride" (`app.js:1549-1559`) | P+ |
| V2 | Banner | Next turn text and "in N m", or "Continue, N m to go" or "to Stop N" | P+ |
| V3 | Off route | More than 45 m from route for 3 fixes in a row, then reroute through the stops still ahead | P+ |
| V4 | Reroute | Reruns the three-option search from the rider's position, keeps the chosen option key, skips reached stops | P+ |
| V5 | Stop tracking | Stop counts as reached within 35 m, toast "Stop N, name reached, carry on" | P |
| V6 | Arrival | Within 30 m of the end with no stops pending: "You've arrived" | P+ |
| V7 | Riding controls | Compass and Record buttons appear only while riding | P |

### 3.9 Compass and heading follow

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| H1 | Three-stage button | Tap 1: face your heading and zoom to at least 16.4. Tap 2: overview at zoom 14.2 with route arrows. Tap 3: off. If the map is rotated by hand, the first tap straightens it | P |
| H2 | Heading source | Live compass if fresh within 2.5 s, else GPS course when speed is above 0.6 m/s | N |
| H3 | Drift correction | While following and above 2.0 m/s, if compass and GPS course differ by over 35 degrees for 4 s, ease a bias in at 0.15 per fix until within 14 degrees (`app.js:43-48`, `:1164-1179`) | P |
| H4 | Smooth camera | Per-frame easing: bearing 0.16, centre 0.22, zoom 0.16 | N |
| H5 | Manual pan or rotate | Drops out of follow | P+ |
| H6 | Motion permission | iOS asks for motion access; if refused, follows GPS heading with a toast | N |

### 3.10 Ride recording

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| C1 | Start and stop | Dock shows "Recording ride", time, km, average km/h, now km/h. Stop and save (`app.js:910-928`) | P |
| C2 | Distance rule | Add a fix only if the step is over 1.5 m and under 80 m | P+ |
| C3 | Crash safe | Track saved continuously; recovered if under 24 h old, toast "Recovered your ride after a reload" | P |
| C4 | Summary | Distance, time, average speed, "Ride saved". "Ride too short to save" if under 2 points | P |
| C5 | GPX export | `<trk>` with `<trkpt lat lon>` only. No time or elevation | P+ |
| C6 | Share image | Ride card, see 3.11 | P |
| C7 | Free ride without a route | "Record a ride" link on the home dock | P |
| C8 | Update pill hidden while recording | Not needed natively | X |

### 3.11 Sharing

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| S1 | Share image card | 1080 by 1080 PNG, no map tiles: title, subtitle, route shape, start and end dots, big distance, line with time and speed or percent cycling and percent park connector, site name. Uses the system share sheet or saves (`app.js:1707-1753`) | P |
| S2 | App share | Share title, text and link | P |
| S3 | GPX share or save | System share sheet | P |

### 3.12 Home dock and views

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| D1 | Draggable bottom dock | Drag or tap handle to collapse and expand, 40 px threshold, peek line when collapsed | P |
| D2 | Four views | Nearby (weather card, nearest connector, nearest rack, Plan a ride, Record a ride), Recording, Ride summary, Route planner | P |
| D3 | Top bar | Brand, theme, share, install, feedback, about | P |
| D4 | Toasts | Auto-hide after 3.2 s | P |

### 3.13 About, help, install, update

| ID | Feature | Status |
|---|---|---|
| A1 | About sheet: what you can do, map tips, five FAQs, data and map credits, privacy note, links to "What we collect", pledge and Telegram `https://t.me/cyclingbuddysg` | P (rewrite copy for FlappyGo) |
| A2 | Live data counts in About (km, parks, racks, spaces, closure name) filled from the meta files | P |
| A3 | Install to home screen sheet and prompt | X |
| A4 | Update pill and service worker | X (App Store updates) |
| A5 | Domain move handoff, preview channel keys | X |

### 3.14 Community feedback

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| F1 | Three modes | Draw a path (2 or more taps), drop a pin, or just comment. Undo and clear (`feedback.js`) | P |
| F2 | Fields | Note required, 1 to 5 star rating optional, contributor handle optional and remembered | P |
| F3 | Offline queue | Up to 50 items, flushed on reconnect. 429 keeps the rest; 400, 413 and 415 are dropped as invalid | P |
| F4 | Contribution card | 600 by 315 PNG with note and handle, shareable | P |
| F5 | Community feed | Moderation-approved items only, with kind badge, handle, "Nm ago" age, "Helpful" vote once per device. Counts stay owner-only | P |
| F6 | Worker backend | Cloudflare Worker plus D1. CORS allow list, bearer admin key, hashed-IP rate limits, geometry checked to Singapore. Native app calls the same API; the allow list governs browsers only | P |

### 3.15 Privacy and analytics

| ID | Feature | Status |
|---|---|---|
| Y1 | No accounts. Location never leaves the device. Ride and saved places stay local | P |
| Y2 | "What we collect" page, English and Simplified Chinese, with the free-forever pledge (`what-we-collect.html`) | P (rewrite for FlappyGo, App Store privacy labels) |
| Y3 | Event pings: `ride-saved`, `gpx-export`, `route-planned`, `share-image`, `share`, `install`. Weekly-active count by ISO week, no ID (`metrics.js`, `docs/data/METRICS.md`) | Decide. Keep the names and the no-ID rule, or drop |
| Y4 | Clear your data instructions | P |

### 3.16 Accessibility

| ID | Feature | Status |
|---|---|---|
| Z1 | WCAG 2.2 AA target, 24 px minimum targets, focus trap and return in sheets, reduced motion, named controls (`docs/ACCESSIBILITY.md`) | P: VoiceOver labels, Dynamic Type, Reduce Motion, 44 pt targets |
| Z2 | Pin markers and crossing markers carry text labels | P |
| Z3 | Known gap: toast and nav banner not announced | P+ (announce turns via VoiceOver) |

### 3.17 Offline behaviour

| ID | Feature | Web behaviour | Status |
|---|---|---|---|
| O1 | App data offline | Shell, PCN, rail, parks, racks, crossings, closures, rain zones, MRT precached. Cycling paths and rideable files warmed. Graph, MTB and postcodes cached on first use (`sw.js`) | N: bundle all of it in the app |
| O2 | Basemap tiles | Stale-while-revalidate cache, 800 tile cap, only areas already viewed | N: design real offline tiles |
| O3 | Weather and air snapshot | Last values kept and shown flagged "offline" | P |
| O4 | Search indexes | Parks, stations and postcodes resolve with no network | P |

## 4. Routing specification (the part to port exactly)

Source: `router.js`, `build/build_graph.py`. Behaviour must match so the `contracts/v1` fixtures pass.

### 4.1 Graph file

`data/graph.json`: `{ nodes: [[lng,lat],...], edges: [[a, b, cls, pcn, [x,y,x,y,...]], ...] }`.
- Nodes are junctions and endpoints. Degree-2 nodes are contracted.
- `cls` is 0 to 9. `pcn` is 0 or 1.
- The last field holds interior shape points, 5 decimal places, may be empty.
- Every edge is added in both directions (`router.js:55-57`). This is defect R1.

### 4.2 Classes and cost

| cls | OSM highway | Factor | Kind |
|---|---|---|---|
| 0 | cycleway (or `bicycle=designated`) | 0.85 | cycling |
| 1 | path | 0.95 | cycling |
| 2 | footway, pedestrian | 1.90 | foot |
| 3 | living_street | 1.05 | road (quiet) |
| 4 | residential, unclassified, road | 1.20 | road (quiet) |
| 5 | service | 1.35 | road (quiet) |
| 6 | track | 1.45 | cycling |
| 7 | tertiary, tertiary_link | 1.70 | road |
| 8 | secondary, secondary_link | 2.30 | road |
| 9 | primary, primary_link | 3.00 | road |

- Excluded from the graph: motorway, trunk and their links, construction, steps, proposed, razed, corridor, elevator, bridleway, raceway.
- Contracted chains take the worst class on the chain (`build_graph.py`).
- Edge cost = length x class factor x (0.60 if park connector) x `ncm` if not a cycling edge.
- A cycling edge is cls 0, 1, 6 or any `pcn` edge. A foot edge is cls 2. Everything else is a road. Quiet roads are cls 3, 4, 5.

### 4.3 Search

- A* with heap, heuristic = 0.50 x straight-line metres. 0.50 is below the cheapest possible factor (0.85 x 0.60 = 0.51), so it is admissible.
- Endpoints snap to the nearest graph node. Reject if over 250 m (`MAX_SNAP`). The web does a linear scan; use a spatial index natively.
- Start node equals end node returns a zero-length route.
- Multi-stop: route each leg with the same `ncm`, join them, sum metrics, add a waypoint step and a stop record at each join.

### 4.4 Option selection

- Run the whole trip at `ncm` in `[0.4, 0.7, 1, 1.6, 2.6, 4, 7, 12]`.
- Best coverage: highest percent on cycling edges; tie goes to shorter (tolerance 0.0001).
- Fastest: shortest metres.
- Balanced: shortest candidate with at least 70 percent cycling that is not best and not fastest.
- Two options are the same if within 40 m and 2 percentage points.
- Fastest is shown only if it saves more than max(200 m, 8 percent of best) and is not the same as best.
- If no candidate, fall back to a single default trip labelled "Best coverage".
- Reported metrics: metres, cycling, road, foot, quiet road, busy road, park connector metres, percent cycling, `hasCarWay` = any road metres.
- Time estimate in the UI is fixed 16 km/h.

### 4.5 Search indexes

- Parks: polygon centroid as the mean of all ring vertices, named features only.
- Stations: `mrt.json` entries `[name, lng, lat]`; names ending " LRT" are LRT, others MRT.
- Postcodes: `postcodes.bin`, 7 bytes per record. Bytes 0 to 2 code (big endian). Bytes 3 to 4 latitude, bytes 5 to 6 longitude, each 0 to 65535 over lat 1.15 to 1.47 and lng 103.58 to 104.10.
- Name search: case-insensitive substring, 2 characters minimum, first 7 hits. A 6-digit input is a postcode lookup. Unknown postcode says to try a name or tap the map. Postcode coverage is partial (OSM `addr:postcode`).

### 4.6 Turn list rule (web)

At each vertex with a bend of 32 degrees or more and more than 15 m since the last turn: under 45 degrees "Bear", under 120 "Turn", else "Sharp"; icon types slight, normal and sharp, left or right. First step is "Head" plus an 8-point compass word. The live banner uses a different rule (no 15 m minimum). Port one rule and use it for both (finding N4).

## 5. Defects to fix during the port (do not copy)

From the audit. IDs match the audit report.

| ID | Defect | Evidence | Fix in FlappyGo |
|---|---|---|---|
| R1 | Graph ignores one-way, access and `bicycle=no` | `build/build_graph.py:41-50`, `router.js:56-57` | Keep tags, emit directed edges |
| R2 | Closures flagged but the router still uses them | `app.js:244-247` | Penalise or remove closed edges |
| R3 | 7.6 MB JSON parse and 8 full searches block the UI | `app.js:1236`, `router.js:167` | Binary graph, background queue, one profile on reroute, spatial index |
| R4 | Loop with start equal to end returns 0 m | `router.js:82` | Add a loop mode |
| N3 | Nearest segment over the whole route matches the wrong pass on loops and out-and-backs | `app.js:1494-1520` | Forward-only progress index with a window |
| N4 | False "Turn" prompts on curvy connectors | `app.js:1506-1515` | Turns only at junction nodes |
| N5 | Arrival does not end navigation | `app.js:1528` | End nav, show arrival card |
| N6 | Reroute leaves crossing alerts on the old route | `app.js:1534-1545` | Rebuild crossings after reroute |
| N7 | Off-route ignores GPS accuracy | `app.js:1521` | Threshold max(30, 1.5 x accuracy), ignore fixes over 50 m, 15 s cooldown (estimates) |
| N8 | No live remaining distance or ETA | `app.js:1380` | From progress index and rolling speed |
| N10 | One drag permanently drops follow | `app.js:1228` | Re-centre button and timed resume |
| D1 | GPX has no time or elevation | `app.js:929-932` | Store time, accuracy and altitude per fix |
| D2 | 80 m jump filter under-counts after GPS gaps | `app.js:893` | Filter by accuracy and implied speed |
| B1 | Per-frame camera and per-fix storage write drain battery | `app.js:1182-1192`, `:934` | Move on fixes only, batch writes |
| C1 | "Rain radar" wording is wrong, data is a 2-hour area forecast | `manifest.webmanifest:4`, `app.js:1759` | Say "2-hour rain forecast" |
| B9 | "Reopening 2027" and "Bay South" are hard coded | `app.js:127`, `:991` | Read from metadata |
| O1 | FAQ says the graph is cached but it is not precached | `index.html:307`, `sw.js:18-37` | Bundle it |

## 6. Native-only additions (what you asked for)

### 6.1 Turn-by-turn that works on a bike

| ID | Requirement | Notes |
|---|---|---|
| NV1 | Large next-turn card: arrow, distance in big type, street or path name | Names need the graph rebuild (7.1) |
| NV2 | Spoken prompts | Use `AVSpeechSynthesizer`. Prompt at about 150 m and about 30 m (estimates), short "now" at the turn. Mute button |
| NV3 | Haptics | Pulse on turn and off-route. Test on device |
| NV4 | Screen stays on | Idle timer disabled while guiding. Re-apply on foreground (from my knowledge, UNVERIFIED this session) |
| NV5 | State machine | Idle, guiding, off route, rerouting, arrived |
| NV6 | Progress matching | Forward-only, with heading as tie-break |
| NV7 | Off-route and reroute | Per N7. Reroute with the selected profile only |
| NV8 | Remaining stats | Remaining km, ETA, current and average speed |
| NV9 | Re-centre, mute, end | 64 pt targets, dark high-contrast ride theme for glare and gloves |
| NV10 | Crossing and junction cues | "Join park connector", "Cross road", "Leave path", helmet cue at road entry, bridge and underpass ahead |

### 6.2 Surfaces outside the app

- **Live Activity and Dynamic Island** for next turn, distance and ETA. Apple's guidance says a Live Activity runs up to 8 hours, then the system ends it. The Dynamic Island clears at 8 hours and the Lock Screen can show up to 4 hours longer ([forum, Apple DTS](https://developer.apple.com/forums/thread/797676)). Update rate limits: I did not verify them.
- **Picture in picture**: I could not find a source. Treat as unproven.
- **Background location**: use a background location mode with `CLBackgroundActivitySession`. Apple forum reports show background updates stopping or the indicator misbehaving on iOS 17, 26 and 27 beta even with the documented setup ([thread](https://developer.apple.com/forums/thread/776698)). Test a full ride on a real phone.

### 6.3 Lookouts (what to watch for)

| ID | Lookout | Data needed | Status |
|---|---|---|---|
| K1 | Bridges and underpasses ahead | `crossings.json` | Have it |
| K2 | Closures and diversions | `closures.geojson` plus routing penalty | Have it, router must obey |
| K3 | Road entry and helmet cue | graph class on the next edge | Have it |
| K4 | Rain ahead on route | NEA 2-hour forecast sampled ahead of the rider | Logic exists (R9), extend to live |
| K5 | Slope and climbs | Elevation per edge | No source in repo. Needs a DEM. I have not verified a Singapore source |
| K6 | Roadworks | Live feed | I could not find a source. Manual list for now |
| K7 | UV and PM2.5 warnings | NEA feeds | Have it |
| K8 | Surface quality | OSM `surface` tag | Needs graph rebuild |
| K9 | Rest stops, water, toilets, bike shops, repair stations | OSM `amenity` and `shop` tags, built at build time | New, offline |
| K10 | Bicycle parking near destination | Racks layer | Have it. LTA DataMall bicycle parking needs an AccountKey (UNVERIFIED) |

## 7. Planner and companion enhancements (optional, after parity)

Planning: drag the route line to add a waypoint; loops by target distance or time; avoid roads or unlit paths; surface preference; elevation profile; GPX import that rides on the same nav engine; saved routes (not just places); share links that carry waypoints.

Riding: live speed, average and moving time; rain alert when the forecast turns wet ahead; opt-in, time-limited live location share through the Worker; Strava upload needs server-side OAuth token exchange (UNVERIFIED, from memory); timed GPX with elevation; low power mode.

Singapore data: refresh PCN and cycling paths from the dataset IDs in `release/data-sources.json`. I could not find a public open feed for bike-sharing operators.

## 8. Data pipeline work

1. Rebuild `graph` with: `oneway`, `oneway:bicycle`, `access`, `bicycle`, `name`, `surface`. Write directed edges and a name table. Binary format for fast load.
2. Add per-edge elevation and slope (source TBD).
3. Closure handling in the router (penalty or removal inside closure polygons).
4. Metadata-driven copy (closure name, Rail Corridor reopening date).
5. Refresh process: `npm run data:rebuild -- --download --output-dir .artifacts/data-rebuild` writes candidates only and never overwrites `data/` (`docs/data/NETWORK_REPRODUCIBILITY.md`). Keep that review gate.
6. Ship data inside the app, with a schema version, and verify against `release/data-sources.json` hashes.

## 9. Data and attribution you must carry over

| Data | Licence or terms | Attribution text to show |
|---|---|---|
| Park connectors, parks and nature reserves | NParks via data.gov.sg, Singapore Open Data Licence | NParks |
| Cycling paths, bike racks | LTA via data.gov.sg, Singapore Open Data Licence | LTA |
| Weather, UV, PM2.5, air temperature | NEA via data.gov.sg | NEA |
| Routing graph, Rail Corridor, rideable paths, postcodes, crossings, MTB trails | OpenStreetMap, ODbL 1.0, attribution and share-alike | OpenStreetMap contributors |
| Basemap | OpenFreeMap with OSM data (if you keep it) | OpenFreeMap, OpenStreetMap contributors |
| MapLibre | BSD-3-Clause | per licence |

If FlappyGo uses Apple Maps, show Apple's attribution as well. The derived graph stays ODbL even inside an app.

## 10. Architecture suggestion

Matches the author's own plan in `docs/architecture/PLATFORM_EVOLUTION.md`: portable core behind versioned contracts, with platform adapters.

```text
Data + contracts (v1)
        |
Swift core: graph loader, router, options, directions, crossings, nearest, weather parse
        |
iOS adapters: map view, CoreLocation, storage, speech, haptics, Live Activity, share, feedback API
```

- Core is pure Swift with no UI imports. Test it against `contracts/v1/fixtures` and the Node tests in `tests/node` (`multi-stop-router`, `closure-route`, `contract-v1`).
- Map engine decision (open): MapKit draws polylines and tile overlays ([docs](https://developer.apple.com/documentation/mapkit/displaying-overlays-on-a-map.md)). In the SwiftUI `Map`, a forum thread says tile overlays were not covered, so you may need `MKMapView` in UIKit; the thread is undated. Apple's own tiles have no confirmed offline use for third-party apps. MapLibre Native could reuse the OpenFreeMap style and works on all the same layers as the web app (from my knowledge, UNVERIFIED). Decide before building layers.
- Routing runs off the main thread.
- Location data stays on device by default (`contracts/v1/platform-capabilities.json` privacy boundary). Any sync or account is a separate reviewed capability.

## 11. Roadmap (effort figures are estimates)

| Phase | Scope | Effort |
|---|---|---|
| 0 | Licence permission, map engine decision, FlappyGo structure review | 1 to 3 days |
| 1 | Data bundle plus map layers plus tap to identify plus legend (3.1 to 3.3) | 1 to 2 weeks |
| 2 | Location, nearest cards, weather and air (3.4, 3.5) | 1 week |
| 3 | Router port, search indexes, planner, multi-stop, crossings (3.6, 3.7, section 4) | 2 to 3 weeks |
| 4 | Recording, GPX, share images, dock (3.10 to 3.12) | 1 to 2 weeks |
| 5 | Turn-by-turn, voice, haptics, ride theme, defect fixes (3.8, 3.9, section 5, 6.1) | 2 to 3 weeks |
| 6 | Live Activity and background location, real-device ride tests | 1 to 2 weeks |
| 7 | Feedback client, About, privacy pages, accessibility pass (3.13 to 3.16) | 1 to 2 weeks |
| 8 | Graph rebuild (one-way, names, surface), elevation, closure routing | 1 to 3 weeks, source dependent |

Parity (phases 0 to 4 and 7) is the minimum bar. Phases 5, 6 and 8 deliver the reasons to go native.

## 12. Parity acceptance checklist

- Every row in section 3 with status P, P+ or N has a working equivalent.
- Route fixtures in `contracts/v1/fixtures` produce the same result shape.
- For a set of Singapore trips (including park to MRT, postcode to park, a 2-stop trip, a trip over 250 m from any node), the three option labels and percent cycling match the web within the tolerances in 4.4.
- Offline test: airplane mode, cold start, plan a route, view all layers, see last weather snapshot flagged offline.
- Recording survives an app kill and resumes within 24 h.
- Accessibility pass with VoiceOver on each screen.
- Attribution screen lists every item in section 9.

## 13. Open decisions for you

1. Written permission from Lin Jiaen, or a clean-room reimplementation from data.
2. Map engine: Apple MapKit or MapLibre Native.
3. Minimum iOS version (drives Live Activity and location API options).
4. Keep the feedback Worker and community feed, or drop them.
5. Keep analytics event names, or none.
6. Source for elevation and any roadworks list.
7. Bundle all data in the app, or download updates.
