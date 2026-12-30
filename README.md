# SMITE 2 Balance Matrix

An interactive chart of SMITE 2 ranked Conquest. Every god is plotted by how often it is picked (presence) against how far its win rate sits from even (win delta).

Live page: https://thatandromedagal.github.io/smite2-balance-matrix/

![Matrix view](OB50%20Screenshot.png)

## How to read it

- Right of the middle line: picked more than a fair share (overpicked).
- Left of the middle line: picked less (underpicked).
- Above the zero line: wins more than 50% of games (too strong).
- Below the zero line: wins less than 50% (too weak).
- Gods with an aspect appear twice: once played plain, once with the aspect. Aspect icons have a ring.
- Presence is the share of matches in which the god was picked.
- Win delta is the god's win rate minus the baseline win rate (about 50%).

## Controls

- Patch: OB48-50 combined, OB50, OB49, OB48, or OB45.
- Rank band: All, Low (Bronze to Gold), Mid (Platinum to Diamond), High (Obsidian to Deity).
- Role: All, Solo, Jungle, Mid, Carry, or Support.
- Show: both plain and aspect icons, plain only, or aspect only.
- Minimum picks: hides gods with too few games. Small samples are noisy.
- Noise: turns on error bars (95% confidence interval).
- Presence scale: Linear or Log. Log spreads out the crowded left side.
- Find a god: type a name to highlight it and dim the rest.
- Scroll to zoom, drag to pan, Reset zoom to start over.
- Hover or tap a god to see its full stats.
- The table below the chart lists every plotted god. Click a column to sort.

## Notes

- Thin slices (few total games) show a warning. Trust the error bars over the positions there.
- Gods inside the error bars cannot be told apart from a 50% win rate.

## Data

Match data comes from SMITE Prime (smiteprime.com). Capture dates are shown at the top of the page. This is an unofficial fan project and is not affiliated with Hi-Rez Studios or SMITE Prime.
