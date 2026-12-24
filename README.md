# TFT Stats Tracker

A single-file website that tracks a group of Teamfight Tactics players on the
NA ladder: standings, a ladder-climb graph with tier-labelled axis and
Grandmaster/Challenger cutoff lines, average placement over time, top comps
(named by carry), and a bounty list of most 8th-place finishes.

## How it works

Everything is in `index.html` — no build step, no backend. On every visit the
page fetches live data from the tactics.tools API
(`ap.tft.tools/player/stats/...` and `ap.tft.tools/player/master-ranks/...`)
and renders with Chart.js (loaded from the jsDelivr CDN). Those are the only
two external hosts the page talks to. The player list you add/remove is saved
in your own browser's localStorage; nothing is sent anywhere else.

## Run it

Open `index.html` in a browser, or serve the folder with any static host
(GitHub Pages, Netlify, etc.).

## Contribute

Fork, make your change, open a pull request. Default players live in
`DEFAULT_PLAYERS` near the top of the script. `SET` is the tactics.tools set
code (190 = Set 19) — bump it when a new set launches.
