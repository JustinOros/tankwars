# tankwars

## Click to Play! https://justinoros.github.io/tankwars

Online multiplayer, in-browser version of the Python game-tankwars. Co-op against waves of AI enemies, up to 8 players, no install and no server.

## Play

1. Open the page and enter a name and color.
2. PLAY creates a lobby with a 4 letter code. Share the code or the invite link.
3. Friends press JOIN and type the code, or open the invite link.
4. The host presses START.

Players spawn together in a tight cluster. Wave N has N x 5 enemies, plus 40% more for each extra player. Clearing a wave restores everyone's life.

## Ways to fight

- Tank: fire shells, collect power-ups, and ride along as a gunner on a teammate's tank.
- On foot: run, jump, crouch, block, throw your disc, and use emotes.
- Light-cycle: faster than a tank, trails a light wall behind you, and can jump and wheelie while moving.

## Death and respawn

When you are destroyed a 10 second countdown runs. When it ends, press any key or button to respawn next to a living teammate. If everyone is down, the first player to respawn restarts the wave.

While dead you can also:

- Self-revive for 50,000 points and get 10 seconds where enemies cannot see or attack you.
- Spend points in the Perk Shop on perks that apply when you respawn.
- Spectate a teammate.

## Controls

| Input | Action |
| --- | --- |
| W / S / A / D | Move and strafe |
| Mouse | Turn and aim |
| Shift | Sprint |
| Space or left click | Fire (1.5 second reload) or throw the disc on foot |
| Space | Jump on foot, jump or hold to wheelie on the light-cycle |
| C or Ctrl | Crouch on foot |
| Right click | Flare |
| E | EMP (tank only, 1 per wave): freezes every enemy for 30 seconds |
| F | Get out of the tank and go on foot |
| Q | Summon the light-cycle |
| B (hold) or R (hold) | Open the emote wheel on foot |
| R (tap) | Replay your last emote |
| H | Horn |
| U | Open the Perk Shop while dead |
| Tab | Player roster |
| F5 | Switch the light-cycle view |
| F7 / F8 / F9 | Music back, play or pause, skip |
| M | Mute |

Emotes only work on foot. Jumping or crouching during an emote makes you immune to enemy fire.

## Controller

Every menu, the death screen and the Perk Shop work with a controller alone.

| Input | Action |
| --- | --- |
| Left stick | Move |
| Right stick | Aim |
| RT | Fire or throw the disc |
| A | Fire in a vehicle, jump on foot |
| LT | Block on foot, grenade as a gunner |
| LB or L3 | Sprint |
| B | Crouch on foot, flare |
| D-pad left | EMP |
| X | Go on foot |
| Y | Summon the light-cycle |
| D-pad down (hold) | Open the emote wheel, aim with the right stick, release to play |
| D-pad up | Replay your last emote |
| R3 | Horn |
| View | Player roster |
| Menu | Pause |

Touch: left side joystick, drag the right side to aim, FIRE and RUN buttons.

## Hosting

It is a static site. Push it to GitHub Pages (HTTPS is required for multiplayer) and keep `index.html`, the `.mp3` files and the `.glb` model files together.

To try it locally:

```
python3 -m http.server 8000
```

## Networking

Players connect peer to peer with PeerJS (WebRTC). The host's browser runs the enemy AI, shells and scoring and sends snapshots 30 times a second. Strict networks can block direct connections, so try another network or a phone hotspot. The host should keep the game tab in the foreground, since browsers pause background tabs.

## Credits

- Player model: "Anon | Tron: Evolution" from Sketchfab, used under its free standard license.
- Disc model: "tron disk" (https://sketchfab.com/3d-models/tron-disk-01775a4113c745d29bf284c9bf166215) by Medeixo (https://sketchfab.com/medeixo) is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
