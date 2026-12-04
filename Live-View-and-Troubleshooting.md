# Live View and Troubleshooting

**MIP Live View** (Extras, per player) shows the playing track and the next one, a status line, and every
track MusicIP last offered with MIPster's verdict on it. When a mix looks wrong, the list shows whether
MusicIP offered the wrong tracks or MIPster removed the right ones.

## Reading the list

Each track is one row: cover, title – artist, then the verdict · year – album. **More** opens the row's
genre, rating, play count and last played; opened rows stay open when the page refreshes.

The verdict says why a track was not picked:

| Verdict | Meaning |
|---|---|
| Recency block | Played or skipped within the set days |
| Queue block | Already in the queue |
| Played, awaiting export | Played since the last export |
| Playcount block | Played too often |
| Rating block | Rated at or below the set rating |
| Seed | The track the mix was seeded from |

**Use as Next Track** puts a row's track in place of the queued pick. It does nothing while more than one
track is queued ahead (a batch, or a Relay packet).

In Relay, the status line says which line the packet came from, or why Relay fell back to a Chain pick —
see [[Relay]].

## Why a song repeats

If MusicIP cannot supply the next track, MIPster queues the playing track again as a warning, and the status
line says why. **A song repeating while Lyrion's own repeat is off is this warning.** Each repeat is a new
attempt, so the chain carries on by itself as soon as MusicIP answers again.

Why not silence or a random song? A random track hides the fault. Silence gets attention, but pressing Play
starts the whole old queue again, which hides it too.

| Live View says | Meaning | What to do |
|---|---|---|
| MIP returned nothing - check Filter/Recipe. Repeating track | MusicIP answered, but the Filter (or Power Search) and Recipe leave no tracks for this seed | Choose a wider Filter, or check the Recipe |
| MIP busy - repeating track | MusicIP accepted the connection but gave no answer in time | Usually passes. If it persists, MusicIP may be hung — restart it |
| Can't reach MIP - check MIP is running. Repeating track | No connection to MusicIP | Start MusicIP; check address and port on the Basic page |

The message stays until MusicIP supplies a mix again.

## Flash messages

* **Random pick - MIP doesn't know the last track** — MusicIP refused the seed, usually because the track is
  new and not yet in MusicIP. MIPster asked again without a seed and played a random track from the Filter.
  That one step is not an acoustic match; the chain continues normally from it.
* **MIPster block** — every track MusicIP offered was blocked by your Block Following Tracks settings, so
  MIPster played MusicIP's best one anyway. Loosen the blocks, raise MIP Ask Size or widen the Filter if this
  is frequent.

## Other common problems

* **The chain stops after a track.** Check Lyrion's repeat (repeat one stalls a chain) and that Automatic
  queuing is on for that player.
* **Nothing gets queued, or queuing is erratic.** Raise **Pause before Next Fetch** on the Advanced page.
* **Every mix is empty on a fresh MusicIP.** A Mix Exclusion such as "Rating is missing" may be excluding
  everything. Check File > Customize Options in the Mixer.
* **Every mix fails on the Mixer after a recipe change.** The Mixer refuses all mixes when the recipe chosen
  in its own Preferences no longer exists. Choose one there again.
* **Power Search or Relay is missing.** Both need the registered MusicIP Mixer; on the headless server they
  are hidden.
* **A new recipe doesn't appear.** MusicIP reads recipes only at startup — restart it. If *no* recipe
  appears, `recipes.xml` has a typo. See [[Designing Recipes]].
* **Mixes ignore recent plays.** Statistics reach MusicIP only at an export — see [[Statistics Export]].

## The log

MIPster writes its failures to Lyrion's server log at Error level, for example
`MUSICIP REQUEST FAILED (unreachable)`, so they are there even with logging turned down.
