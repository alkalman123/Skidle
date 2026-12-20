# Skidle

The daily ski map game. Every day you get the run maps of 5 of North America's 50 best-known ski resorts, drawn north up with green, blue and black runs, and you pick each resort from 4 choices. Hints (20 points each) give a written clue about the resort, its state, its run stats or its lifts.

Play: https://alkalman123.github.io/Skidle/

## How it works

- `index.html` is the whole game: daily schedule, choices, hints, sharing, streaks and stats, and practice mode. Progress is saved in each player's browser.
- `resorts.json` lists the 50 resorts with their location, mapped run and lift counts, vertical, and the nearby resorts used as wrong choices.
- `maps/` holds one encoded run and lift map per resort.
- Everyone gets the same 5 resorts on the same local date. The schedule is built in order from day 1 (Dec 19, 2026). Each resort comes back about every 10 days, never sooner than 4 days, and no set of 5 ever repeats.

## Data

Map data © OpenStreetMap contributors, available under the Open Database License (ODbL): https://www.openstreetmap.org/copyright. Runs and lifts come from OpenSkiMap via the OpenSkiStats project, so run counts and vertical can differ a little from a resort's official numbers.
