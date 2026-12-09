# Changelog

## 0.24.0 — 2026-12-09

- HowTall? web: a third tab, **Transect**. Click the map where it starts, then along it (each click bends it), and double-click or Finish to end it, up to 1 km; the line button on the map draws one too, and only shows on this tab (the area, rectangle and circle buttons only on the others). A and B mark its ends on the map.
- The points in a strip along the line (Strip width 2, 5 or 10 m, 5 m to start) are read like the Point cloud tab's, and open in a window side on, A to B: distance across, height above sea level up, the ground as a dark line (interpolated between the 1 m ground cells, so it runs smooth). Colour by Height, True colour, Class or Elevation; heights scaled to fit the window or set with Height ×; scroll or pinch to zoom along it, drag to move, double-click for all of it; click a point for its height and distance from A. Save image (PNG with a title and the credit) and Profile (CSV: a row a metre with the ground and the highest return). View in 3D opens the strip in the 3D view.
- Point cloud and Transect each keep their own shape and points; switching tabs stops a load still going on the one left.
- A spinning circle on the map, with what it's doing, whenever HowTall? is getting data (heights or points).

## 0.23.0 — 2026-12-09

- HowTall? web: the Click radius slider and the hint text under it are gone from the panel. A click on the map reads a 100 m circle on Heights and a 30 m circle on Point cloud; the circle button on the map draws any other size.
- Heights and Point cloud stack one above the other, and the panel is a box that grows with what's in it, not a full-height column. A long result still scrolls inside it.
- The About text says the click circle's size instead of pointing to the slider.

## 0.22.0 — 2026-12-09

- HowTall? web: the Circle | Draw an area switch is gone. A click on the map reads a circle at the Click radius, as before, and the drawing tools on the map (area, rectangle and now a circle) draw a shape on either tab, with no switch first.
- The new circle button: click the middle and drag out the radius (shown as you drag). It stays editable like the other shapes (drag the edge or the middle), then Read heights or Use this area. Up to 500 m radius on Heights, 150 m on Point cloud. Edit shape (was Edit area) reopens a drawn circle too.
- The 3D point cloud view carries the Rutherford Ecology brand top left, as the map does (HowTall? web, by Rutherford ecology); clicking it opens the Rutherford Ecology menu (website and other apps).
- The Finish, Undo and Cancel row shows only while a shape is being drawn, waiting or read; a circle drawn this way isn't re-read when the Click radius changes. A shared circle link keeps its own radius instead of moving the Click radius slider.

## 0.21.0 — 2026-12-09

- HowTall? web: a Point cloud tab, beside Heights. Click the map for a circle (10–150 m radius, 30 m to start) or draw an area up to 10 ha, and it shows every LiDAR return over it in 3D: ground, understorey and canopy. Copied from inferrd.'s Point cloud tab (reading the LAZ files in parts, the ground, the trees found from the points) and Louped's point cloud viewer, with Louped's options: colour by Height, True colour, Class, Elevation or Trees (each tree its own colour), Height ×, point size and Dark. Click a point for its height above the ground, and the tree's height and crown. No website export.
- Lists the surveys with points over the shape, newest first, and sizes up the download before reading: a big one (over 100 MB) is warned about, one over 1.5 GB isn't loaded. Over 8 million points, an even share is kept so the 3D view keeps up.
- Trees found in the points download as CSV or KML (height from the highest return, crown area, NZTM2000 and latitude/longitude).
- Points come from OpenTopography's public copy of LINZ's surveys (CC BY 4.0), straight to the browser; three.js and laz-perf load only when the tab is first used. The Heights tab, its share links and its marks are unchanged; a shared link opens on Heights.

## 0.20.0 — 2026-12-04

- HowTall? web: share an area. Once an area or circle is read, the page's address is a link to it, and Share this area (or Share this circle) copies it. Opening the link draws the same shape and reads it, with the same size checks as one drawn by hand.
- A drawn area goes in the link as its corners in Google's encoded polyline format (to about 1 m), percent-encoded so it survives email and chat; a circle as its centre and radius. It sits after the #, so it's never sent to a server. Marks and colour settings aren't in the link.
- A link that doesn't hold a readable shape says so.

## 0.19.0 — 2026-12-04

