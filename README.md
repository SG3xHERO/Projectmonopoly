# Monopoly Bank

A single-page money tracker for playing Monopoly on one shared iPad — no paper money needed.

Open `index.html` in Safari (or host it, e.g. with GitHub Pages) and use **Share → Add to Home Screen** for a full-screen app.

- 2–8 players, configurable starting money, GO amount and currency
- One-tap **Pass GO** per player
- Pay between any player, the Bank, or the optional Free Parking pot
- "Each player" option for Chance/Community Chest cards (birthday, chairman, etc.)
- History log with undo
- Game is saved on the device, so closing the tab doesn't lose balances
- **Phone keypad** (when opened on claude.ai): each game gets a 4-letter code. Join it from your phone to enter payments there while the iPad shows balances only. Opened as a plain file, the page runs on one device without codes.
- **Sound modes** (tap the sound button to cycle): *Silly* picks a random daft noise for every payment, Pass GO, fine and undo; *Classic* is a cash register; *Off*.

## Credits

Sound files in `sounds/` come from [uisfx](https://github.com/romainsimon/uisfx) (arcade and rubber packs) and are dedicated to the public domain under CC0 1.0 (see `sounds/LICENSE-AUDIO.txt`). The cartoon noises (honks, quacks, kazoo, sad trombone and the rest) are synthesised in the browser. The sound files load over the web, so they play when the page is hosted (claude.ai or GitHub Pages) rather than opened as a local file.

