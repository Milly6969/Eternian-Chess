Eternian Chess — Experimental Gentler Difficulty Ladder (2026-12-01)

The file `index.html` is based on your latest Calibration Lab build, retaining the existing artwork, analysis arrows, PWA setup, sound, character dialogue, unlocks and saved-record structure.

Only Tri-Klops, Evil-Lyn and Skeletor were changed, as described in calibration_report.md. Mer-Man stays unmodified.

INSTALL IN GITHUB DESKTOP
1. Make a backup copy of the current index.html in your Eternian-Chess repository.
2. Extract the ZIP, then copy index.html into the root of that repository.
3. Keep the existing stockfish folder or copy in the bundled stockfish folder; do not delete any other assets.
4. Commit your changes in GitHub Desktop and Push origin. Refresh the installed PWA if the old version is cached.

CAUTION: The settings are candidates based on automated tests; they are not verified absolute human or Chess.com bot Elo. Adjacent win percentages change with opening, phone speed and randomness.

IMPORTANT: Trap Jaw, Stinkor and Scare Glow retain their old stronger Stockfish profiles and may now be harder than Skeletor; their special powers are not included in these tests. No character powers, unlock records or points were measured in tournaments.

The Stockfish files are provided in accordance with GPLv3: https://github.com/nmrugg/stockfish.js; https://github.com/official-stockfish/Stockfish. The bundled JS header states copyright/license.

STOCKFISH HINT UPDATE (1 December 2026)
- Sorceress hints use Stockfish 19 Lite, Skill Level 20, 900 ms per hint; never Classic AI.
- First hint identifies the piece; second reveals the best move and arrow.
- If Stockfish cannot load, hint displays an error instead of silently falling back.
- All bot playing-strength profiles remain unchanged from Gentler Ladder Trial.
- Deployment: keep the stockfish directory beside index.html on GitHub Pages.


LANGSCHWERT-INSPIRED PIECE ANIMATIONS
Smooth 540ms lift-and-glide for normal moves, captures, castling and promotions, plus a brief landing motion. Respects reduced-motion setting. All characters, calibrated bot settings, custom piece sets, Stockfish hints and saved progress logic are retained. No import/reset is required for existing progress.
