# [Play Samsara](https://marcusfooo.github.io/samsara/)

A cooperative fantasy arena for one to five players. Choose a Human, Beast or Elf, build a loadout in Waybell Tavern, then survive the arena. Each fifth wave brings the Bellkeeper. On every tenth wave the bell calls a Fairy King, Ice Elf, Poisoned Mushroom or Troot.

**[Play in your browser](https://marcusfooo.github.io/samsara/) · [Browse race paths and spells](https://marcusfooo.github.io/samsara/Samsara-Catalogue.html) · [Credits](https://marcusfooo.github.io/samsara/licenses.txt)**

## Start a party

1. Open the game in a desktop browser with WebGL 2. Choose a name and character, then select **Host game → Create room**.
2. Share this page and the eight-character room code privately. Friends choose **Join as player**. Everyone should join before the first scout purchase or ready check.
3. Press **B** in the tavern. For a fast start, try **Passives → Witchlight** for 8 orbs, then add **Orbiting Embers**. These fire automatically while you move and aim.
4. Gather inside the glowing portal circle. Everyone presses **G**. Leave red crosshairs before artillery lands and sidestep sliding enemies.

Use WASD to move, click to capture the mouse, hold either mouse button to attack, and press Space to jump. Use Q E R F and 1 2 for purchased spells. Hold the assigned key for Storm Thread. Press C in the tavern to reveal the next wave for everyone. Esc releases the mouse and opens the menu.

## Read the pack

The five creature shapes can each roll ten fighting styles. A full group of ten includes one of each. The scout scroll lists the mix before you enter.

| Enemy | What to watch for | Counter |
| --- | --- | --- |
| Chaser | A direct pursuit ending with a lunge, bolt or poison cone | Keep moving across its aim. |
| Jumper | A fixed orange landing circle | Run out before it lands. |
| Slider | A broad lane across the ground | Sidestep or jump over the slide. |
| Skirmisher | A shooter backing away between shots | Cut off its retreat. |
| Turret | A square on the radar and artillery crosshairs | Leave the mark and close on the gun. |
| Flanker | Twin hooks circling toward your side | Wait for the lunge, then cross its lane. |
| Sniper | A long scope and a narrow firing line | Step across the line before the shot. |
| Scatter | Five rays spreading outward | Back up and weave between the darts. |
| Sentinel | A shield followed by two slam cones | Attack as its guard drops. |
| Bomber | A lit keg and a growing ring | Escape the blast and strike during recovery. |

Flank **Evasion** to bypass dodge, or **Plate** for full knockback. **Bone** speeds up below half health. Hit a casting **Ward** with a weapon for 20% extra damage.

## Playtest limits

GitHub Pages serves the game. The host's browser runs the match. Keep its tab open and active. [PeerJS](https://peerjs.com/client/faq) provides signaling and WebRTC connects players directly. Play with trusted friends. Peers may see one another's network addresses and the connection can fail on restricted networks. There is no dedicated relay. Solo play needs no room.

For a reconnect, use the same browser profile and site address. If the host left, the host must reopen the room first. A host restart returns the party to its last preparation checkpoint. Clearing browser storage removes that profile's saved seat. A wipe ends the run.

This repository contains the playable distribution. [Third-party notices and sound credits](licenses.txt) apply to their respective assets.
