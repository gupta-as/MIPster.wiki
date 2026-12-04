# Designing Moods

A mood is a short playlist that defines a feeling. MusicIP takes the acoustic centre of those tracks and
finds more like them across your whole library — across genres, artists and decades. It is the one control
that picks by feel rather than by closeness to a single track.

## Careful assembly pays

**A mood is only as good as the tracks in it.** MusicIP averages them:

* About ten tracks that sound alike (tempo, texture, recording style, energy) give a coherent mood that
  still crosses genres.
* A large or mixed list averages to nothing — "the acoustic centre of everything is nothing" — and the
  result is mush.

Choose by sound, not by genre or by what the songs are about. One track that sounds out of place pulls the
whole mood toward it. It is worth listening to the list straight through before saving it.

## Making one

A mood is an ordinary `.m3u` playlist in the `Moods` folder of MusicIP's profile, named after the mood
(`Late Night.m3u` becomes the mood "Late Night").

* In the Mixer: make a playlist, then **Moods > Save As Mood**.
* By hand: write the `.m3u` yourself. The paths must be the ones **MusicIP** uses (for example
  `Z:\music\Jazz\…\track.flac`), with backslashes, and not URL-encoded (`%20`) the way Lyrion exports them.
* Use `.m3u`, not the binary `.m3mood` format — the headless server cannot read binary moods, and an `.m3u`
  is easy to edit.

MusicIP picks up a new mood file without a restart.

## Playing a mood

In MIP Controls, choose the Mood and press **Play Mood Batch**. A mood batch has no relation to the playing
track, and each press gives a fresh, different list from the same mood. When the batch ends, the player goes
back to Chain or Relay if one is on.

The chosen Filter and Recipe apply to mood batches too. A ratings recipe makes a big difference: in one test
the same mood returned 18 of 20 tracks rated 4 or better with a recipe, against 7 of 20 without.

## Choosing a recipe for moods

* **No seed rules.** Rules that compare with the seed (genre, composer, year) latch onto the mood's first
  track: in testing, a genre-favouring recipe collapsed a cross-genre mood onto its first track's genre. Use
  a recipe with only ratings, recency, unplayed and personal nudges.
* **Strong ratings bring back the same core.** With heavy rating weights a mood returns much the same top
  tracks each time; without a recipe, the lists hardly overlap. A stronger unplayed boost or lighter rating
  weights keep moods moving.

## The mood's own tracks

A mood mix always includes some of the mood's own tracks, usually near the top. A low-weight recipe rule
does not keep recently played ones out; a **filter** or a recipe **constraint** does, for example:

```xml
<constraint max="0" cutoff="0">lastplayed &gt; now - 30 days</constraint>
```
