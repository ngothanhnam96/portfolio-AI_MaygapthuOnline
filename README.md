<p align="center">
  <img src="docs/banner.svg" alt="Gắp Thú Online" width="100%">
</p>

<p align="center">
  <b>A claw-machine game in the arcade corners of a Vietnamese night market.</b>
</p>

<p align="center">
  <img alt="dependencies" src="https://img.shields.io/badge/dependencies-0-3f9a2f?style=flat-square"> <img alt="tests" src="https://img.shields.io/badge/tests-58%20passing-3f9a2f?style=flat-square"> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES%20modules-f6c445?style=flat-square">
</p>

<p align="center">
  <img src="docs/screens/play1.png" alt="Inside the night-market arcade" width="88%">
</p>

A claw-machine game for the browser, set in the arcade corners of a Vietnamese night market.
Move the claw, drop it, and hope the plush holds on all the way to the chute. Toys pile up and
roll with real 2D physics, the claw swings on its cable, and a loose grip lets go halfway up.

Zero dependencies, no build step, no image files. Every toy, machine and the claw are drawn in
SVG from code, and the sound is synthesised with WebAudio.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screens/title.png" alt="Title screen"><br><b>Title screen</b><br><sub>The first screen.</sub></td>
    <td width="50%"><img src="docs/screens/play1.png" alt="The machine"><br><b>The machine</b><br><sub>Move the claw and drop it.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screens/play2.png" alt="In play"><br><b>In play</b><br><sub>A round under way.</sub></td>
  </tr>
</table>

## The machines

| Machine | Theme | Coins | Claw | Star targets | Rarest toy |
|---------|-------|-------|------|--------------|------------|
| 🏮 Góc Chợ Đêm | A string of coloured bulbs over a night-market stall | 10 | 100% | 50 / 120 / 190 | Gấu Nâu (Hiếm) |
| 👾 Tiệm Game Phố Cũ | Pixel neon and a flickering hi-score | 9 | 92% | 50 / 120 / 190 | Trâu Nước, Cá Chép Đỏ (Hiếm) |
| 🌕 Đêm Trung Thu | Full moon and swaying star lanterns | 8 | 85% | 60 / 140 / 220 | Thỏ Ngọc, Lân Con (Quý) |
| 🧧 Phiên Chợ Tết | Apricot blossoms and red envelopes | 8 | 80% | 70 / 160 / 240 | Rồng Con (Huyền thoại) |

One star on a machine unlocks the next.

## The toys

Twelve original plush animals in four rarities: Mèo Mướp, Cún Vàng, Gà Con, Heo Đất, Ếch
Xanh (Thường, 10 points), Trâu Nước, Cá Chép Đỏ, Gấu Nâu (Hiếm, 25), Thỏ Ngọc, Voi Con, Lân
Con (Quý, 60) and Rồng Con (Huyền thoại, 150). Each has its own size, weight and fabric grip:
the chick is tiny, the elephant is heavy, and the satin carp slips.

## Features

- **Real claw feel:**
  - The claw hangs on a damped pendulum. Stop hard and it swings, and a swinging claw lands
    off target.
  - Grip depends on how centred the drop is, the toy's weight and fabric, the machine's claw
    strength, and whether another toy is lying on top.
  - A weak grip slips while lifting. A firm grip can still fly off if the claw swings too hard
    on the way back.
- **Physics:** toys fall, pile, roll and settle. A glass divider guards the chute, and a toy
  that tumbles over it still counts.
- **Scoring:**
  - Points by rarity.
  - A combo multiplier for winning drops in a row (up to ×3).
  - +15 for a lucky tumble into the chute, +30 for each extra toy in one drop.
  - +100 for emptying the machine, plus 20 for every coin left.
- **Collection book (Bộ sưu tập):** every toy you win is kept with a count and a short blurb.
  Toys you have not won show as silhouettes.
- **Controls:** on-screen left, Thả and right buttons, the arrow keys and Space, or drag on the glass. A
  dotted guide shows where the claw will land, and you have 15 s to aim each coin.
- **Saving:** best score and stars per machine, the collection and your name are saved.
  Leaving mid-round saves the exact state, mid-swing included, and the home screen offers
  **Chơi tiếp**.
- **Seasonal backdrops (Phông sự kiện):** the home screen shows the next Vietnamese event with
  a countdown, and the 🎉 button dresses any machine for it. 13 events: Tết, Valentine, 8/3,
  30/4 & 1/5, 1/6, Trung Thu, 2/9, 20/10, Halloween, 20/11 (Nhà giáo), 24/11 (Ngày Văn hóa
  Việt Nam), Noel and New Year's Eve. Choose **Tự động** to always follow the next event, pick
  one by hand, or turn it off. The backdrop only changes the art: toys and rules stay the
  machine's own. It can be changed mid-round from the 🎉 button in the top bar.
- **Phones:** the machine scales to the screen, with big touch buttons under it.
  Reduced-motion settings are respected.

## Run it

```bash
npm start    # http://127.0.0.1:5173
npm test     # 54 tests, about a second, no dependencies
```

## What the tests prove

- **Every toy can be won** in every machine that holds it: with a perfect drop, each is won at
  least 4 times in 20 seeds.
- **Every machine's three stars are reachable**, and one star is within reach in most rounds.
- **Physics:**
  - Piles start at rest, inside the walls, with no overlaps.
  - A settled pile does not creep (less than 0.5 px in 10 s).
  - The divider holds, and the chute takes toys.
- **Determinism:**
  - The same seed and inputs replay the same round byte for byte.
  - A round saved mid-carry resumes exactly.
- **Rules:**
  - Coins, the aim timer and auto-drop.
  - Misses and the grip rules.
  - Lucky and double bonuses, clear bonus and refund.
  - The score always equals the sum of its explained lines.
- **Artwork:** every toy, machine and the claw is well-formed SVG with unique, prefixed ids,
  and every `url(#…)` and `href="#…"` points to something real.
- **Seasonal backdrops:** the next event is right on known days (20/11, 24/11, Noel's two
  days, New Year's Eve running into 1 January, Tết 2027), something is under 100 days away on
  every day from 2026 to 2030, the lunar table covers 2026–2030, every machine draws
  well-formed in every backdrop, and junk settings fall back to no backdrop.
- **Safety:** the player's name is escaped wherever it reaches the markup.

## Docs

| | |
|---|---|
| [01-SPEC](docs/01-SPEC.md) | Goal, game loop, requirements |
| [02-DESIGN](docs/02-DESIGN.md) | Architecture, physics, claw, scoring, art |
| [03-TASKS](docs/03-TASKS.md) | What was built, what comes next |
| [04-TESTING](docs/04-TESTING.md) | Test suites and the browser playthrough |
| [05-DEPLOY](docs/05-DEPLOY.md) | GitHub Pages, debug hooks, storage |
| [Script](Script.md) | Presentation script for demos |

## Licence

GPL-3.0 — see [LICENSE](LICENSE).
