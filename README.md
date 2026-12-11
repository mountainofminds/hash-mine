# Hash-Mine ⛏️

**Learn SHA-256 by building it by hand, one bit at a time, inside a procedurally generated pixel-art mine.**

Hash-Mine is an educational browser game about cryptographic hash functions and Bitcoin-style proof of work. You compute a real SHA-256 hash step by step through small puzzles: padding, rotations, shifts, XOR, Ch, Maj, modular addition and register shifting. Then you grow a mining company that automates the work, and finally your mine enters a proof-of-work race against rival mines.

Everything ships as **one self-contained HTML file**. There is no build step, no framework and no server. The artwork, character names and sounds are generated procedurally at runtime.

> UI language: German. The cryptography underneath is the real FIPS 180-4 SHA-256.

---

## Purpose

Most explanations of SHA-256 stop at a block diagram. Hash-Mine makes you *do* the algorithm so you can learn it by hand:

- You see why padding works the way it does, because you place the `0x80` byte and the length field yourself.
- You feel the difference between `ROTR` (bits wrap around) and `SHR` (zeros come in).
- You add with carries modulo 2³² column by column, and watch the top carry fall off.
- You learn that inside a round, Σ1, Ch, Σ0 and Maj are independent and can run in parallel. The 64 rounds, however, form a strict chain, so more workers cannot speed that part up. Amdahl's law shows up as a game mechanic.
- You experience the **avalanche effect**: one wrong bit from a careless worker ruins the whole hash, so every error must be found.
- You understand **proof of work**: every leading zero bit of the final hash is twice as rare as the previous one, so it pays extra.

Every finished hash is checked against the browser's built-in `crypto.subtle.digest('SHA-256')`, so the game is provably computing the real thing.

---

## The mine is the algorithm

The isometric mine is a 1:1 map of one SHA-256 compression:

| Mine | SHA-256 |
|---|---|
| **Mine entrance** with headframe | Padding: message → 512-bit block → words W0–W15 |
| **Rooms** W16–W63 | Message schedule: `Wᵢ = σ1(Wᵢ₋₂) + Wᵢ₋₇ + σ0(Wᵢ₋₁₅) + Wᵢ₋₁₆` |
| **Levels** 0–63 | The 64 compression rounds (registers a–h) |
| **Treasure vault** | Final addition `H = H0…H7 + a…h`. The treasure is lifted up the shaft |

Room Wᵣ is attached to level r because round r consumes exactly that word. Selecting a room or level draws its data dependencies as lines (green when ready, red when still pending). A depth gauge shows all 64 levels at a glance.

Each room or level opens a **workbench** with its sub-steps laid out as a small dependency graph (independent steps grouped, arrows between stages, an animated pickaxe on the current step):

- **Room (9 steps):** σ0 ROTR, σ0 SHR, σ0 XOR, σ1 ROTR, σ1 SHR, σ1 XOR, then three additions
- **Level (8 steps):** Σ1 ROTR, Σ1 XOR, Ch, Σ0 ROTR, Σ0 XOR, Maj, T1 addition, register shift

Bitwise steps are solved on one highlighted byte (the other 24 bits follow the same rule), and additions on the lowest 8 bits with explicit carries. That keeps every puzzle short without hiding the mechanism.

---

## Gameplay and progression

### 1. Choose a difficulty
Difficulty currently sets your starting balance of **Hashcoins**:

| Difficulty | Start |
|---|---|
| Cheater | 4000 |
| Happy Miner | 1000 |
| Minenzwerg | 150 |
| Steinzeit-Opfer | 0 |

### 2. Work in someone else's mine
You start as a hired hand in the *Grube Glückauf*. Its crew computes the hash, and you take on contracts:

- **Shift:** solve 3 rooms in 3 levels by hand. Pay: 40 Hashcoins plus 3 per leading zero bit.
- **Single order:** one room or one level of your choice. Pay: 6 Hashcoins.

### 3. Found your own mine (100 Hashcoins)
Now the whole treasure is yours (150 + 10 per leading zero bit + 3 per corrected worker error). But every step of every room and level has to be computed by you or by your staff. Your own mistakes cost 1 Hashcoin each in the final reward (capped at −20).

### 4. Build the company
Staff can be hired in any order:

