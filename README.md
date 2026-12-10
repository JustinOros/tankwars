# tankwars-game

## Click to Play! https://justinoros.github.io/tankwars-game

Online multiplayer, in-browser version of the Python game-tankwars. Co-op against waves of AI tanks, up to 8 players, no install and no server.

## Play

1. Open the page and enter a name and color.
2. PLAY creates a lobby with a 4 letter code. Share the code or the invite link.
3. Friends press JOIN and type the code, or open the invite link.
4. The host presses START.

Players spawn together in a tight cluster. Wave N has N x 5 enemy tanks, plus 40% more for each extra player. Clearing a wave restores everyone's life.

## Death and respawn

When your tank is destroyed a 10 second countdown runs. When it ends, press any key or button to respawn next to a living teammate. If everyone is down, the first player to respawn restarts the wave.

## Controls

| Input | Action |
| --- | --- |
| W / S / A / D | Move and strafe |
| Mouse | Turn and aim |
| Shift | Sprint |
| Space or left click | Fire (1.5 second reload) |
| V | Hide or show your tank |
| M | Mute |

Xbox gamepad: left stick moves, right stick aims, A, LB, RB or RT fires, LT or L3 sprints. Touch: left side joystick, drag the right side to aim, FIRE and RUN buttons.

## Hosting

It is a static site. Push it to GitHub Pages (HTTPS is required for multiplayer) and keep `index.html`, the `.mp3` files and the `.glb` model files together.

To try it locally:

```
python3 -m http.server 8000
```

## Networking

Players connect peer to peer with PeerJS (WebRTC). The host's browser runs the enemy AI, shells and scoring and sends snapshots 20 times a second. Strict networks can block direct connections, so try another network or a phone hotspot. The host should keep the game tab in the foreground, since browsers pause background tabs.

## Credits

- Player model: "Anon | Tron: Evolution" from Sketchfab, used under its free standard license.
- Disc model: "tron disk" (https://sketchfab.com/3d-models/tron-disk-01775a4113c745d29bf284c9bf166215) by Medeixo (https://sketchfab.com/medeixo) is licensed under Creative Commons Attribution (http://creativecommons.org/licenses/by/4.0/).
