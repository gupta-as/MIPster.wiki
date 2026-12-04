# Statistics Export

MusicIP keeps its own ratings and play history, and it does not read ratings from file tags. MIPster copies
Lyrion's ratings, play counts and last-played dates into MusicIP, so recipes rank on what you actually do.
(With the Alternative Play Count plugin, its play counts and dates are used.)

## When it runs

On the **Basic** settings page, under **Exports to MusicIP**:

* **Post-scan** — after every Lyrion library scan. Use this if Lyrion rescans daily.
* **Daily export time** — at a set time, when Lyrion is idle. Skipped if an export already ran that day.
* **Export Now** — at once, with **Abort** beside it while it runs.

At the end of every export MIPster tells MusicIP to save its cache. The bottom of the Basic page shows how the
last export ended, and when.

Between exports, MusicIP's history is out of date. The **Played Since Last Export** block (see
[[Playing Mixes]]) keeps those tracks out of chains in the meantime.

## How ratings become stars

Lyrion rates 0–100; MusicIP rates 1–5 stars. On the **Advanced** page five bands set where each star
starts. The defaults:

| MusicIP | from Lyrion rating |
|---|---|
| 1 star | 10 |
| 2 stars | 30 |
| 3 stars | 50 |
| 4 stars | 70 |
| 5 stars | 90 |

Below the first band a track is unrated in MusicIP. **Unrated Tracks Export As** decides what happens to
tracks unrated in Lyrion: at 0 (the default) they get no rating in MusicIP, and only rated or played tracks
are exported; above 0 the whole library is exported, unrated tracks at that number. A larger export takes
longer. The bands must rise; **Restore Defaults** puts them back. Changing them is for
special cases — the defaults keep MusicIP's stars in line with Lyrion's.

## Things to know

* A large library takes a few minutes; choosing [[MIP Custom Tags]] adds more. The export is always full.
* MusicIP 1.9 refuses statistics for files with non-ASCII characters in their path. The Basic page counts
  them as refused. Renaming the files is the fix (see [[Library Maintenance]]).
* An export needs MusicIP running and reachable on the address set on the Basic page.
