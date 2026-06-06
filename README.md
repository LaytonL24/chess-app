# Chess App

A browser-based chess game built with React and TypeScript. Drag pieces to move, play full games with standard rules, and get feedback when the game ends.

## Features

- 8×8 board with drag-and-drop piece movement
- Legal move validation (check, checkmate, stalemate, draws)
- Move highlights for the selected piece
- Pawn promotion (choose queen, rook, bishop, or knight)
- Endgame modals (checkmate, stalemate, draw) with **Play again**
- Move counter below the board

## Tech stack

- [React](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- [Create React App](https://create-react-app.dev/)

## Prerequisites

- [Node.js](https://nodejs.org/) (v16 or newer recommended)
- npm (comes with Node)

## Getting started

Clone the repo and install dependencies:

```bash
git clone https://github.com/LaytonL24/chess-app.git
cd chess-app
npm install
```

Run the app locally:

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser. The page reloads when you save changes.

Build for production:

```bash
npm run build
```

Output goes to the `build/` folder. You can serve it with any static host (e.g. [Netlify](https://www.netlify.com/), [Vercel](https://vercel.com/), or GitHub Pages).

## How to play

1. **Black moves first** (opponent team).
2. **Click and drag** a piece to move it. Illegal moves snap back.
3. **Highlighted squares** show where the selected piece can go.
4. When a pawn reaches the last rank, pick a promotion piece from the modal.
5. When the game ends, use **Play again** to reset the board.

## Project structure

```
src/
├── component/
│   ├── Chessboard/   # Board UI and drag-and-drop
│   ├── Referee/      # Game state, modals, play again
│   └── Tile/         # Individual squares and piece display
├── models/           # Board, pieces, positions, moves
├── referee/rules/    # Per-piece move rules
├── Constants.ts      # Starting position and board constants
└── Types.ts          # Piece and team enums
```

Piece images live in `public/assets/images/`.

## Acknowledgments

This project follows the chess tutorial and architecture from [FrontendCodingYT](https://github.com/FrontendCodingYT/coding-projects/tree/master/reactjs-projects/chess-app). Piece assets and core game logic are based on that reference implementation.

## License

This project is for learning and portfolio use. Check asset and tutorial repo licenses if you reuse or redistribute the code.
