# Racquel Quest Wiki

Welcome to the official **Racquel Quest** wiki! **Racquel Quest** is a multi-target duel engine inspired by classic Middle-earth encounters, bringing turn-based tactical combat, dynamic character leitmotifs, and articulated 3D weapon clashes to the browser and desktop.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture & Repository Layout](#architecture--repository-layout)
3. [Game Mechanics & Combat Formula](#game-mechanics--combat-formula)
4. [Warriors, Weapons & Armour](#warriors-weapons--armour)
5. [Bard Audio Synthesizer](#bard-audio-synthesizer)
6. [Getting Started & Local Development](#getting-started--local-development)
7. [Controls & Arena Features](#controls--arena-features)

---

## Project Overview

Originally designed as an object-oriented Java duel simulator (`Quest.java`), **Racquel Quest** has been expanded into three synchronized implementations sharing the same roster, equipment modifiers, and combat resolution rules:

* **Online Web Arena (`web/`)** — Built with vanilla HTML5, CSS3, ES Modules, and **Three.js** for real-time 3D rendering, weapon clash starbursts, particle sparks, and Web Audio synthesis.
* **Rust WebAssembly Core (`wasm/`)** — High-speed combat resolution compiled via `wasm-pack` with automatic JavaScript fallback when running without a build step.
* **Java Swing Desktop Edition (`desktop-swing/`)** — Native desktop interface using `javax.swing` and `javax.sound.midi` for MIDI character themes.

---

## Architecture & Repository Layout

```text
racquel-quest/
├── .gitignore
├── README.md
├── racquel-quest.code-workspace
├── .vscode/
│   ├── extensions.json
│   └── tasks.json
├── web/
│   ├── index.html          # Main arena UI, HUD cards, and chronicle log
│   ├── css/
│   │   └── app.css         # Responsive dark theme, health bars, & damage animations
│   └── js/
│       └── app.js          # Three.js arena, articulated rigs, Bard synth, & turn loop
├── wasm/
│   ├── Cargo.toml          # Rust crate configuration (wasm-bindgen, getrandom)
│   └── src/
│       └── lib.rs          # Compiled resolve_strike() combat math
└── desktop-swing/
    └── SwingQuestFrame.java # Standalone Java Swing + MIDI desktop version
```

---

## Game Mechanics & Combat Formula

Each duel is a turn-based clash between the player's chosen warrior and an opponent. On each turn, the player can choose one of three actions:

* **Quick Strike** — Reliable attack with a `+8` accuracy bonus and `1.0x` damage scaling.
* **Heavy Blow** — High-risk, high-reward strike with a `-16` accuracy penalty and `1.45x` damage scaling.
* **Gandalf Boon** — Usable **once per quest**, summoning Gandalf's light to restore **+26 HP** without ending the player's turn.

### Hit & Damage Calculation

1. **Hit Chance (%)**:
   $$\text{HitChance} = \text{clamp}\big(\text{AttackerDex} + \text{ArmourDexShift} + \text{WeaponHitShift} + \text{ActionShift},\ 25,\ 95\big)$$
   A random roll from `1` to `100` must be less than or equal to $\text{HitChance}$ to connect.
2. **Damage Dealt**:
   $$\text{Damage} = \max\Big(2,\ \text{round}\big((\text{AttackerAtk} + \text{WeaponBonus}) \times \text{ActionMultiplier}\big) - \text{DefenderDefense}\Big)$$

---

## Warriors, Weapons & Armour

### Warriors

| Warrior | Base HP | Base Attack | Base Dexterity | Visual Style |
| :--- | :---: | :---: | :---: | :--- |
| **Aragorn** | 130 | 18 | 68 | Forest green tunic & cape, bearded ranger rig |
| **Legolas** | 105 | 16 | 86 | Agile elven build, golden hair, woodland cloak |
| **Urukhai** | 150 | 21 | 52 | Heavy muscular frame, crimson cape, orcish brow |

### Weapons

| Weapon | Attack Bonus | Hit Shift | 3D Model |
| :--- | :---: | :---: | :--- |
| **Anduril** | +9 | +6% | Silver broadsword with gold crossguard and pommel |
| **Aeglos** | +8 | +9% | Long ash spear with gold collar and leaf-shaped blade |
| **Waraxe** | +12 | -6% | Heavy crescent battleaxe with rear and top spikes |

### Armour

| Armour | Defense | Dexterity Shift | Visual Finish |
| :--- | :---: | :---: | :--- |
| **Mithril** | 7 | +2% | Bright silver-steel plate with polished trim |
| **Rohirrim** | 5 | +4% | Burnished leather and bronze accents |
| **Warplate** | 9 | -5% | Dark forged iron with spiked pauldrons |

---

## Bard Audio Synthesizer

The **Bard** module generates procedural leitmotifs in real time using the browser's **Web Audio API** (and `javax.sound.midi` in the Java Swing client), switching themes dynamically based on whose turn it is:

* **Aragorn** — Noble `triangle` wave melody at `360 ms` tempo (`A3 – C4 – E4 – D4 – E4 – A4 – G4 – E4`).
* **Legolas** — Swift, airy `sine` wave arpeggio at `240 ms` tempo (`G4 – B4 – D5 – E5 – D5 – B4 – C5 – D5`).
* **Urukhai** — Heavy, menacing `sawtooth` bassline at `310 ms` tempo (`A2 – A2 – C3 – G#2 – G2 – G2 – A#2 – E2`).
* **Weapon Clash SFX** — Synthesized metallic ringing overtones triggered whenever a strike lands.

---

## Getting Started & Local Development

### 1. Running the Web & Three.js Arena

Because the web client uses ES Modules, serve the project folder over a local HTTP server:

```bash
# From the web/ directory (or root of the online bundle)
python3 -m http.server 8000
```

Open `http://localhost:8000/index.html` in any modern browser.

### 2. Compiling the Rust WebAssembly Module (Optional)

If you have `wasm-pack` installed, you can compile the Rust combat core so `app.js` executes native WASM:

```bash
cd wasm
wasm-pack build --target web --out-dir ../web/pkg
```

### 3. Running the Java Swing Desktop Version

```bash
cd desktop-swing
javac SwingQuestFrame.java
java SwingQuestFrame
```

---

## Controls & Arena Features

* **Orbit Camera**: Click and drag (or touch and drag on mobile) anywhere inside **The Duel Arena** to rotate the 3D camera around the fighters.
* **Live Loadout Preview**: Changing the **Warrior**, **Weapon**, **Armour**, or **Opponent** dropdowns immediately rebuilds the 3D character rigs and updates the Bard theme.
* **Audio Controls**: Use **Mute Bard** and the **Vol** slider in the top-right header to control music and clash sound effects at any time.