- HowTall? web: a Heights opacity slider top right, under Aerial, Ground and Topo (10–100%, 85% to start, kept for next time). It replaces the fixed opacity for each map.
- occurd.'s drawing tools: area and rectangle buttons on the map (Leaflet.draw, as occurd.), with the length of each side shown as it's drawn, and Finish, Undo corner and Cancel in the panel. A finished shape stays editable (dashed, with corners to drag and middle handles to add corners) until Read heights; it then reads, as before, up to 100 ha. Edit area reopens a shape already read for changing and reading again. A shape over 100 ha is kept for pulling in, not thrown away.
- occurd.'s measure tools: distance and area, loaded from occurd.'s own measure.js (as inferrd. does). Measurements stay until clicked and don't start a reading.

## 0.18.0 — 2026-11-16

- HowTall? web: downloads as KML as well as CSV, picked with a CSV | KML switch by the download buttons (kept for next time). It applies to All trees, Tall trees only and Marked trees.
- In the KML each tree is a point with every CSV column kept as its data. Marked trees are pink rings labelled with their name; trees at or over the pink height are pink; the rest are dark green and unlabelled, so a big area isn't buried in labels. The area read (circle or drawn) comes as an outline. Opens in Google Earth, QGIS, ArcGIS and GPS apps.
- The download buttons drop "(CSV)" from their names.

## 0.17.1 — 2026-11-16

- HowTall? web: the Pink from slider had its pink on the wrong side (below the handle). Its track is now muted green below the handle and pink above it, as the map colours trees.

## 0.17.0 — 2026-11-16

- HowTall? web: mark and name trees. Click a tree's dot, or right-click any tree in the area read, for a popup with its height, rise above the canopy, ground and NZTM2000 position, and a name box. Marked trees show on the map with their names wherever you look, and are listed in the panel under Marked trees: click one to go to it and rename or unmark it.
- Names go into the tree CSVs (a new name column), and Marked trees (CSV) downloads just the marked ones: name, height, rise, ground, NZTM2000 easting and northing, latitude and longitude, survey and date marked.
- Marks are kept in this browser (not sent anywhere); the panel says so.

## 0.16.0 — 2026-11-16

- HowTall? web: Tall trees pink, as inferrd's Emergents. Under the result, switch the colours from Heights to Tall trees pink: the canopy is muted greens up to a cut-off height and pink at or over it. The cut-off starts at the tallest 10% of the cover over 2 m; a slider sets your own (then kept for every area until Auto). It says how many trees reach it.
- The tree download is now two buttons: All trees (CSV), and Tall trees only (CSV) for those at or over the pink height.
- The CSV gives NZTM2000 easting and northing (EPSG:2193), named as such, beside latitude and longitude, and a new column for how far each tree rises above the canopy round it. It opens in Excel with macrons and dashes intact.

## 0.15.0 — 2026-11-16

- New: HowTall? web, at /web/, for a computer. It reads a whole block, not just a tap: a circle of 10 to 500 m radius (up to about 78 ha), or an area you draw by clicking its corners, up to 100 ha. Double-click or click the first corner to finish; Backspace takes a corner off, Esc stops.
- For the area it gives the tallest tree, the number of trees over 5 m (and per hectare), cover over 2 m, mean canopy height, the share of the area in each height class, and the ten tallest trees (click one to go to it).
- Download trees (CSV): every tree over 5 m with its height, the ground under it, whether it stands out, NZTM and latitude/longitude, and the survey.
- Where the newest survey leaves gaps in the area, up to two older surveys fill them; each survey used is named, with its share of the area.
- The phone app is unchanged. A 100 ha area reads roughly 5 to 15 MB.

## 0.14.3 — 2026-11-16

- Tapping a labelled tree shows its more exact height in place of its old label, rather than on top of it. Tapping another tree puts the first one's label back.

## 0.14.2 — 2026-11-15

- Opening box: the body text is a size smaller (13 px, was 14 px).

## 0.14.1 — 2026-11-15

- Opening box: "Welcome to" is small and grey on its own line, with "HowTall?" bigger under it.

## 0.14.0 — 2026-11-15

- The app is named HowTall? everywhere it shows: header, page title, installed-app name, About, messages and README. The address and repo stay howtall.
- The opening box starts "Welcome to HowTall?, by Rutherford ecology", with "How accurate are these heights?" as a smaller heading under it.

## 0.13.1 — 2026-11-15

