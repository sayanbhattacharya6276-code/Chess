♞
Knight — Royal Chess
ByteByBuddy Edition                                                       
~Sayan Bhattacharya
A fully featured chess game built in a single HTML file — no installation, no server, just open and play.
File Type
HTML	Dependencies
None	Game Modes
3	Puzzles
25


Overview
Knight is a complete, self-contained chess application delivered as a single HTML file. It requires no installation, no internet connection after the initial load, and no external libraries at runtime. Simply open the file in any modern browser to start playing.
The game features a polished neumorphic UI, full chess rules including special moves, an AI opponent, a puzzle roadmap, and a built-in tutorial — all in one file.

Features
Game Modes
Feature	Description
Two Players	Play locally against a friend on the same device. Full move history and timers included.
VS Computer	Challenge the AI at Easy, Medium, or Hard difficulty using a minimax engine with alpha-beta pruning.
Puzzle Mode	Solve 25 curated tactical puzzles across Easy, Medium, and Hard tiers on a visual roadmap.

Chess Rules Implemented
•	All standard piece movements — King, Queen, Rook, Bishop, Knight, Pawn
•	Castling (kingside and queenside) with full legality checks
•	En passant capture
•	Pawn promotion with piece selection dialog
•	Check and checkmate detection
•	Stalemate detection
•	Insufficient material draw — game ends automatically when checkmate is impossible
•	Fifty-move rule (draw)

UI & Experience
•	Neumorphic light design with classic brown/cream board colors
•	Piece highlighting, legal move dots, last-move indicators, and check highlighting
•	10-minute chess clock per player with low-time warning
•	Full move history in algebraic notation
•	Captured pieces display for both sides
•	Board flip button
•	Undo move (single move in 2P, two moves in AI mode)
•	Sound effects for moves, captures, check, and game over
•	Responsive layout — works on desktop, tablet, and mobile

Tutorial System
•	Interactive piece movement guide with animated mini-boards
•	Special rules walkthrough (castling, en passant, promotion)
•	Opening principles with 7 illustrated lessons
•	Piece values reference chart

Getting Started
Requirements
No installation required. You need only:
•	A modern web browser (Chrome, Firefox, Edge, Safari)
•	The chess_enhanced.html file
How to Run
•	Download chess_enhanced.html to your computer
•	Double-click the file — it opens directly in your default browser
•	Alternatively, drag and drop the file onto any browser window
No server, no npm install, no setup. The file is fully self-contained.

AI Difficulty Levels
Feature	Description
Easy	Mostly random moves, occasionally takes free captures. Great for beginners.
Medium	3-ply minimax with basic piece-square evaluation. Plays reasonably solid chess.
Hard	4-ply minimax with alpha-beta pruning and advanced positional scoring. A real challenge.

Puzzle Roadmap
The puzzle system features 25 tactical puzzles arranged on a visual roadmap. Puzzles unlock sequentially and cover:
•	Easy — Back Rank Mate, Corner Trap, Corridor Mate, Smothered Mate, Arabian Mate, and more
•	Medium — Knight Forks, Pins, Discovered Attacks, Boden's Mate, Dovetail Mate, and more
•	Hard — Hook Mate, Queen Sacrifices, Legal's Mate, Opera Mate, and more
Your progress is tracked with a visual progress bar and star rating system. Solve puzzles to unlock the next challenge.

Draw Conditions
The game automatically detects and declares draws for the following conditions:
•	Stalemate — the player to move has no legal moves and is not in check
•	Insufficient Material — neither side has enough pieces to deliver checkmate:
•	  King vs King
•	  King vs King + Bishop or Knight
•	  King + Bishop vs King + Bishop (same-colored squares)
•	Time Out — a player's clock reaches zero (the opponent wins)

File Structure
The entire application lives in a single file — chess_enhanced.html — with the following internal structure:
•	CSS Variables & Styles — Neumorphic design system, board colors, responsive breakpoints
•	HTML Layout — Top bar, collapsible sidebar, board area, right panel, modals
•	Chess Engine — rawMoves, legalMoves, allLegal, doMove, execMove, inChk, insufficientMaterial
•	AI Engine — minimax with alpha-beta pruning, piece-square tables, positional evaluation
•	Puzzle System — 25 puzzle definitions, roadmap renderer, move validator
•	Tutorial System — Piece guide, special rules stepper, opening principles, piece values
•	Audio Engine — Web Audio API tones for move, capture, check, and game-over sounds
•	Timer System — Per-player countdown clocks with low-time warnings

Controls
Feature	Description
Click a piece	Select it — legal moves appear as blue dots
Click a dot / target	Execute the move
New Game button	Reset the board and clocks
Undo button	Take back the last move (or last two in AI mode)
Flip button	Rotate the board 180°
☰ Menu button	Toggle the sidebar to switch modes

Known Limitations
•	No online multiplayer — local play and AI only
•	No save/load game state between sessions
•	Threefold repetition draw is not yet detected
•	AI always plays as Black in VS Computer mode

Credits
Developed by ByteByBuddy as a self-contained browser chess application.
Built with: Vanilla JavaScript, CSS3, Web Audio API, Google Fonts (Cinzel & Nunito).
Chess piece symbols use Unicode standard chess characters. No external chess libraries were used — the move generator, legal move filter, and AI engine are all written from scratch.


♞  Open chess_enhanced.html in your browser to start playing  ♞
