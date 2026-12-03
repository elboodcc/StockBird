# 🦅 Stockbird

**Stockbird** is a lightweight Manifest V3 browser extension that acts as a real-time visual chess assistant on web-based chess boards. It tracks move history, reconstructs board states, computes legal candidate moves with positional and tactical scoring, and overlays clean SVG arrows and square highlights directly on top of the board.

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
