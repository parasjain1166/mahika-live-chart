# Mahika Live Chart

One single file — `MahikaLiveChart.py` — is the whole chart. Download it once,
keep it in one permanent folder, and future updates install themselves through
the **Update** button inside the chart. No new zip, no new folder, no
same-name confusion.

## Run

1. Put `MahikaLiveChart.py` in a permanent folder, e.g. `Documents\MahikaLiveChart`.
2. Put your `.env` file in the **same folder**, beside the chart file.
3. Run: `python MahikaLiveChart.py`
4. The chart opens at `http://localhost:8001`.

## Your keys stay on your PC

Broker API keys live only in your local `.env` file. They are never in this
repository and must never be committed here. **Never commit keys, tokens, or
your `.env` file.**

## Updates

The chart checks `update.json` in this repo. When a newer version is
published, clicking **Update** in the chart downloads it, verifies its
SHA-256, keeps a hidden backup of the previous version, replaces the same
file in place, and restarts. **Rollback** restores the backup.

## v2.2.0

TradingView-like cursor movement (drag left-right and up-down, pinch/wheel
zoom at the cursor, >> Latest return), Cursor menu (Normal arrow / Crosshair /
Dot / Horizontal / Vertical / Eraser), direct Eraser button, clean right price
scale with small zone labels inside the chart, and a GTF Zone on/off fix.
The GTF Trade Score panel stays below the chart.

## v2.2.1

Fixes the Windows updater backup permission error when an old
`MahikaLiveChart.py.bak` is read-only or hidden. Includes all v2.2.0
cursor movement, Cursor menu, Eraser, clean price labels, and GTF Zone
on/off changes.

## v2.2.2

Fixes the real-browser drag/cursor bug: persisted OpenAlgo widget
navigation could restore over the host settings and disable pan, and
Normal arrow mode showed a grab/crosshair instead of the OS arrow.
Navigation is now re-applied after restore and on pointerdown,
Normal arrow uses the default arrow cursor with native crosshair
lines hidden, and drag works left-right and up-down. Includes the
v2.2.1 updater permission fix.

## v2.2.3

Zone labels no longer overlap or compress. Each zone line carries
at most one compact label (Arjuna/Duryodhan daily LTF,
Krishna/Karna HTF, Entry, SL, Target, distal), and when two lines
are closer than a label-height on screen their labels merge into a
single label (for example "DURYODHAN LTF + Entry") instead of
sitting on top of each other. Labels re-cluster automatically on
pan, zoom and resize. Includes the v2.2.2 drag/cursor fix.

## v2.2.4

Zone colour-line system: no long name labels on chart lines, only
tiny P (proximal) / D (distal) / E (entry) / SL / T (target) marks.
HTF Krishna/Karna lines are orange dashed, Arjuna purple, demand
distal green, Duryodhan red, entry blue, SL white dashed, target
green dashed. Marks of lines too close together merge (e.g. P+E).
Full names and details stay in the GTF Trade Score panel below.
Includes the v2.2.3 label de-overlap and v2.2.2 drag/cursor fix.
