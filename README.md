# Fieldwork

An online team word-association spy game for 4–8+ players.

Two teams, **Ember** and **Tide**, each pick a spymaster. The spymaster sees which of the 25 cards belong to their team and gives a one-word clue plus a number. Teammates tap cards they think match. Civilians end your turn; the burned agent loses the game on the spot. First team to find all its contacts wins.

**Play:** https://panreta.github.io/Jackpot/

## How online play works

The site is static (GitHub Pages) and uses peer-to-peer connections through [PeerJS](https://peerjs.com/):

- Opening the site creates a table with a random code in the URL. Click **Copy invite link** and send it to your players.
- The first browser at a table hosts the game. If the host closes their tab, another player takes over automatically with the game intact.
- The host's browser also saves the board, so a host who reloads picks up where they left off.

Limits: connections go through PeerJS's free public signalling server and need WebRTC. A few strict corporate or school networks block that; if someone can't connect, try a phone hotspot. The spymaster key is hidden by the interface only, so it works on trust.

## Files

- `fieldwork.html` — the page source (also published as a Claude artifact, where it uses Claude's shared database instead of PeerJS).
- `index.html` — generated for GitHub Pages. After editing `fieldwork.html`, run `python3 build.py`.
