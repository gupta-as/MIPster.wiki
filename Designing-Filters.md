# Designing Filters

A filter is a hard boundary. Only tracks that pass it can appear in a mix. That makes it the strongest
control you have, and the cheapest.

In testing, one well-chosen genre filter did what no Style setting could: a funk seed inside a funk filter
stayed in funk across dozens of different performers, while pushing Style to its maximum only collapsed
the mix onto the seed's own album. Without a filter, MusicIP matches recording era and production sound more
than genre — a 1961 mono recording may bring 1930s swing. A filter points that matching at the right music.

## Start from your listening

Before building anything, think about how you actually listen. Which music do you never want in a mix? Which
groups of genres belong together for you, and which never? Write the groups down; they become filters.

## Primary exclusions first

Decide what should never play in a normal mix — for example:

* Christmas and other seasonal music
* speech, comedy, interviews, audiobooks
* explicit tracks, if that matters in your home
* duplicates (a second copy of the same recording on a compilation)
* tracks you have rated poorly

On the **Mixer**, put these in the **Mix Exclusion**: File > Customize Options, "Don't Include Songs Like
This in Mixes". It applies to every mix — including [[Power Search]] and [[Relay]], which replace the named
filter. On the headless server, which has no Mix Exclusion, make a primary filter (`00_All`) that removes
them and build every other filter on top of it.

Numbering the names (`00_All`, `01_No Classical`, `02_Funk` …) keeps them in a sensible order in every list.

## Then filters for the way you listen

Genre families, decades, languages, a composer's work, a folder of your library — anything with a tag or a
path. Conditions can be combined with "all of" or "any of".

* **Folders count.** If your library is arranged by genre on disk, a path condition is often the simplest
  and most reliable filter.
* **Multi-value tags:** MusicIP sees all of a track's genres as one string, so use "contains", not "is" —
  "is" stops matching once a track has a second genre.
* **Don't make them too narrow.** A filter that leaves a few dozen tracks will repeat itself. A chain needs
  room to move.
* **Filters change without a restart.** Edit or add one in the Mixer and it is available at once; recipes,
  by contrast, need a MusicIP restart.

## Making them

In the MusicIP Mixer: View > Filters/Playlists, then right-click the Library (or the background) to create a
filter. The field is chosen from a dropdown. MIPster's custom tags (`mipgenre` …) are not in that dropdown —
use them in recipes and Power Search instead.

## Filters or Power Search?

Named filters are for the boundaries you use every day. MIPster's [[Power Search]] is for the one-off and for
custom tags: build a search from boxes, see how many tracks it leaves, and use it straight away.

If a filter leaves nothing for a seed, MIPster repeats the playing track and Live View says
"MIP returned nothing - check Filter/Recipe. Repeating track" (see [[Live View and Troubleshooting]]).
