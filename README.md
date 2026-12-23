# mohma1191.linkpc.net

Personal retro-cyber / terminal landing page hosted on **GitHub Pages** with zero external dependencies, an interactive browser terminal, seven pure-JS arcade games, a War Robots hangar showcase, and a public projects overview.

## What's Inside

- **`index.html`** — Self-contained single-file dark-mode site (`#0b0f14` with neon cyan/emerald accents), optional CRT scanlines overlay, optional Matrix rain canvas, spinning ASCII Tux widget, live clock, and tab navigation (`Home` / `Terminal` / `Arcade` / `Hangar` / `Projects`).
- **`CNAME`** — Points GitHub Pages to `mohma1191.linkpc.net`.
- **Zero PII / Zero Open Ports** — Static client-side HTML/CSS/JS only. No full name, no email address, no home IP, no location, no private keys, and no ports exposed on any home network or VM.

## Custom Domain Setup (2 Steps)

### 1. DNSExit `CNAME` Record
In your DNSExit DNS management panel for `linkpc.net`, create or update the `CNAME` record:

| Type | Name / Host | Target / Points To |
| --- | --- | --- |
| `CNAME` | `mohma1191.linkpc.net` | `mohamedm104m2-star.github.io` |

Because this uses a `CNAME` to GitHub Pages, **no home IP address is exposed** and **zero inbound ports** need to be opened or forwarded.

### 2. GitHub Pages Settings
1. Open **Settings → Pages** in the `mohamedm104m2-star/mohamedm104m2-star.github.io` repository.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`**, and folder **`/ (root)`**, then click **Save**.
3. Under **Custom domain**, confirm `mohma1191.linkpc.net` is populated (from the `CNAME` file). Once DNS propagates, enable **Enforce HTTPS**.

## Features

- **Interactive Terminal Emulator** — `help`, `whoami`, `neofetch`, `projects`, `hangar`, `games`, `date`, `matrix`, `crt`, `clear`, `echo <text>`, `quote`
- **Playable Pure-JS Arcade** (`localStorage` best scores):
  1. Neon Snake (Arrow / WASD + mobile D-pad)
  2. Brick Breaker (mouse / touch / arrow paddle)
  3. Tic-Tac-Toe vs Unbeatable AI (minimax)
  4. Reaction Time Tester (ms + best score)
  5. Cyber Hop (one-button Flappy-style canvas game)
  6. Memory Match (4×4 pair grid + move counter)
  7. Codebreaker (four unique digits + exact/misplaced clues)
- **War Robots Hangar** — `V6UCMI` / `mohma1191yt` personal best stats & active bot lineup
- **Projects & Tools** — General public summaries of desktop/Linux utilities and tinkering
