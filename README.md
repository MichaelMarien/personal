# Personal projects

Single-file web apps. No build step, no framework — just open `index.html`.

## Live (GitHub Pages)

- 👑 **Prinsessen Spelletjes** — princess-themed mini-games for a 5-year-old Dutch speaker (iPad landscape): https://michaelmarien.github.io/personal/princess/
- 🏀 **Scoreboard** — basketball scoreboard with NBA + BNXT team logos: https://michaelmarien.github.io/personal/scoreboard/
- ⚽ **Voetbal Scorebord** — soccer scoreboard with all FIFA World Cup 2026 squads + famous European clubs: https://michaelmarien.github.io/personal/soccer/

Pages is configured to deploy from `main` / root. Every push redeploys automatically (~1 min).

## Add to iPad home screen

Open the URL in Safari → **Share** → **Add to Home Screen** → launches full-screen with the app icon.

## Projects

### `princess/` — Prinsessen Spelletjes 👑
Four mini-games (memory, dress-up, find-the-item, battleship). Dutch TTS, generated SFX, drag-and-drop, wake lock. See `princess/docs/` for design spec and implementation plan.

### `scoreboard/` — Scoreboard 🏀
Two-team scoreboard with quarter tracking, fuzzy team-name matching, NBA/BNXT logos, persistent state. Every finished game (tap **🏁 EINDE**) is saved to a game history; the **🏆 Klassement** button shows NBA-style standings (W, L, PCT, GB, home/away, PPG, OPP, DIFF, L10, streak), a results list with delete + CSV export, and per game a simulated NBA-style box score (tap a result): player minutes, points, FG/3P/FT, rebounds, assists, steals, blocks, turnovers, fouls — generated from the team roster and always adding up to the final score.

### `soccer/` — Voetbal Scorebord ⚽
Two-team soccer scoreboard: goals, count-up match clock, halves/extra-time/penalties, yellow & red cards, penalty-shootout tally. Type a team name to auto-match its flag/crest (fuzzy matching) and tap the badge to browse the full squad — all 48 FIFA World Cup 2026 nations plus famous European clubs, with each player's number, position, club and stats. Country flags via flagcdn, club crests via ESPN. Persistent state, wake lock.
