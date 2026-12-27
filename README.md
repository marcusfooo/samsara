# [Play Samsara](https://marcusfooo.github.io/samsara/)

A cooperative fantasy arena for one to five players. Choose a Human, Beast or Elf, build a loadout in Waybell Tavern, then survive the arena. Each fifth wave brings the Bellkeeper.

**[Play in your browser](https://marcusfooo.github.io/samsara/) · [Browse race paths and spells](https://marcusfooo.github.io/samsara/Samsara-Catalogue.html) · [Credits](https://marcusfooo.github.io/samsara/licenses.txt)**

## Start a party

1. Open the game in a desktop browser with WebGL 2. Choose a name and character, then select **Host game → Create room**.
2. Share this page and the eight-character room code privately. Friends choose **Join as player**. Everyone should join before the first scout purchase or ready check.
3. Press **B** in the tavern. For a fast start, try **Passives → Witchlight** for 8 orbs, then add **Orbiting Embers**. These fire automatically while you move and aim.
4. Gather inside the glowing portal circle. Everyone presses **G**. Leave red crosshairs before artillery lands and sidestep sliding enemies.

Use WASD to move, click to capture the mouse, hold either mouse button to attack, and press Space to jump. Use Q E R F and 1 2 for purchased spells. Hold the assigned key for Storm Thread. Press C in the tavern to reveal the next wave for everyone. Esc releases the mouse and opens the menu.

## Playtest limits

GitHub Pages serves the game. The host's browser runs the match. Keep its tab open and active. [PeerJS](https://peerjs.com/client/faq) provides signaling and WebRTC connects players directly. Play with trusted friends. Peers may see one another's network addresses and the connection can fail on restricted networks. There is no dedicated relay. Solo play needs no room.

For a reconnect, use the same browser profile and site address. If the host left, the host must reopen the room first. A host restart returns the party to its last preparation checkpoint. Clearing browser storage removes that profile's saved seat. A wipe ends the run.

This repository contains the playable distribution. [Third-party notices and sound credits](licenses.txt) apply to their respective assets.
