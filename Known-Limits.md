# Known Limits

**MusicIP**

* The headless server caps mixes at 75 tracks, cannot do Power Search or Relay, ignores power words inside
  recipes, has no Mix Exclusion, and cannot read binary `.m3mood` moods. The Mixer has none of these limits.
  See [[Choosing MusicIP]].
* With a recipe, MusicIP ignores Style and Variety. Reject Size still works.
* `recipes.xml` is read only when MusicIP starts. Filters and moods change without a restart.
* MusicIP 1.9 refuses statistics for files with non-ASCII characters in their path. Rename them.
* MusicIP cannot analyse 24-bit FLAC.
* `overlap()` matches single words on standard fields — use [[MIP Custom Tags]].
* Custom tags cannot be shown in MusicIP's window or used in its filter editor.
* The MusicDNS fields in MusicIP's documentation (popularity, reach) hold no data any more; tempo and energy
  cannot be used.
* Mood mixes are different every time.

**MIPster**

* Shuffle is switched off whenever MIPster seeds from a song. Repeat one stalls a chain.
* Clearing a removed custom tag needs the MusicIP Mixer.
* During Relay the Filter is not used, except to start a relay and for the occasional Chain pick.
* Refresh Pick and Use as Next Track do nothing while more than one track is queued ahead.
* Lyrion splits a tag into several values only at `;` (or true separate values in FLAC); custom tags and
  Relay see the values as Lyrion splits them.
