# ♛ BlastMate — 3D Chess Arena

**BlastMate** is a single-file, responsive 3D Chess web game powered by **Three.js** and **WebGL**. Play against a built-in Minimax AI or a friend locally with complete FIDE rules, instant switching between full 3D orbit and a crisp 2.5D top-down tactical view, procedural Web Audio sound effects, and a signature **3D Checkmate King Explosion** animation.

---

## ✨ Key Features

- **💥 Explosive Checkmate Animation** — On checkmate (or timeout), the camera zooms into the defeated King as it glows red-hot and shatters into 40+ bouncing 3D physics shards with shockwaves and slow-motion impact.
- **🎯 Switchable 3D & 2.5D Top-Down Views** — Toggle smoothly between **White 3D**, **Black 3D**, **Top 3D**, and a flat **2.5D Overhead View** with high-contrast custom piece tokens and a clean tactical board layout.
- **♟️ Complete FIDE Rules Engine** — Supports Castling (King-side & Queen-side), En Passant, Pawn Promotion (Queen/Rook/Bishop/Knight), Check, Checkmate, Stalemate, Threefold Repetition, 50-Move Rule, and Insufficient Material draws.
- **🤖 Built-in AI & 2-Player Mode** — Minimax engine with Alpha-Beta pruning and Piece-Square Tables across 3 difficulty levels (**Easy**, **Medium**, **Hard**), plus local 2-player mode with optional Auto-Flip.
- **🔊 Procedural Web Audio SFX** — Real-time synthesized sound effects for moves, captures, castling, promotions, checks, and King detonation — zero external audio files required.
- **📱 Responsive Laptop & Mobile UI** — Collapsible glassmorphism settings drawer, mobile bottom action bar, pinch-to-zoom, live chess clocks, move hints, undo, Standard Algebraic Notation (SAN) history, and captured piece material advantage tracker.

---

## 🛠️ Tech Stack

- **HTML5 & CSS3** (Single-file architecture, glassmorphism UI, responsive layout)
- **Vanilla JavaScript (ES6+)** (Custom chess engine, Minimax + Alpha-Beta AI, smooth orbit camera)
- **Three.js (r128)** (Sculpted 3D Staunton geometry, procedural marble textures, particle physics)
- **Web Audio API** (Synthesized game SFX)

---

## 🚀 Quick Start

No build step or dependencies to install:

1. Download or clone the repository.
2. Open `index.html` in any modern desktop or mobile browser.
3. Click any piece to view legal moves, drag to orbit in 3D, and scroll/pinch to zoom.

---

## 🎮 Controls

| Action | Desktop | Mobile |
|---|---|---|
| Select / Move Piece | Left Click | Tap |
| Rotate 3D Board | Click + Drag | 1-Finger Drag |
| Zoom In / Out | Mouse Wheel | 2-Finger Pinch |
| Toggle Settings | Settings Icon / `Esc` | Bottom Bar → Settings |
| Switch to 2.5D Overhead View | Top Bar → `Top View` | Bottom Bar → `Top View` |

---

## 📄 License

MIT License — feel free to fork, customize, and build upon it.
