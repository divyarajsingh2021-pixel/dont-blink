# DON'T BLINK — Cognitive Reflex Arcade

A browser-based arcade suite of **10 cognitive, reflex, memory, math, and precision mini-games** built with vanilla HTML, CSS, and JavaScript for static deployment on **Vercel**.

Live site: https://dont-blink-two.vercel.app/

## Games Included

| # | Game | Route | Focus |
|---|------|-------|-------|
| 1 | Don't Blink | `/` | Reaction time with Classic, Tricky Flashes, Sudden Death & Daily Seed modes |
| 2 | Color Rush | `/color-rush` | Optical shade discrimination under a countdown timer |
| 3 | Perfect 10 | `/perfect-10` | Internal rhythm — stop the clock at 10.000s |
| 4 | Target Blitz | `/target-blitz` | 30-second precision aim & combo speed |
| 5 | Chimp Memory | `/chimp-memory` | Working memory number-sequence recall |
| 6 | Typing Blitz | `/typing-blitz` | 30-second WPM typing sprint |
| 7 | Math Sprint | `/math-sprint` | Rapid true/false arithmetic challenge |
| 8 | Stack Tower | `/stack-tower` | Precision block-stacking timing |
| 9 | Pattern Simon | `/pattern-simon` | Visual/audio sequence memory |
| 10 | Stealth Dodge | `/stealth-dodge` | Obstacle evasion survival |

## Features

- **High-Precision Timing:** Uses `window.performance.now()` to avoid `setInterval` drift and measure reactions accurately.
- **Offline Web Audio:** Synthesized arcade sound effects with zero external audio downloads.
- **Duel Links & Share Cards:** Challenge URLs (`?vs=...`), WhatsApp sharing, and downloadable PNG result cards.
- **Local Persistence:** Personal bests, leaderboards, and achievements stored safely in `localStorage` with fallbacks when storage is blocked or full.
- **Accessibility:** Pinch-to-zoom enabled, `Escape` closes modals, `prefers-reduced-motion` respected.

## Local Development

```bash
npx serve .
```

To deploy to Vercel:

```bash
npx vercel --prod
```

## CI Checks

`.github/workflows/ci.yml` runs on pushes and pull requests to `main` to verify JS syntax (`node --check`), HTML viewports/canonicals/local links/10-game nav switcher, unguarded DOM listeners, `noopener,noreferrer` on `window.open`, clipboard fallbacks, undefined CSS variables, and valid `vercel.json`.

## License

MIT — see [LICENSE](LICENSE).
