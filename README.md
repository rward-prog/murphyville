# Murphyville (Drop 1)

A classic top-down city builder. Starts in 1900.

## What is in this drop
- Style A art: finer pixel art on a 32-pixel tile, with houses, apartments, towers, shops with sign boards and factories that each look different
- Home screen with a street-sign title, and a new-city setup: city name, your first name as mayor (letters only, with a word filter), difficulty (starting money), start year (1900, 1950, 2000, 2050) and a map preview with Previous and Next buttons or a typed seed. Scenarios and Edit map are shown as coming soon
- 96 x 96 map from a seed (type a seed to share a map, or leave blank for random)
- Roads (avenues unlock 1920, bridges over water $40), zoning (homes, shops, factories), power lines (strict rules: empty zones and roads do not carry power), coal plant (gas plant unlocks 1940), water pumps, towers and pipes
- Taxes by zone type and a budget screen
- Traffic: every home sends trips to the nearest jobs and shops, roads fill up, cars move, jams slow growth. Layers: Power, Water, Traffic, Pollution, Land value
- A labeled DEMAND meter (Homes, Shops, Factories). Bars up mean the city wants more of that, bars down mean too many. Tap a bar for a plain-words explanation
- Pollution (factories, power plants, traffic), land value, demand bars (R, C, I)
- Little animations (factory and coal-plant smoke, blinking shop signs, lit windows, pump spray, water sparkle) and flashing icons: lightning bolt = no power, water drop = no water
- Pipes look like pipes and run underground: they are hidden under roads and buildings and only show in the open, or in the Water layer / when the Pipe tool is selected. The Water layer tints the area your pipes reach and marks zones that need water in red
- Cars and delivery trucks drive in lanes and slow down in jams, and little people walk the sidewalks. Citizens pop up speech bubbles about what is going on around them (no power, no water, traffic, smoke, taxes, or just silly Murphy jokes). Citizens also make requests in purple-edged bubbles (more power, water, parks, shops, jobs, homes, roads, lower taxes, cleaner air) that match what your city is missing. There are now well over a hundred different lines (shops and factories talk about what they sell and make, seasons, eras, science facts, jokes about Murphy), and bubbles pop up more often. Citizens also comment on pollution, taxes, traffic and how much fun there is to do, for good, okay and bad cases (the lines change with your tax rates, local air quality, traffic and nearby parks). Menu > Chatter turns the bubbles on or off
- More detailed buildings: houses with different colors, roofs, yards, fences, pools and driveways; shops with sign boards showing what they sell (bakery, pizza, pet shop, books, pharmacy and more); factories that make different things (toys, cars, cookies, soda, steel and more). The Query tool tells you what a building is
- Parks group: Park ($30), Playground ($80), Fountain plaza ($120) and Trees ($3). They raise land value nearby, trim pollution and cost a little upkeep each month
- Query tool, undo (12 steps), Murphy advisor messages with your Murphy photos built in (no network needed)
- Saves on the device every 30 seconds, plus Export / Import file

## Controls
- iPad: one finger uses the selected tool, two fingers pan and pinch to zoom. The Move tool pans with one finger.
- Computer: arrow keys or WASD move the map (hold Shift to go faster), left-drag uses the tool, wheel zooms, right-drag pans, Space pauses, M hides or shows the mini-map.
- Mini-map (top left): tap or drag on it to jump anywhere on the map.

## Put it online (no command line)
1. github.com > New repository > name it `murphyville` > Public or Private > Create.
2. Click "uploading an existing file", drag in `index.html` and `robots.txt` from this folder, then Commit.
3. vercel.com > Add New > Project > Import the `murphyville` repo > Deploy (no settings to change).
4. Your game is at `https://murphyville.vercel.app` (or the name Vercel gives you).

The page includes a "noindex" tag and robots.txt so search engines skip it.

## Not in this drop yet
Disasters, police/fire/schools/hospitals, buses/rail/subway, badges and challenges, the Gazette, leaderboards, public gallery, teacher view, Firebase backup of saves.
