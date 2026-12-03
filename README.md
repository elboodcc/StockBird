# 🦅 Stockbird

**Stockbird** is a real-time visual chess assistant extension for Chromium browsers (`Manifest V3`). It tracks game moves as they happen, evaluates legal candidate moves, and draws SVG arrows, square highlights, and a floating HUD directly over the chessboard so you can inspect lines visually while playing or analyzing without blocking clicks on the board.

> **What it does in short:** Reads move history, reconstructs the board state, scores legal moves tactically and positionally, and displays live arrows and square highlights over the board.

![Stockbird HUD and board arrows](screenshot.png)

## Quick Overview
- **Compatibility:** Google Chrome, Brave, Microsoft Edge, and other Chromium-based browsers (`Manifest V3`) with no heavy external software required.
- **How it works:** Monitors game move updates, filters legal moves, ranks top suggestions, and renders an interactive floating HUD alongside the board.
- **Quick setup:** Download the release `.zip` (or repository ZIP), extract the folder, and load it unpacked in `chrome://extensions/` with **Developer mode** enabled.

## Features
- **Real-Time Move & Board Tracking:** Automatically monitors game updates and move history to keep suggestions aligned with the current position.
- **Legal Move & Tactical Evaluation:** Filters legal moves and ranks top candidates based on captures, checks, castling, central control, piece development, and square safety.
- **SVG Board Overlay:** Draws scalable arrows and origin/destination square highlights without blocking board clicks.
- **Customizable Floating HUD:**
  - Toggle overlay visibility (`ON / OFF`)
  - Switch between `Top 1`, `Top 2`, and `Top 3` move lines
  - Automatic turn detection or manual turn override (`White` / `Black`)
  - Board orientation toggle (`Flip: ON / OFF`) for flipped or standard boards
  - Custom primary arrow color and arrow opacity slider

## Installation (Unpacked Extension)
1. Download this repository (`Code` → `Download ZIP`) and extract the folder on your computer.
2. Open your Chromium-based browser (Chrome, Brave, or Edge) and go to `chrome://extensions/`.
3. Enable **Developer mode** in the top-right corner.
4. Click **Load unpacked** and select the `stockbird` folder.
5. Open a chess game in your browser to see the **Stockbird** HUD and board arrows in action.

## Disclaimer
Use this tool responsibly for position analysis, training, and testing. Using automated or real-time move assistance in rated or competitive matches against other players may violate fair-play rules on chess platforms.
