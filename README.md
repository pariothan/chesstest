# Funky Chess

Chess where the rules change every game. Live at https://prosodic.net/chesstest/.

## Playing

Standard chess is fully implemented: castling, en passant, promotion, check, checkmate and stalemate, plus draws by threefold repetition, the fifty-move rule and insufficient material. Click a piece and then a square, or drag it. Undo takes back the last move.

**Random game** bends the rules:

- 1 to 3 changes to how pieces move, picked from 13, such as pawns that step sideways, rooks that hop like knights, or kings that move two squares;
- half the time, 1 or 2 invented pieces that replace the bishops;
- 15% of the time, a 6×6 or 10×10 board.

A briefing lists the changes in effect. The rules dialog sets any of these by hand, along with castling, en passant, the draw rules and promotion.

## Running it

Plain HTML, CSS and JavaScript with no build step. Open `index.html`, or serve the folder with any static server.

## Files

| File | Contents |
|---|---|
| `chess.js` | The game: board, move generation, the rule engine, random rules and the interface |
| `index.html`, `styles.css` | The page and its look |
| `rule-framework.js`, `rule-examples.js` | An earlier, more general rules framework, with examples such as Chess960, King of the Hill and atomic chess. The game doesn't load them; `debug.html` does. |
| `debug-chess.js` | An earlier standalone version of the game, not loaded by any page |
| `test.html` | A standalone board prototype that doesn't use `chess.js` |
