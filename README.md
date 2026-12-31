# Jackpot

Online party games. **Play:** https://panreta.github.io/Jackpot/

## Rhyme Bot

A rap battle game for 2+ players. Each round, players are paired into battles and each rapper in a battle gets their own verse with blanks. Fill them in (try to rhyme, or hit 🎲 for a random word; empty blanks get random words when time runs out). Then the robot MC plays a beat and shows each verse as subtitles beside it, lighting up the line to rap, and the rapper performs it out loud. Everyone not in that battle votes: 100 points per vote, plus 100 for the winner. With an odd number of players, one person sits out each round and judges. With just 2 players, the robot judges, mostly on rhymes. To try it alone, the host can click **Add 5 robot players** (Test mode panel): robots fill their blanks with random words and vote for a random rapper. Play it at `/rhymebot/`.

## Fieldwork

An online team word-association spy game for 4–8+ players.

Two teams, **Ember** and **Tide**, each pick a spymaster. The spymaster sees which of the 25 cards belong to their team and gives a one-word clue plus a number. Teammates tap cards they think match. Civilians end your turn; the burned agent loses the game on the spot. First team to find all its contacts wins.

Play it at `/fieldwork/`. Old invite links to the site root redirect there.

## How online play works

The site is static (GitHub Pages) and uses peer-to-peer connections through [PeerJS](https://peerjs.com/):

- Opening the site creates a table with a random code in the URL. Click **Copy invite link** and send it to your players.
- Both games work the same way. The first browser at a table (or room) hosts the game. If the host closes their tab, another player takes over automatically with the game intact.
- The host's browser also saves the board, so a host who reloads picks up where they left off.

Limits: connections go through PeerJS's free public signalling server and need WebRTC. A few strict corporate or school networks block that; if someone can't connect, try a phone hotspot. The spymaster key is hidden by the interface only, so it works on trust.

## Files

- `hub.html`, `fieldwork.html`, `rhymebot.html` are the page sources. `fieldwork.html` is also published as a Claude artifact, where it uses Claude's shared database instead of PeerJS.
- `index.html`, `fieldwork/index.html`, `rhymebot/index.html` are generated for GitHub Pages. After editing a source, run `python3 build.py`.