- The opening caution is now "How accurate are these heights?" and says what the evidence supports: for most trees, within about half a metre of a measured height, often closer. It names where heights can be further out: steep slopes (measured from the ground under the treetop, so a tree leaning downhill can read a metre or more tall), bluffs and cliff edges (false trees), narrow pointed crowns (tips missed, so a little short) and old surveys (the year is under each result). "Don't show this again" is reset so everyone sees the new wording once.

## 0.13.0 — 2026-11-15

- A caution on opening: "Rough guide, not gospel". Heights are usually within a metre or two, but can be further out on steep slopes (trees leaning downhill read tall), at bluffs and cliff edges (false trees), where the survey is a few years old, and on narrow pointed crowns. Measure on the ground where a height matters. It shows each time until "Don't show this again" is ticked; plain OK shows it again next time.

## 0.12.1 — 2026-11-15

- More dots: v0.12.0 left out too many. A tree now needs to rise 3 m, or a tenth of its height, above the canopy round it (was 5 m or a fifth). 200 m circles: forest 73 → 130 stand out (81 dots zoomed out), Waikato farmland 26 → 48, Canterbury farm 14 → 47 (the taller trees along its shelterbelts now show). A 50 m forest circle has 4 dots plus the five labelled tops.

## 0.12.0 — 2026-11-15

- Dots only on trees that stand out: the five tallest (labelled, as before) and any tree that rises at least 5 m, or a fifth of its height, above the canopy round it. The canopy level is the 95th-percentile height in a ring 8 to 20 m from the tree's top, with gaps and water counted as open ground. That picks emergents over a forest and lone trees in open ground, and leaves out trees in an even canopy and along shelterbelts.
- Tested, 200 m circles: Bay of Plenty forest 744 trees → 73 stand out (51 dots zoomed out); Waikato farmland 315 → 26; Canterbury farm with shelterbelts 200 → 14. A 50 m forest circle went from 43 dots to 1 plus the five labelled tops.

## 0.11.0 — 2026-11-15

- The circle goes up to 200 m radius (about 12.5 ha), up from 100 m. Tested in dense Bay of Plenty forest: 2.3 s and 2.4 MB for a fresh 200 m circle, 744 trees found.
- Tree dots are thinned on screen so a big circle isn't a solid mass of dots: tallest first, a dot is drawn only if it's at least 12 px from the others. Zooming in shows more (143 dots zoomed out on that 200 m circle, 686 two zoom levels in). Taps pick from the dots that are showing.

## 0.10.1 — 2026-11-15

- A tap within about a fingertip (22 px) of any tree shows that tree's height instead of starting a new circle. This includes the pink tallest tree and the green labelled tops, which didn't respond to taps before. Where trees are close together, the nearest one to the finger is shown. The tap area was 12 px before, and only for the small dots.

## 0.10.0 — 2026-11-15

- Tidier panel; on a phone it's about a fifth shorter, so more map shows.
- About is at the bottom, on the same line as Buy me a coffee. The map buttons (Aerial, Ground, Topo) now fit beside the logo on one row.
- The tallest-tree figure is smaller.
- Average height is gone.
- The LiDAR is one line: when it was flown and whose it is (for example "LiDAR 2019–2022 · © BOPLASS · CC BY 4.0").
- Only the newest survey is shown; the buttons for older surveys are gone. An older survey is still used where the newest stops short of the spot.

## 0.9.0 — 2026-11-15

- Topo is now LINZ's NZ Topo50 map from zoom 12 in (from the LINZ Data Service, CC BY 4.0), with OpenTopoMap further out, where a 1:50,000 map shrunk down can't be read. Topo50 is drawn for 1:50,000, so close in it's enlarged.
- The Data Service key is in the page, by Malcolm's choice (low risk; the same key the catchment maps use).
- Aerial stays Esri's: the Data Service has no nationwide aerial map, and LINZ Basemaps needs its own kind of key.

## 0.8.0 — 2026-11-15

- The LiDAR credit names each survey's own licensor (often a council or a councils' group: BOPLASS for Bay of Plenty, Environment Canterbury for Canterbury), under the result and on the map, as CC BY 4.0 asks. Before, everything was credited to LINZ, which publishes the surveys but often isn't their licensor. howtall reads the licensor from the last 8 KB of the survey's collection.json, once per survey, and remembers it.
- Licence: code under PolyForm Strict 1.0.0, howtall's own words and images under CC BY-NC-ND 4.0 (LICENSE, as in WhatDatBird). Before, the repo had no licence.
- About and README list the sources and licences.

