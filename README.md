# [Play Samsara](https://marcusfooo.github.io/samsara/)

A cooperative fantasy arena for one to five players. Choose a Human, Beast, Elf or Undead hero, build a loadout in Waybell Tavern, then survive the arena. Each fifth wave brings the Bellkeeper. On every tenth wave the bell calls a Fairy King, Ice Elf, Poisoned Mushroom or Troot.

**[Play in your browser](https://marcusfooo.github.io/samsara/) · [Watch the trailer](https://marcusfooo.github.io/samsara/Samsara-Trailer.mp4) · [Tavern Upgrades](https://marcusfooo.github.io/samsara/Samsara-Catalogue.html#tavern) · [Waves and bosses](https://marcusfooo.github.io/samsara/Samsara-Catalogue.html#waves) · [Credits](https://marcusfooo.github.io/samsara/licenses.txt)**

## Start a party

1. Open the game in a desktop browser with WebGL 2. Choose a name and character, then select **Host game**. Choose difficulty, optional weather and friendly fire before creating a room. Friendly fire starts off. Enabling it lets direct attacks deal 35% base damage to allies.
2. Share this page and the eight-character room code privately. Friends choose **Join as player**. Everyone should join before the first scout purchase or ready check.
3. Press **B** in the tavern. For a fast start, try **Tikka → Automatic → Witchlight** for 8 orbs, then add **Orbiting Embers**. These fire automatically while you move and aim.
4. Gather inside the glowing portal circle. Everyone presses **G**. Leave red crosshairs before artillery lands and sidestep sliding enemies.

Use **WASD** to move and click to capture the mouse. Hold either mouse button to attack. Press **Space** up to three times to jump. Flying heroes ascend with **Space** and descend with **Ctrl**. Use **1–6** for purchased spells, **Z/X** for ultimates, **F** to pick up loot and hold **Tab** for party status. Aim your spells manually. Hold Storm Thread to channel. **Esc** releases the mouse and opens the menu.

Talk to merchants with **E** or choose them from **B**. Press **C** and buy Kestrel’s 8-orb scroll once to show the next wave to everyone. Visit Elderwick at levels 3, 6 and 10 to evolve. Changing forms refunds every rank of an incompatible purchase.

## Beat the clock

The party has **3 minutes** for regular waves and **5 minutes** for bosses. Every 5 seconds in overtime, Karma takes 1%, 2%, 4%, 8% and then twice as much again from each survivor’s maximum HP. Clear the pack to stop it. Allies return on wave clear. A full wipe ends the run.

A day passes in **96 seconds**. Orlo’s Solar Giant grows toward noon and Lunar Giant peaks at midnight. At rank 5 each peaks at +60% spell power and +30% body size. At night, mana recovers 20% faster. Weather can heal, restore mana or slow you. In a sandstorm, run to the central shelter.

## Choose your targets

| Wave | Priority |
| --- | --- |
| Army | Get past the front line to silence the artillery. |
| Swarm | Keep moving and thin the crowd with area attacks. |
| Megaunit | Separate the oversized sentinel from its escorts. |
| Mirror | Focus down hostile copies of the party and their spells. |
| Egg | Break the glowing shells before their countdowns end. |
| Boss | Jump over the shock ring, evade the slam and strike during recovery. |

**Wave 30** is the last regular milestone. From wave 31 onward, even the supporting enemies become crowned minibosses. Endless play rotates between Frenzy, Fortress and Horde every five waves. The run continues until a full wipe.

## Read the pack

The five creature shapes can each roll ten fighting styles. A full Army squad of ten includes one of each. The scout scroll lists the mix before you enter. Enemy spellcasting starts on wave 3. Watch for Rush lanes and Fire Breath cones. Starting on wave 8, interrupt summoners before their sigils close. Enemy summons give no loot. You can adjust shake, particle density, music and effects independently in Settings.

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
