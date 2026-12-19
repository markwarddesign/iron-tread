# Iron Tread

A top-down war campaign that runs in the browser. General Varkas and the Iron Crown army have invaded the Ridgeline valleys, and Operation Iron Tread has nine days to stop him.

**Play:** https://markwarddesign.github.io/iron-tread/

## Campaign

| # | Mission | Type |
|---|---|---|
| 1 | Beachhead | Tank: knock out the beach defenses, hop out to open the gate |
| 2 | Eyes on the Ridge | Sniper / stealth: take out three officers without raising the alarm |
| 3 | Cage Breakers | Rescue: free the prisoners and lead them to the helicopter |
| 4 | Kessel Bridge | Tank: destroy the anti-air guns across the river |
| 5 | Stop the Convoy | Convoy: don't let two supply trucks escape |
| 6 | Downed Pilot | Rescue: find Juno in the forest and survive the ambush |
| 7 | Overwatch | Defend: protect the squad from a sniper perch for 90 seconds |
| 8 | Iron Crown | Final: destroy the shield generators, then beat the Crown Breaker |

Each mission awards up to 3 stars (complete, bonus objective, no lives lost). **Skirmish** is an endless walled-in arena.

Pick **Recruit** (easier) or **Veteran** on the title screen, and type your own callsign.

## Controls

| | Keyboard & mouse | Touch |
|---|---|---|
| Move | WASD / arrow keys | Left thumb |
| Aim & shoot | Mouse + click (or Space to auto-aim) | Right thumb |
| Hop in / out of the tank | F | EXIT / ENTER button |
| Special | Right-click or G: mega shell (tank), grenade, or sniper scope | Red button |
| Swap rifle ↔ sniper | Q | SWAP button |
| Throw grenade (sniper missions) | T | Red button |
| Pause | Esc / P | ❚❚ button |

## Game Clubhouse

When the Clubhouse is reachable, the title screen shows your profile. Progress saves to it so it follows you to any device, and play and level events (`mission-<name>`, `arena`) are reported. It plays fine as a guest or offline.

## Running locally

It's a single `index.html` with no build step (the stencil font loads from Google Fonts):

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.
