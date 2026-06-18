# 🏆 Álvaro Morata Memorial Award

**Como 1907 v Pumas UNAM · FIFA World Cup 2026**

A single-file dashboard tracking goals scored at the 2026 FIFA World Cup by players from [Como 1907](https://comofootball.com) and [Pumas UNAM](https://pumas.mx). Named in honour of Álvaro Morata — Como's most illustrious striker and a man who has never let a big occasion affect his finishing.

Live scoreboard. Per-match goal log. No server. No API key. One HTML file.

---

## Players tracked

| Club | Player | National team |
|---|---|---|
| Como 1907 | Martin Baturina | 🇭🇷 Croatia |
| Como 1907 | Nicolás Paz | 🇦🇷 Argentina |
| Como 1907 | Assane Diao | 🇸🇳 Senegal |
| Pumas UNAM | Adalberto Carrasquilla | 🇵🇦 Panama |

---

## Features

- **Live scoreboard** — big club-vs-club goal tally with ambient glow on the leader
- **Per-match rows** — one row per match played, showing matchup, result, and `⚽ 35'` when a goal lands
- **Auto-update** — one click fetches fresh data from [openfootball/worldcup.json](https://github.com/openfootball/worldcup.json), a free public-domain GitHub dataset updated daily
- **No API key, no backend, no build step** — deploy by dropping `index.html` anywhere static hosting is available
- **Responsive** — columns stack on mobile

---

## Data source

Goals are pulled from **[openfootball/worldcup.json](https://github.com/openfootball/worldcup.json)** — a community-maintained, public-domain JSON dataset hosted on GitHub's CDN (`raw.githubusercontent.com`). It supports CORS, so the browser fetches it directly.

The dataset records goal scorer names and minutes. It does **not** record assists, substitution timing, or starting lineups. Data is updated by the openfootball maintainer roughly once per day.

---

## Usage

### Deploy

The entire dashboard lives in `index.html`. No dependencies to install, no build process.

```bash
# Clone and open locally
git clone https://github.com/teowaits/<repo-name>.git
open index.html
```

Or drop `index.html` on any static host — [GitHub Pages](https://pages.github.com), [Netlify](https://netlify.com), [Vercel](https://vercel.com) — and it works immediately.

### Update results

Click **Update Results** in the dashboard. The page fetches the latest openfootball JSON, parses goals for the four tracked players, and re-renders. The footer shows the timestamp of the last GitHub commit to the dataset.

---

## Customising

### Add or change tracked players

Edit the `TRACKED` array near the top of the `<script>` block in `index.html`:

```js
var TRACKED = [
  {
    name:    'Martin Baturina',
    tokens:  ['baturina'],          // lowercase last-name fragments used to match goal strings
    country: 'Croatia',             // must match openfootball team name exactly
    flag:    '🇭🇷',
    club:    'como',                // 'como' | 'pumas'
  },
  // add entries here …
];
```

`tokens` is an array of lowercase substrings checked against each goal scorer string in the openfootball data. Use the player's last name — it should be unique within their squad. For players with accented names openfootball may abbreviate (e.g. `"N. Paz"`), so listing a few variants is safe:

```js
tokens: ['n. paz', 'nicolas paz', 'nico paz']
```

### Change club colours

Two CSS variables control the club accent colours:

```css
--como:  #4DAAE8;   /* Como blue  */
--pumas: #F5B800;   /* Pumas gold */
```

---

## Palette

| Token | Hex | Role |
|---|---|---|
| Average Green | `#3CAC3B` | Header strip, Update button, win results |
| Hermes | `#2A398D` | Player card backgrounds |
| Torch Red | `#E61D25` | Loss results, error messages |
| Light Gray | `#D1D4D1` | Body text |
| Dark Heather Grey | `#474A4A` | — |
| Como blue | `#4DAAE8` | Como accents |
| Pumas gold | `#F5B800` | Pumas accents |

---

## Acknowledgements

- Goal data: [openfootball/worldcup.json](https://github.com/openfootball/worldcup.json) — public domain, CC0
- Fonts: [Bebas Neue](https://fonts.google.com/specimen/Bebas+Neue) + [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts
- Inspiration: every Álvaro Morata penalty

---

## License

MIT
