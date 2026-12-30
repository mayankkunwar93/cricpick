<p align="center">
  <img src="assets/cricpick-thumbnail.jpg" alt="CricPick" width="760">
</p>

<h1 align="center">CricPick</h1>

<p align="center">
  Nine cricketers. Nine categories. Choose well.<br>
  One HTML file. No build step, no server, no dependencies.
</p>

<p align="center">
  <a href="#play-it">Play</a> ·
  <a href="#how-the-game-works">How it works</a> ·
  <a href="#put-it-on-your-own-site">Put it on your site</a> ·
  <a href="#editing-the-game">Editing</a>
</p>

---

## Play it

- **Hosted:** https://mayankkunwar93.github.io/cricpick/
- **Offline:** download `index.html` and open it in any browser.

## Screenshots

| Opening | A round in play |
| --- | --- |
| ![Title](docs/shot-title.jpg) | ![Playing](docs/shot-play.jpg) |

| End of the innings | On a phone |
| --- | --- |
| ![Result](docs/shot-result.jpg) | ![Phone](docs/shot-phone.jpg) |

## How the game works

Nine cricketers walk out one at a time, at random, from a squad of 83. You never see who is next.

Put each one in the category that suits him best. You score up to **100** there: the finest in the squad for that category score full marks, weaker ones score less, and the slot fills red through amber to green with the score.

Each category can be used only once in an innings, so every pick is a gamble. Spend **Most Runs** on a good batter now, or hold it hoping for Tendulkar?

- **25 categories**, nine dealt at random each round, so no two rounds play the same. Every deal is checked for a sensible spread of batting and bowling.
- **One undo** an innings, and a **hint** that dims the two worst categories for ten points.
- **Daily challenge:** everyone gets the same nine cricketers on a given date, so scores can be compared.
- **Friends on one device:** two to six players, each round using the same nine cricketers and the same nine categories, with a live scoreboard and chat.
- Difficulty, light and dark themes, zoom, full screen, keyboard play, a squad list and a shareable result image.

All figures are international Test, ODI and T20I records only. No franchise leagues.

## Put it on your own site

### GitHub Pages

1. Push this repository to GitHub.
2. Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Live at `https://mayankkunwar93.github.io/cricpick/` within a minute or two.

### Blogger, WordPress or any CMS

Open `src/cricpick-embed.html`, copy all of it, and paste it into a post in **HTML view**. It is self-contained and everything is scoped to `#cricpick`, so it will not disturb your theme.

### Any web host

Upload `index.html`. That is the whole site.

## Editing the game

Everything is in one file, in this order:

| Part | What it holds |
| --- | --- |
| `<style>` | All the styling, scoped to `#cricpick`. Scoreboard and scorebook themes, phone layout. |
| `PLAYERS` | The squad. One line per cricketer, clearly marked at the top of the script. |
| `FLAGS` | Flag artwork for each country. |
| `POOL` | The 25 categories, how each is scored and how it is described. |
| Scoring | `points`, `standing`, `scale` for the red-to-green colouring. |
| Match flow | `startMatch`, `startInnings`, `place`, `endInnings`, `nextTurn`. |
| Screens | `render` and the `*HTML` functions it calls. |

### Adding a cricketer

Add one line to `PLAYERS`:

```js
{n:"Name", c:"IND", r:"bat", t:[matches, runs, average, strikeRate, hundreds, wickets, bowlAvg, economy],
                              o:[...same for ODIs...], i:[...same for T20Is...]}
```

Use `0` where a figure does not exist. Scoring rescales itself to whoever is in the list, so nothing breaks as the squad grows. Countries without flag artwork fall back to the country code.

### Adding a category

Add an entry to `POOL` with a key, a name, a one-line description, an icon, a colour, a `v` function returning the value to score, and `low: 1` if a smaller number is better.

## Privacy

No accounts, no tracking, no analytics. Your best score, stats and settings stay in your own browser.

## A note on the data

The squad is drawn from career records. Retired players' figures are fixed; a handful of recent players may drift as they keep playing. Corrections by pull request are welcome.

## Licence

MIT. See [LICENSE](LICENSE).

Cricketers' names and records are used for identification only. This is an unofficial fan project, not connected with any board, league or player.
