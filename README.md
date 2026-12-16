# Murphyville (Drop 1)

A classic top-down city builder. Starts in 1900.

## What is in this drop
- 96 x 96 map from a seed (type a seed to share a map, or leave blank for random)
- Roads (avenues unlock 1920, bridges over water $40), zoning (homes, shops, factories), power lines, coal plant (gas plant unlocks 1940), water pumps, towers and pipes
- Taxes by zone type and a budget screen
- Traffic: every home sends trips to the nearest jobs and shops, roads fill up, cars move, jams slow growth. Layers: Power, Water, Traffic, Pollution, Land value
- Pollution (factories, power plants, traffic), land value, demand bars (R, C, I)
- Query tool, undo (12 steps), Murphy advisor messages with your Murphy photos built in (no network needed)
- Saves on the device every 30 seconds, plus Export / Import file

## Controls
- iPad: one finger uses the selected tool, two fingers pan and pinch to zoom. The Move tool pans with one finger.
- Computer: left-drag uses the tool, wheel zooms, right-drag or Shift-drag pans, Space pauses.

## Put it online (no command line)
1. github.com > New repository > name it `murphyville` > Public or Private > Create.
2. Click "uploading an existing file", drag in `index.html` and `robots.txt` from this folder, then Commit.
3. vercel.com > Add New > Project > Import the `murphyville` repo > Deploy (no settings to change).
4. Your game is at `https://murphyville.vercel.app` (or the name Vercel gives you).

The page includes a "noindex" tag and robots.txt so search engines skip it.

## Not in this drop yet
Disasters, police/fire/schools/hospitals, buses/rail/subway, badges and challenges, the Gazette, leaderboards, public gallery, teacher view, Firebase backup of saves.
