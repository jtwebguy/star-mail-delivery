# Star Mail Delivery

A blocky, pixel-textured third-person stagecoach game set in California's Gold Country in 1852, built with Three.js in a single HTML file.

Drive the U.S. Mail coach between 25 real Mother Lode camps, from Sacramento and Coloma to Downieville, Sierra City and Sonora. Carry letters, newspapers, parcels, registered mail and gold dust, and ride shotgun against road agents, wolf packs and grizzlies with a Colt revolver and a double-barrel coach gun.

## Play

Open `index.html` in a browser (it loads Three.js r128 from cdnjs), or turn on GitHub Pages for this repo (Settings → Pages → deploy from the `main` branch).

## Controls

The coach drives itself: pick a destination and it follows the roads there.

| Action | Keys |
| --- | --- |
| Set course (pick a town or outlaw sighting on the map) | N / click the minimap |
| Wanted posters | B |
| Talk to someone nearby | T |
| Head for the next delivery | Enter |
| Hold / move on | X |
| Brake | S |
| Whip the team | Shift |
| Turn the view (middle = behind the coach) | Move the mouse |
| Lock / free the view | C |
| Steer yourself (cancels the course) | W A D |
| Fire (guns aim themselves at the nearest threat) | Click |
| Switch target | Tab |
| Revolver / shotgun / dynamite | 1 / 2 / 3 / Q |
| Reload | R |
| Post office | E |
| At a washed-out bridge: repair / ford | F / H |
| Zoom | Mouse wheel |
| Music / pause | M / P |
| Show / hide the controls panel | K |

Touch controls appear on phones and tablets (GO sets or holds the course; LEFT/RIGHT turn the view while en route).

## Features

