# Gotham Rugby — website widgets

Small, dependency-free JS widgets embedded on [gotham.rugby](https://gotham.rugby) (Squarespace).
Served through jsDelivr straight from this repo.

## gk-fixtures.js — "Next up" schedule block

List + calendar view of upcoming practices and matches, styled with the
[Gotham Knights design system](https://github.com/ptcrash/gotham-rugby-design-system).
Renders inside a shadow root so Squarespace CSS can't touch it. Follows the Squarespace
section theme automatically (dark sections → navy register, light sections → paper register);
force one with `data-theme="light"` or `"dark"` on the root div.

**Embed (Squarespace Code Block):**

```html
<div id="gk-fixtures-root"></div>
<script src="https://cdn.jsdelivr.net/gh/ptcrash/gotham-website-widget@<commit-sha>/gk-fixtures.js"></script>
```

Pin to a commit SHA, not `@main` — jsDelivr caches branch URLs for up to 12 hours.
After every data change: commit, push, update the SHA in the Code Block.

**Data:** the `EVENTS` array at the top of the file.
- `t`: `"match"`, `"practice"` (any training: practice, speed, weight, touch, Intro to Gotham), or `"social"`
- `n`: match title `"v Opponent"` (home) or `"@ Opponent"` (away); `"Playoffs"` etc. for placeholders
- `time`: `"7:00 PM"`, a range `"7:30–8:30 PM"`, or `""` for TBA
- `loc`: venue, or `""` for TBA. For Randall's Island practices use "Randall's Island · Field TBA" until the permit is confirmed.
- `comp`: competition tag shown on matches (`"EGU"`, `"IGR"`)
- `note`: optional, shown after the venue (e.g. `"Weather permitting"`)
- `label`: optional override for the small type label under the title (e.g. `"Club"` for the AGM, which otherwise reads "Social")
- `url` + `cta`: optional button on the row that links somewhere (e.g. `url: "/intro"`, `cta: "Come try it"`). `cta` defaults to "Details". The button disappears once the event has passed.

**Roadmap:** replace `EVENTS` with a fetch from the club's public Google Calendars (or a small service in front of them).

## gk-stats.js — stat row

Three mono figures with uppercase labels, for the navy "We Are Knights" band on the homepage.
Edit the `STATS` array. Same embed pattern: `<div id="gk-stats-root"></div>` + pinned script tag.

## Credit

Inspired by [SimonCzaplinski/nyifc-widget](https://github.com/SimonCzaplinski/nyifc-widget),
the hand-rolled schedule widget behind [NY International FC](https://www.nyintfc.com). Same idea —
one small JS file, GitHub as the CMS, jsDelivr as the CDN, list-first with a calendar view — rebuilt
on the Gotham Knights design system. Thanks, Simon.