| Role | What it does | Base price |
|---|---|---|
| **Specialists:** Polsterer (padding), Dreher (ROTR), Schieber (SHR), XOR-Rechner, Wähler (Ch), Mehrheitsrichter (Maj), Addierer, Registerträger | Take over one algorithm component completely. You commission them per step in the workbench, and they work visibly in sub-steps (one row, bit column or sum column at a time). | 5 |
| **Vorarbeiter** (foreman) | Runs a whole room on their own | 15 |
| **Ebenenmeister** (level master) | Runs a whole level including its room | 30 |
| **Schatzheber** (tool) | Performs the final addition and lifts the treasure | 10 |
| **Minen-CEO** | Runs the entire hash and starts the next one, so you no longer give orders. Can be paused at any time; running sub-steps still finish. | 1000 |

- Each additional hire of the same kind costs 10 % more.
- Specialists can be upgraded through seven speed tiers: 500, 375, 281, 211, 158, 118 and 30 ms per sub-step. Each upgrade costs 50 % more than the last.
- Workers start with about 7 % errors per step and get more accurate with experience.
- A worker error is never silent: the block turns red, you get a hint about where in the byte the error sits, and you fix it in the same interface.
- Coordinators are shown as flagged figures in the mine, including while they wait for predecessors.

### 5. The mining race
Once your mine can produce a hash without you (CEO, Schatzheber and at least one specialist of each of the 8 types), it enters a **proof-of-work competition** against two rival mines. Your browser hashes with real SHA-256 (with a midstate optimisation like real miners). The difficulty adapts to your hash rate, and each block won pays 150 Hashcoins.

---

## Features at a glance

- Real SHA-256: a full traced implementation for the puzzles plus a fast mining core, both verified against Node's `crypto` and the browser's WebCrypto
- Isometric, procedurally generated pixel mine: per-seed palettes, depth-dependent rock strata, day/dusk/night skies, workers, coordinators, minecart lift and treasure animation
- Alternative flat **task board** view (selectable from the view menu)
- Touch-friendly: drag to pan, three zoom levels, depth gauge, and context-sensitive overlay buttons on phones
- Accessible controls: 44 px touch targets, clear marking of tappable elements, explanations below each puzzle, `prefers-reduced-motion` respected
- Progress saved in `localStorage` (per browser)
- Procedural chiptune-style sound effects (off by default)

---

## Running it

No installation required.

```bash
git clone https://github.com/<your-user>/hash-mine.git
cd hash-mine
# open the file directly …
open hash-mine.html            # macOS
xdg-open hash-mine.html        # Linux
# … or serve it locally
python3 -m http.server 8000    # then visit http://localhost:8000/hash-mine.html
```

**GitHub Pages:** rename `hash-mine.html` to `index.html` (or add a redirect) and enable Pages for the repository.

The only external resources are Google Fonts (Pixelify Sans, Inter, JetBrains Mono), with system font fallbacks. The game runs fully offline otherwise.

**Browser support:** any current Chromium, Firefox or Safari (desktop and mobile). WebCrypto verification requires a secure context (`https://` or `localhost`); everything else works from `file://` too.

### Developer mode

Append `#dev` to the URL to get a debug toolbar:

- **+1000** Hashcoins
- **Schritt lösen:** solve the current workbench step
- **Alle anstellen:** hire a full company including the CEO
- **Mining-Vorschau:** unlock the mining race

In dev mode a `window.HM` object exposes the game state for scripted testing.

---

## Project structure

```
hash-mine.html   # the entire game: markup, styles, SHA-256 engine, rendering, game logic
README.md
```

Inside the script, the main sections are:

1. **Engine:** traced SHA-256 (`trace()`), which records every intermediate value (W, σ, Σ, Ch, Maj, T1, T2, register states), plus a fast midstate-based mining core.
2. **Task model:** 114 tasks (padding, 48 rooms, 64 levels, final) with data dependencies, each split into sub-steps with their own dependency graph.
3. **Workbench:** step models (`rot`, `bit`, `add`, `pad`, `reg`) that can be driven either by the player or by a worker in timed sub-steps.
4. **Company simulation:** specialists, foremen, level masters, CEO, the foreign-mine crew, errors and rewards.
5. **Isometric renderer:** canvas 2D with procedurally generated cube sprites, depth sorting, and a crisp overlay for labels and dependency lines.
6. **Mining race:** real proof-of-work hashing against simulated rivals.

---

## Roadmap ideas

- Difficulty levels that also affect error rates, worker speed and rewards
- A "tamper" level: change one character in mined data and watch the proof of work collapse
- Multi-block messages (chained compression), and a block chain where each hash includes the previous one
- English UI translation
- Follow-up modules for AES, RSA and elliptic-curve cryptography

---

## License

No license has been chosen yet. Add a `LICENSE` file before publishing if you want others to reuse the code.
