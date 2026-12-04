# Library Maintenance

MusicIP keeps its own cache of your library: one entry per file, with its analysis, tags, ratings, play
history and MIPster's custom tags. Lyrion and MusicIP must agree on which files exist.

## New music

1. Copy the new files into your music folder.
2. Add the new files, or their folder, to MusicIP.
3. Let MusicIP **validate** them — analyse each song. A song can only appear in mixes once it is analysed.
4. Save MusicIP's cache.
5. Rescan Lyrion. With MIPster's post-scan export on, ratings, play history and custom tags reach the new
   tracks straight after.

Only the headless server can add and validate music unattended. With the Docker images this is usually a
nightly script: stop the Mixer (saving its cache first), start the headless server, add, refresh, validate,
save the cache, stop it, start the Mixer again, then rescan Lyrion. Adding and validating can't be waited
on — the server says "idle" throughout — so the script has to allow fixed time (the server needs about a
minute after an add before validation starts). Don't rely on the Mixer's watch folders in the Docker Mixer
image — the preferences page for them can freeze the window.

## Saving the cache

MusicIP keeps its cache in memory and writes it when told to (or on a clean close), not after every change.
**The headless server does not save on stop** — make it save first, or the night's work is lost. MIPster
saves the cache at the end of every statistics export.

The Mixer and the headless server don't see each other's changes. Save the cache in one before starting the
other.

## Removed or moved files

Refreshing the library in MusicIP re-reads tags and drops files that no longer exist; it adds nothing.
MusicIP knows a file by its path, so a moved file is a new entry: add and validate it again, and it gets its
statistics at the next export from Lyrion.

## Files MusicIP cannot analyse

In the Mixer, **Library > List Unanalyzable** shows them. Common causes are damaged tags, odd file names,
or files covered by an exclusion (by default MusicIP will not analyse spoken word or podcasts — see
File > Customize Options). Fix the file, remove it from MusicIP and add it again, or select the songs and
use **Reset Status** to let MusicIP try again.

**24-bit FLAC** cannot be analysed. One way round: make a 16-bit copy, let MusicIP analyse that, and carry
the analysis over to the original.

An unanalysable track can still be played, and can still seed a MIPster chain — MusicIP returns a mix for it.

## File names with accented letters

MusicIP 1.9 mishandles files whose path contains non-ASCII characters (umlauts, ß and the like). The files
may be rejected for analysis or have wrong statistics in MusicIP. The fix is to rename the files.

## Keep the two paths straight

Lyrion and MusicIP may see the same file under different paths (for example `/music/...` in Lyrion and
`Z:\music\...` in MusicIP). Tell MIPster both — see [[Installing MIPster]]. A wrong path pair makes every
seed unknown to MusicIP.
