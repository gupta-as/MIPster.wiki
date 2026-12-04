# Playing Mixes

Everything per player is on **MIP Controls**, in Extras (Classic and Material). iPeng and hardware players
get the same controls in the player menu, except Power Search and the Relay page.

## Automatic queuing: Off, Chain or Relay

At the top of MIP Controls. Chain and Relay both add tracks when the player reaches the last one queued, and
Lyrion's "Don't Stop The Music" leaves the player alone while either is on.

* **Chain** — each track is the top pick from a MusicIP mix seeded from the one before: MIPster asks
  MusicIP for a mix, removes the tracks you don't want right now (see below), and queues the best one left.
* **Relay** — packets of 3–10 tracks that each share one value with the seed (a genre, composer, decade…),
  turning through lines you set. Mixer only. See [[Relay]].

**Start New Chain** (Start New Relay in Relay) clears the queue and starts afresh from a random track within
the Filter. **Refresh Pick** asks MusicIP again for the next track, so a change to the library, the recipe
or the mix settings is used. It does nothing while more than one track is queued ahead (a batch, or a Relay
packet still playing).

Changing **Filter**, **Recipe** or **Reject Size** refreshes the next track by itself; nothing else does.

## Batches

A one-off list added to the queue: **Play MIP Song Batch** or **Play MIP Album Batch** from a song's or
album's menu, or **Play Mood Batch** for a mood (see [[Designing Moods]]). A mood has no relation to the
playing track. When a batch ends, the player goes back to Chain or Relay if one is on.

## The controls

* **Filter** — the boundary: only tracks it passes can play. Also lists your saved **(Power Search)**.
  See [[Designing Filters]] and [[Power Search]].
* **Recipe** — the ranking. See [[Designing Recipes]].
* **Mood** — for mood batches.
* **Mix Settings** (folded away):
  * **MIP Ask Size** — how many tracks MusicIP offers each time (20 to 100). A batch plays them; a chain
    picks one. A larger size leaves more to choose from after the blocks.
  * **Style** — how much the acoustic profile of the seed's artist and album counts. 0 to 20 is the big
    step; high values lock onto the seed's own album. Default 20.
  * **Variety** — shakes up the ranking at random. At 0 the same seed gives the same list; 1–9 give a new
    draw every time. Inside a filter, high Variety breaks up runs of one artist.
  * **Reject Size** (0–10) — keeps at least that many tracks between two by the same artist. MusicIP
    compares the whole artist tag, so `Billie Holiday` and `Billie Holiday; Teddy Wilson` count as two
    artists. Works with or without a recipe.
  * **Copy to Selected Players** — copies these settings to other players.

**Style and Variety disappear while a Recipe is chosen**, and come back when Recipe is "(None)". MusicIP
ignores them when a recipe is used, so MIPster doesn't send them.

## Blocking tracks

On the Basic settings page, **Block Following Tracks** removes candidates before one is queued. They apply
to all players:

* **Played Since Last Export** — MusicIP doesn't know about plays since the last export; this covers the gap.
* **Playcount x and Above** — tracks played too often.
* **Rating x and Below** — tracks you don't like (Lyrion's 0–100 scale, 20 = one star). Unrated tracks are
  not blocked.
* **Played/Skipped in x Days** — rest recently heard tracks; skips count too.

Tracks already queued are always skipped. If every candidate is blocked, MIPster plays MusicIP's best one
anyway and shows "MIPster block". Permanent exclusions (duplicates, explicit tracks, poor ratings, speech)
belong in MusicIP's filters, not here.

## Shuffle and repeat

* **Shuffle** breaks a chain, so MIPster switches Lyrion's shuffle off whenever it seeds from a song.
* **Repeat one** stalls a chain — the playing track loops and the queued one is never reached. Leave repeat
  off for chain players.
* A song repeating while Lyrion's repeat is off is MIPster's warning that MusicIP could not supply a track —
  see [[Live View and Troubleshooting]].
