# TFT Stats Tracker

A single-file website that tracks a group of Teamfight Tactics players on the
NA ladder: standings, a ladder-climb graph with tier-labelled axis and
Grandmaster/Challenger cutoff lines, average placement over time, top comps
(named by carry), a bounty list of most 8th-place finishes, and a fantasy league
with head-to-head comparisons and season awards.

## How it works

Everything is in `index.html` — no build step, no backend. On every visit the
page fetches live data from the tactics.tools API
(`ap.tft.tools/player/stats/...` and `ap.tft.tools/player/master-ranks/...`)
and renders with Chart.js (loaded from the jsDelivr CDN). Those are the only
two external hosts the page talks to. The player list you add/remove is saved
in your own browser's localStorage; nothing is sent anywhere else.

## Fantasy league

Players are paired round-robin each week (Monday to Sunday, Vancouver time) and
score points by placement, with only their first 10 ranked games counting.
Everything is computed from the match data the page already loads. Tune
`FANTASY_POINTS`, `FANTASY_LINEUP` and `AWARD_MIN_GAMES` in the script.

## Run it

Open `index.html` in a browser, or serve the folder with any static host
(GitHub Pages, Netlify, etc.).

## Contribute

Fork, make your change, open a pull request. Default players live in
`DEFAULT_PLAYERS` near the top of the script. `SET` is the tactics.tools set
code (190 = Set 19) — bump it when a new set launches.
