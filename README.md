# Murphyville (Drop 1)

A classic top-down city builder. Starts in 1900.

## What is in this drop
- Style A art: finer pixel art on a 32-pixel tile, with houses, apartments, towers, shops with sign boards and factories that each look different
- Home screen with a street-sign title, and a new-city setup: city name, your first name as mayor (letters only, with a word filter), difficulty (starting money), start year (1900, 1950, 2000, 2050) and a map preview with Previous and Next buttons or a typed seed. Scenarios and Edit map are shown as coming soon
- Services (Drop 2B): Police, Fire, Hospital (1910), School and Library (1910). Each covers an area around it and needs power. Crime depends on land value and density and is cut by police and schools. Fires start (when Disasters is On), spread to neighbors, and fire stations put them out. Budget screen has funding sliders for police, fire, hospitals and schools. New layers: Crime, Fire safety, Health, Education, and a clearer green-to-purple Pollution layer, and a Land value layer with six color bands, numbers on the tiles when you zoom in, and a Query tool that says what raises or lowers a spot. Menu > Start a fire lets you test fire protection
- Query tool on an empty zone now says why it is not growing (no road, no power, no water, no road path to a built shop or factory, low demand, low land value). New Road links layer shows which zones can reach jobs by road
- Fixed: streets with avenue sections, bridges or jammed roads no longer look cut off from shops and factories
- Transit (Drop 2C): Bus stop and Bus route tools (from 1910): build stops on roads, then tap stops in order to plan a route; buses run it. Bike lanes and toll booths on roads. Budget screen: toll price slider, a carpool program switch, riders and money, and a list of routes you can remove. A Transit layer shows routes, stop walking range, bike lanes and tolls. Buses and cyclists take cars off the road
- Cut-off streets: if homes say they have road access but no road path to a job, Query now finds the gap, flashes a red GAP marker on the map and offers a Connect these roads button
- Money is tighter: services and power plants cost real money every month, city hall costs grow with population, and the Budget screen shows every dollar in and out by category. Murphy warns you about deficits. (In a 4,000-person test town: no services spent about half of income, a typical set of services about 85%, and over-building services lost money.)
- Police cars patrol from each police station (they favor high-crime streets and sometimes flash their lights). Each fire station has a fire truck that waits, takes practice drives, and races to fires with flashing lights and sprays water until the fire is out. A fire now burns at least two months unless a truck is on scene
- Bus route lines are hidden by default: they show in the Traffic and Transit layers, and while you plan a route
- Buses follow the road lane with smooth turns at corners, and route planning only lets you pick stops that are connected by road (the pink preview follows the real roads)
- Power and water are scarce: demand is about 2.5x higher and grows with the years (more gadgets and air conditioning). A 4,700-person town in 1950 needs about 3 coal plants. The top bar shows how much is USED (for example 93% used), turning yellow at 85% and red at 100%, and Murphy warns you before you run out
- Power and water buildings wear out: after 25 years (power) or 30 years (water) they lose output, down to 50% or 60%. Use Query on one to rebuild it for half its build cost
- Factories no longer need a minimum land value to be built or to grow (they like cheap land). Homes and shops still do
- Simple map layer (Layers > Simple map): just flat colored squares for roads, homes, shops, factories, plants, services and parks. Pale = empty zone, darker = bigger buildings. No cars, people, bubbles or pipes
- Budget screen is live: moving a tax or funding slider updates every number right away, shows the change in green or red, shows what you were saving before, and explains how the tax change affects demand
- May 1980: a big birthday party for Mr. Ward (popup with Murphy, confetti, rainbow banner, balloons, birthday chatter, and a $1,980 gift from the citizens). It happens once per city
- Money rebalanced after testing cities of 650 to 26,000 people in four eras: small towns keep about 35-45% of income, mid-size cities about 25-35%, very large cities about 5-10%. Service salaries grow with city size. Taxes bring in more per person and per job, and plants, pumps and services cost less to run
- Budget advisor (top of the Budget screen): checks your numbers and gives one-tap fixes: raise the tax with the strongest demand, trim funding for services that already cover the city, shut down surplus power or water, remove empty bus routes, turn off the carpool program, borrow just enough to get out of debt or to afford a needed power plant. A balanced plan button applies a mix for you, and another puts your settings back
- Bank: borrow $5,000 or $10,000 at a time (6% a year interest, up to $10,000 plus $5 per resident), repay any time. You cannot build while in debt, but you can always bulldoze
- The cash display in the top bar now shows how much the city makes or loses each month (green plus or red minus)
- Carpool program now costs about $0.05 per resident a month (at least $30) instead of a flat $150
- Gold statues: a golden statue (2x2, no cost) is a birthday gift. Find it in the PARKS group, place it anywhere; it raises land value within about 6 tiles. Demolishing it gives it back so you can move it. Mr. Ward's statue holds a flask; a mayor's statue holds a star
- Birthdays: May 13, 1980 is Mr. Ward's party in every city (statue and $1,980). On the new-city screen a player can optionally enter their own birthday (month and day only, saved only on this device). The city throws them a party in that month 5 years after the start and every 10 years after that ($1,000 each); the first party also gives a gold statue of the mayor
- City Hall (Drop 2D): new top-bar button and approval face. Tabs: Approval (what people think, with bars, history and what would help most), Ordinances (15 laws the council can pass or repeal any time, each with an effect and a monthly cost), Advisors (Finance, Safety, Transport and Environment advisors with Show me buttons that fly to the worst spots and one-tap laws), Newspaper (the latest Gazette and older editions)
- Approval rating comes from taxes, crime, pollution, traffic, services, jobs, power and water, the budget, parks, statues and ordinances. It nudges demand (happy people move in faster). Below 25% for a year triggers a recall vote (soft: if lost, taxes and funding reset, ordinances are repealed and a $2,000 fine is charged, but you stay mayor). Above 80% for two years earns a $1,500 re-election bonus
- Petitions: every year or two a group asks the council to pass an ordinance. Accept it for a short approval boost, or decline and they grumble for a while
- The Murphyville Gazette arrives every January with a headline and stories based on what really happened in your city, plus a Murphy advice column. The last 12 editions are kept in City Hall
- 96 x 96 map from a seed (type a seed to share a map, or leave blank for random)
- Roads (avenues unlock 1920, bridges over water $40), zoning (homes, shops, factories), power lines (strict rules: empty zones and roads do not carry power), coal plant (gas plant unlocks 1940), water pumps, towers and pipes
- Taxes by zone type and a budget screen
- Traffic: every home sends trips to the nearest jobs and shops, roads fill up, cars move, jams slow growth. Layers: Power, Water, Traffic, Pollution, Land value
- A labeled DEMAND meter (Homes, Shops, Factories). Bars up mean the city wants more of that, bars down mean too many. Tap a bar for a plain-words explanation
- Pollution (factories, power plants, traffic), land value, demand bars (R, C, I)
- Little animations (factory and coal-plant smoke, blinking shop signs, lit windows, pump spray, water sparkle) and flashing icons: lightning bolt = no power, water drop = no water
- Pipes look like pipes and run underground: they are hidden under roads and buildings and only show in the open, or in the Water layer / when the Pipe tool is selected. The Water layer tints the area your pipes reach and marks zones that need water in red
- Cars and delivery trucks drive in lanes and slow down in jams, and little people walk the sidewalks. Citizens pop up speech bubbles about what is going on around them (no power, no water, traffic, smoke, taxes, or just silly Murphy jokes). Citizens also make requests in purple-edged bubbles (more power, water, parks, shops, jobs, homes, roads, lower taxes, cleaner air) that match what your city is missing. There are now well over a hundred different lines (shops and factories talk about what they sell and make, seasons, eras, science facts, jokes about Murphy), and bubbles pop up more often. Citizens also comment on pollution, taxes, traffic and how much fun there is to do, for good, okay and bad cases (the lines change with your tax rates, local air quality, traffic and nearby parks). Menu > Speech bubbles slider sets how many bubbles you see, from Off through Few, Normal and Lots to Tons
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