## 0.7.0 — 2026-11-15

- Topo map as a third option beside Aerial and Ground: OpenTopoMap (the same topo layer as occurd.), with the tree heights coloured on top, a little more see-through than on the aerial so the contours and tracks show. It has detail to zoom 17; closer in it's enlarged. The choice is remembered.
- On a phone the Aerial/Ground/Topo buttons sit under the ? button so the header fits the screen.

## 0.6.0 — 2026-11-15

- One dot per tree, not a cluster per crown. Two tops count as separate trees only if the canopy dips between them by at least 2 m, or a quarter of the shorter tree's height (whichever is more), and rises again; tops closer than 2 m are always one tree. A dense 50 m forest circle went from 135 dots to 51.
- The tallest tree is now the tallest real tree top in the circle. Before, it was the circle's highest point, which could be the side of a bigger tree just outside the circle (a Hamilton park showed 42.9 m for a crown flank; now 30.4 m, the tallest top inside).
- The five labelled tops are the five tallest trees, at least 6 m apart.

## 0.5.1 — 2026-11-15

- The menu's inferrd. link goes to its new address, inferrd.rutherfordecology.co.nz.

## 0.5.0 — 2026-11-15

- Every tree top over 5 m in the circle now has a small dot (tops at least 3 m apart, so one broad crown counts once). Tap a dot to see that tree's height; tapping a dot doesn't start a new circle, and the dots have a wide tap area for fingers.

## 0.4.0 — 2026-11-15

- Where I am is now a small target button on the map, above the zoom buttons, instead of a full-width bar.
- Says clearly when the phone's Location (GPS) is off: an error from the phone now says to turn Location on, and if the phone gives no answer at all, a hint appears after 7 seconds (it gives up after 15).
- A tap on the map while waiting for a location cancels the wait.

## 0.3.1 — 2026-11-15

- New address: howtall.rutherfordecology.co.nz (the github.io address redirects).
- Apps menu links Rightree and Soundabouts at their new rutherfordecology.co.nz addresses.

## 0.3.0 — 2026-11-15

- Rutherford Ecology branding: "by Rutherford ecology" under the app name opens a menu with the Rutherford Ecology website and links to the other apps.
- Buy me a coffee link at the bottom of the panel, and in the menu and About.
- Icons from the shared Rutherford Ecology line set (occurd's icons.js), with new tree, mountain, shell and tail icons drawn in the same style.
- Home-screen icon redrawn in the style of the other small apps.

## 0.2.0 — 2026-11-15

- Tree and Area modes replaced by one: every tap reads a circle and reports the tallest tree in it, the tree you tapped (highest point within 3 m), the five tallest tops, cover over 2 m and its mean height.
- Circle radius up to 100 m (about 3 ha, at most about 3 MB a tap), was 50 m.
- New Ground view (Aerial | Ground, top right): no photo and no trees, just the bare earth from the LiDAR ground model at 1 m, hillshaded from the north-west with ×2 vertical exaggeration, over Esri's world hillshade outside the circle.
- Heights image drawn about 100× faster (corners projected, the rest interpolated), so big circles stay quick on a phone.
- The map now moves to fit the whole circle above the results panel.
- Tree-top labels that would overlap are left off (dot only) until you zoom in.
- Zoom buttons moved to bottom right.

## 0.1.0 — 2026-11-15

- First version, split out of inferrd's LiDAR tab as a phone app.
- Tree mode: tap a crown, get the highest point within 3 m, plus nearby tree tops labelled on the map.
- Area mode: circle of 10–50 m radius with tallest tree, five tallest tops, cover over 2 m and its mean height.
- Where I am: GPS position, tallest tree within the GPS accuracy.
- Reads only the LiDAR blocks under the spot (~0.7–0.8 MB a tap), keeps them for later taps nearby; survey found from the tile name, no tile lists downloaded.
- Heights drawn in viridis over the imagery, resampled to lon/lat so the 1 m cells line up.
- Older surveys covering the spot can be picked from buttons under the result.
- Installable to a phone home screen (manifest and icons).
