# Geometría Musical

Interactive music theory visualizer and guided learning web app that represents chords and scales as geometric polygons in modular pitch space ($\mathbb{Z}_{12}$).

## Features

- **Dual Geometric Spaces**
  - **Chromatic Clock ($\mathbb{Z}_{12}$)**: arranges the 12 pitch classes around a clock face so musical intervals become arc lengths and transposition becomes polygon rotation.
  - **Circle of Fifths ($x \mapsto 7x \bmod 12$)**: isomorphic coordinate transform where harmonic affinity maps to geometric proximity and diatonic scales appear as contiguous 7-note arcs.
- **Six Guided Interactive Lessons**
  1. *The Chromatic Clock* — modular arithmetic in $\mathbb{Z}_{12}$ and intervals as arc distances.
  2. *Chords as Polygons* — symmetry of augmented triads (equilateral triangles), diminished 7th chords (squares), and major/minor chiral mirror reflections.
  3. *Transposition as Rotation* — preserving polygon geometry while rotating pitch classes.
  4. *The Circle of Fifths* — multiplicative generator $\gcd(7, 12) = 1$ as a coordinate change.
  5. *Scales & Maximal Evenness* — why the 7-note diatonic pattern (`2-2-1-2-2-2-1`) forms a contiguous slice on the circle of fifths.
  6. *Key Signatures: Rotation & Mutation* — generating sharps and flats by sliding the diatonic arc.
- **Interactive Sandbox**
  - Explore 6 chord shapes (Major, Minor, Augmented, Diminished, Diminished 7th, Major 7th) and 4 scale shapes (Major, Natural Minor, Major Pentatonic, Whole Tone) across all 12 tonics.
  - Toggle between Chromatic and Circle of Fifths views, overlay chiral mirror triads with their symmetry axis, and inspect computed key signatures and accidentals (`♯` / `♭`).
- **Real-Time Audio Synthesis**
  - Polyphonic browser playback powered by Tone.js (`PolySynth`) supporting both simultaneous chord playback and arpeggiated playback with synchronized vertex highlighting.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| [React 19](https://react.dev) | UI framework |
| [TypeScript](https://www.typescriptlang.org) | Static typing |
| [Vite](https://vite.dev) | Dev server and production bundler |
| [Tone.js](https://tonejs.github.io) | Web Audio polyphonic synthesis and arpeggio scheduling |
| [Tailwind CSS v4](https://tailwindcss.com) | Styling and dark theme layout |
| [Oxlint](https://oxc.rs) | Fast JavaScript/TypeScript linter |

## Project Structure

```text
src/
├── App.tsx                         # Lesson reader, chapter navigation, and sandbox mode
├── main.tsx                        # Application entry point
├── index.css                       # Tailwind CSS entry
├── components/
│   ├── CircleChromatic.tsx         # SVG polygon renderer for Chromatic & Circle of Fifths views
│   └── LessonCircle.tsx            # Embedded interactive lesson card with playback controls
├── data/
│   └── lessonsContent.ts           # Structured chapters, callouts, and embedded circle configs
└── lib/
    └── theory.ts                   # Z12 pitch math, chord/scale shapes, key signatures, Tone.js audio
```

## Getting Started

**Prerequisites:** Node.js `>= 22.12` (or `^20.19`) and npm.

```bash
npm ci
npm run dev
```

Open the local Vite URL printed in the terminal (default `http://localhost:5173`).

## Available Scripts

```bash
npm run dev      # Start local development server with HMR
npm run lint     # Run Oxlint checks
npm run build    # Type-check with tsc -b and build production bundle
npm run preview  # Preview the production build locally
```

Convenience `Makefile` targets (`make dev`, `make lint`, `make build`, `make preview`) are also available.
