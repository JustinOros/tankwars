# tankwars-game

## Click to Play! https://justinoros.github.io/tankwars-game

Online multiplayer, in-browser version of the Python game-tankwars. Co-op against waves of AI tanks, up to 8 players, no install and no server.

## Play

1. Open the page and enter a name and color.
2. PLAY creates a lobby with a 4 letter code. Share the code or the invite link.
3. Friends press JOIN and type the code, or open the invite link.
4. The host presses START.

Players spawn together in a tight cluster. Wave N has N x 5 enemy tanks, plus 40% more for each extra player. Clearing a wave restores everyone's life.

## Enemies, pickups and cover

Enemy types: grunts, fast scouts, heavy tanks (3 hits), long range artillery, slow flying gunships (one on wave 1, two on wave 2, and so on) that take several hits and shoot back, and a boss every 5th wave. Destroyed enemies sometimes drop pickups: health, rapid fire, triple shot, shield and nitrous (doubles your turbo speed for 15 seconds). Rocks and pillars block shells and tanks. Kill enemies quickly in a row to build a combo score multiplier, and the top gunner of each wave is shown when it is cleared.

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
| B | Toggle glow effects |
| M | Mute |

Xbox gamepad: left stick moves, right stick aims, A, LB, RB or RT fires, LT or L3 sprints, START pauses. Touch: left side joystick, drag the right side to aim, FIRE and RUN buttons.

## Settings

The cog button in the corner opens Settings: music volume, sound effects volume and aim sensitivity. They are saved in your browser.

## Hosting

It is a static site. Push it to GitHub Pages (HTTPS is required for multiplayer) and keep `index.html` and the `.mp3` files together.

To try it locally:

```
python3 -m http.server 8000
```

## Networking

Players connect peer to peer with PeerJS (WebRTC). The host's browser runs the enemy AI, shells and scoring and sends snapshots 20 times a second. Strict networks can block direct connections, so try another network or a phone hotspot. The host should keep the game tab in the foreground, since browsers pause background tabs.

On foot: press F (or X on a controller) to hop out of your tank. Your tank stays where you left it, faded. As a small runner you move at normal tank speed, see from a low camera, and throw a glowing disc with the fire button. The disc returns to you after it hits something or about a second after it misses. You die to a single hit, so walk back into your tank (or press F / X near it) to get back inside.

Gunner seat: any number of players can ride on one tank. While on foot, walk up to a teammate's tank and press F (or X) to ride along. You can't drive it, but you aim a fast machine gun in your own color from the roof. Press F or X again to jump out. If the driver is destroyed or leaves the tank, you are dropped next to it.
