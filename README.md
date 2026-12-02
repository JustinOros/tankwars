# tankwars-game

## Click to Play! https://justinoros.github.io/tankwars

Online multiplayer, in-browser version of the Python game-tankwars. Co-op against waves of AI tanks, up to 8 players, no install and no server.

## Play

1. Open the page and enter a name and color.
2. PLAY creates a lobby with a 4 letter code. Share the code or the invite link. In the lobby each player is listed in their color with a disc icon, and anyone can pick a different unused color until the host presses START.
3. Friends press JOIN and type the code, or open the invite link.
4. The host presses START.

Players spawn together in a tight cluster. Wave N has N x 5 enemy tanks, plus 40% more for each extra player. Clearing a wave restores everyone's life.

## Enemies, pickups and cover

Enemy types: grunts, fast scouts, heavy tanks (3 hits), long range artillery, small fast patrol drones that fire machine gun bursts from the air (one on wave 1, two on wave 2, and so on, one hit kills them), slow flying gunships (one on wave 1, two on wave 2, and so on) that take several hits and shoot back, and a boss every 5th wave. Destroyed enemies sometimes drop pickups: health, rapid fire, triple shot, a shield that absorbs 100 damage and then breaks, and nitrous (doubles your turbo speed, with 15 seconds of fuel that only burns while you hold turbo), and heat sync (your next 20 tank shells curve toward any enemy within 20 feet of the shell). Rapid fire, triple shot and heat sync each last 20 shots, so they run out by firing and not by time. Rocks and pillars block shells and tanks. At 25 percent health or lower your radar is damaged and shows only static until you pick up a health drop. Bosses carry radar jammers: while you are within 150 feet of a boss your radar is jammed until you kill it or get away. About every 60 seconds a boss lobs 3 rockets in an arc toward the nearest player within 80 feet. They are not accurate, and red rings show where they will land, so keep moving: a rocket does 25 damage to a tank and kills a player on foot or on a light cycle. Kill enemies quickly in a row to build a combo score multiplier, and the top gunner of each wave is shown when it is cleared.

## Ramps and hills

Yellow wedge ramps launch the light cycle into the air (the light wall pauses while you are off the ground). Purple stepped hills are gentle enough for a player on foot to walk up, which gives a high spot to throw the disc from and cover from ground tank fire. The light cycle also gets a smaller hop off the top of a purple hill, lower and shorter than a ramp jump. Tanks and enemies cannot climb either one.

## Difficulty

More players means a harder game. Each wave has 40 percent more enemies per extra player and boss health grows with the player count. With 3 or more players, heavy tanks and artillery show up one wave sooner and enemies fire 10 percent faster for each player beyond two. With 4 or more players, heavy tanks take one extra hit and every wave has one extra flying gunship. A solo game is unchanged.

## Death and respawn

When your tank is destroyed a 10 second countdown runs. When it ends, press any key or button to respawn next to a living teammate. If everyone is down, the first player to respawn restarts the wave.

## Controls

| Input | Action |
| --- | --- |
| W / S / A / D | Move and strafe |
| Mouse | Turn and aim |
| Shift | Sprint |
| Space or left click | Fire (1.5 second reload). On foot, Space jumps and left click throws the disc |
| C or Ctrl | Crouch while on foot (half speed, smaller target) |
| Right click | In a tank: fire a radar jamming flare (B on a gamepad) |
| V | Hide or show your tank |
| B | Toggle glow effects |
| M | Mute |
| F | Leave or enter a tank (X on a gamepad) |
| Q | Light cycle while on foot (Y on a gamepad, BIKE button on touch) |
| F5 | Switch the light cycle between third person (default) and first person (Down on the D-pad) |

Xbox gamepad, in a tank: left stick moves, right stick aims, A, LB, RB or RT fires, LT or L3 sprints, START pauses. On foot: A jumps, B crouches, RT throws the disc, LT raises the disc shield, X enters or leaves the tank, Y is the light cycle. Touch: left side joystick, drag the right side to aim, FIRE and RUN buttons. When you are the only active player (spectators do not count) and you are the host, the pause screen and settings freeze the whole game, enemies included.

## Light cycle

Radar jamming flares: in a tank, right click (B on a gamepad) to shoot a canister straight up. It pops high above you and rains burning flares for about 10 seconds. While you or a teammate are inside the circle, enemies cannot target you unless they are within about 40 feet. You get 3 flares per wave, refilled when the next wave starts. The HUD shows how many are left. You cannot fire another flare until your current one has expired, so none get wasted.

A man on foot can press Q (Y on a gamepad, the BIKE button on touch) to ride a light cycle. Calling it plays a short animation: the man pulls a glowing stick from his back, tosses it ahead, leaps after it and it unfolds into the cycle. You can drive after about 1 second. Getting off plays the reverse: the cycle collapses back into the stick and the man hops off and catches it. In the air on the light cycle you fly over the block obstacles and can land and drive across their tops. It runs a quarter faster than a tank on turbo. There is no time limit and no cooldown: park it with Q or F whenever you like and call it again right away. It is only lost for the rest of the wave when an enemy destroys it. It fires no bullets. It always lays a glowing light wall behind it that lasts 6 seconds. Grunts, scouts and artillery tanks die on contact, heavy and boss tanks take heavy damage, flyers are unaffected, and enemy shells are blocked by the wall. Teammates pass through it. One enemy hit destroys the bike but not the man. The bike cannot pick up perks or board tanks.

## Settings

Music is synthesized in the browser and changes with the action: a steady synthwave track normally, a faster one while riding the light cycle, and a heavy one when a boss is on the field.

Hold TAB to see the player list with each player's ping in milliseconds, and a note if your connection is going through a relay.

The cog button in the corner opens Settings: music volume, sound effects volume, aim sensitivity, controller rumble (on or off) and crosshair color. They are saved in your browser.

## Hosting

It is a static site. Push it to GitHub Pages (HTTPS is required for multiplayer) and keep `index.html` and the `.mp3` files together.

To try it locally:

```
python3 -m http.server 8000
```

## Networking

Players connect peer to peer with PeerJS (WebRTC). The host's browser runs the enemy AI, shells and scoring and sends snapshots 20 times a second. Strict networks can block direct connections, so try another network or a phone hotspot. The host should keep the game tab in the foreground, since browsers pause background tabs.

On foot: press F (or X on a controller) to hop out of your tank. Your tank stays where you left it, faded. As a small runner you move at normal tank speed, see from a low camera, and throw a glowing disc with the fire button. The disc returns to you after it hits something or about a second after it misses. Hold right click (or LT on a controller) to raise the disc as a shield: it blocks normal enemy shots coming from the direction you are facing, but not boss shots or flyer shots. While blocking you move at half speed and cannot throw, and it only works while the disc is on your back. You die to a single hit, so walk back into your tank (or press F / X near it) to get back inside.

Gunner seat: up to 3 players can ride on one tank besides the driver (4 inside at most). While on foot, walk up to a teammate's tank and press F (or X) to ride along. You can't drive it, but you aim a fast machine gun in your own color from the roof. Press F or X again to jump out. If the driver is destroyed or leaves the tank, you are dropped next to it. Left click fires the machine gun and right click (LT on a gamepad) lobs a grenade in an arc. Aim at a ground enemy and the grenade lands on it, otherwise aim height sets the distance. Grenades are your player color with a fading trail, splash everything nearby (grunts, scouts, artillery and drones die, heavies, flyers and bosses take heavy damage), never hurt teammates, burst near flyers in the air, reload for 2 seconds, and each gunner gets 6 per wave.