- Tutorial: a short guided first run (post office, taking mail, setting off, looking around, shooting, the map, the bars). Skippable, and replayable from the title screen
- Townsfolk and travelers: about 110 people walk the towns and roads (miners, prospectors with mules, shopkeepers, teachers, preachers, surveyors...). Pull up and talk: ask for news (live rumors about washed-out bridges, outlaw sightings, rockslides, wolves and business), directions with road miles and a set-course button, local lore and Gold Rush history, or a one-time favor such as a paid letter to deliver, spare cartridges or a gold tip
- Wanted outlaws: 30 outlaws with pixel-art posters, bounties from $200 to $3,000 and gangs of 2 to 9, five more opening at each driver rank. Their hideouts are spread across the whole map, from the river valley to the high Sierra, many far from towns and roads. As your rank grows their sightings appear on the map; click one and the coach drives the roads and up a forest trail to the hideout, where the outlaw and gang ride out. The toughest hide over 20 miles cross-country. Down the outlaw to capture them and collect the bounty: their poster flashes up like an achievement. The outlaws come in six tiers that open with your driver rank: Petty Thieves, Road Agents, Gunslingers, Desperadoes, Notorious and Most Wanted. Catch all five in a tier for a bonus of a quarter of their bounties. The WANTED tab beside the map shows every poster by tier, grayed out until captured
- Autopilot: the coach plans the shortest road route to the town you choose (from off-road it first heads cross-country to the nearest road, avoiding the river and steep climbs), steers around logs, rocks and barricades, and stops on arrival. If a fallen log or rockslide leaves no way around, it stops short, locks the crosshair onto the obstacle so you can shoot the log or blast the rocks, or offers to find another road. At a washed-out bridge it stops and asks whether to repair it for pay or ford the creek; after a repair it backs up in line with the bridge and drives straight across
- Camera: moving the mouse swings the view around the coach (cursor in the middle = behind it, at the edges = all the way round; up and down raise and lower it). The camera moves in when a building is in the way
- Controls panel: on desktop a see-through list of keys sits on the right side under the map (K hides or shows it)
- Auto-aim: your guns lock onto the nearest enemy in range (or, when it's safe, a fallen log or rockslide nearby); just click to fire, Tab to switch target
- Wide terrain map (about 6,100 × 8,100 units) with towns placed from real latitude and longitude, long winding roads, the Sacramento River and Sierra snowfields
- Road hazards: deadfall logs across the road (some hide a robber ambush), rockslides in the mountains, and creek bridges, some washed out so you must ford the creek. Bridges wash out again over time: repaired ones after 2-5 game days, intact ones every so often (never more than 14 out at once, and never one you're about to cross)
- Pixel textures: grass across the valleys and hills, dirt on the roads, town streets and creek banks, stone on cliffs, boulders and rockslides, and speckled leaves on the pines and oaks
- Sporadic split-rail fences and treelines along the roads
- Shoot fallen logs apart to clear the road, and stop at a washed-out bridge to repair it: pay $15 for lumber and the county pays you for the work
- Escort jobs worth big money: bank money, iron safes (take 2 sacks) and prisoners. Each brings 2 armed deputies (up to 4) who ride beside the coach, shoot at threats (they're poor marksmen, so don't count on them) and stop robbers from looting while they live. The coach runs 10% slower while escorting, and road agents come hunting in bigger gangs: up to 15 riders with 4 deputies aboard, arriving in two waves
- Dynamite: start with 5 sticks (carry up to 5, $25 each at any post office). Throw it at the crosshair; it bursts on contact or after a short fuse, killing nearby enemies and blasting fallen logs and rockslides off the road. Too close and it hurts your own coach. The post office shows how many you carry
- Speech bubbles: the driver, your shotgun guard, deputies, road agents and prisoners react to raids, kills, hazards, deliveries, hideouts, captures, off-road stretches and nightfall, and chat on quiet stretches: over 50 short exchanges, including knock-knock jokes and tall tales, without repeats for a while
- One attacking group at a time (robbers, a wolf pack or a bear), with a 20-second breather after each fight
- Mail jobs with deadlines and pay, a wanted-poster bounty, gold nuggets near mine headframes
- Fatigue: the crew and team tire with distance (faster off-road, uphill, at night or when whipping). A tired team runs slower and your shots spread and sway. Stop to rest, or pay the livery or a fresh relay team at any post office
- Off-road travel is much slower than staying on the road
- Smooth full-resolution rendering with anti-aliasing (pixel-art textures stay crisp)
- Day/night cycle, coach lantern, chiptune music and synthesized sound effects
- Driver ranks by deliveries: Greenhorn, Mail Rider (6), Jehu (16), Whip (32), Star Route Driver (55), Legend of the Lode (90)
- Coach progression: start with a 2-horse mud wagon. Each driver rank unlocks a better coach to buy at any post office:

  | Coach | Horses | Cruise / whip speed | Mail sacks | HP | Unlock |
  | --- | --- | --- | --- | --- | --- |
  | Mud wagon | 2 | 20 / 29 | 5 | 80 | Start |
  | Celerity wagon | 4 | 24 / 34 | 6 | 100 | Mail Rider rank + $400 |
  | Concord coach | 6 | 28 / 40 | 8 | 140 | Jehu rank + $1,000 |
  | Treasure coach (iron-plated) | 6 | 30 / 43 | 10 | 180 | Whip rank + $2,000 |

- Investments: buy a stake in each town's business (a sawmill in Coloma, a quartz mill in Grass Valley, a saloon in Sonora...). Up to 3 stakes per town; each earns money every game day, which waits in that town (up to 2 days' worth) and is collected when you arrive
- Hired escorts: pay $60 at any post office for an escort rider, up to 4 at once. They ride beside the coach, take wild shots at threats and keep robbers from looting, and stay with you between deliveries until shot down or the coach is wrecked. Unlike escort-job deputies they don't slow the coach or draw bigger gangs
- Store: ammunition, wheelwright repairs, livery rest, fresh relay teams and oats
- Progress saved in the browser whenever you switch tabs, apps or windows, close the page, or every 30 seconds while driving. Continue picks up where you left off: the coach's spot on the map, its damage, the mail and escorts aboard, and the course you'd set
