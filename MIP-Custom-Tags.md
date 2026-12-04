# MIP Custom Tags

MusicIP's `overlap()` — the rule recipes use to ask "does this track share a genre with the seed?" — matches
single **words** on its standard fields. To it, `Country Pop` shares a word with `Pop`, with `Country` and
with `Power Pop`; `Soul-Jazz` shares one with `Soul` and with `Jazz Rock`. Genre rules become noisy.

MIPster fixes that by writing a copy of a Lyrion field into MusicIP's cache with **one word per value**:

| Lyrion genre | `mipgenre` in MusicIP |
|---|---|
| Country Pop | `CountryPop` |
| Soul-Jazz | `SoulJazz` |
| Jazz Rock | `JazzRock` |
| Country; Country Pop | `Country CountryPop` |

Now Country Pop overlaps only with Country Pop. Duplicate values are written once.

It is also the way to get **any** tag into MusicIP: a tag MusicIP doesn't read (MOOD, OCCASION…) becomes
a field recipes, Power Search and [[Relay]] can use.

## Choosing fields

On the **Advanced** settings page, under **Send Lyrion tags to MIP Custom Tags**, add a line for each field.
The list is built from Lyrion:

* **Genres** → `mipgenre`
* **Contributor roles** — artist, album artist, track artist, composer, conductor, band, and any role you
  defined in Lyrion → `mipartist`, `mipalbumartist`, `mipcomposer`, `mipband` …
* **CustomTagImporter tags** — every tag that plugin imports (MOOD, OCCASION…) → `mipmood`,
  `mipoccasion` …

The values are taken from Lyrion as it already splits them. Lyrion splits a tag into values only at `;`
(or at true separate values in FLAC), so write several values that way — see [[Tagging Your Library]].

The tags are written at every export (post-scan, daily, Export Now). Removing a line clears that tag at the
next export; that needs the MusicIP **Mixer**. If a line's source disappears (CustomTagImporter or one of its
tags removed), it shows "(source gone)" and is not written. Only MusicIP's cache is written — your files and
their tags are never touched. If the MusicIP cache is ever rebuilt, the tags come back at the next export.

## Using them

In a recipe:

```xml
<modifier cond="seed genre != 'Miscellaneous'" weight="1.5">overlap(seed field "mipgenre", field "mipgenre") &gt; 0</modifier>
<modifier weight="0.7">field "mipgenre" contains "TraditionalCountry"</modifier>
```

`overlap(…) > 0` asks for at least one shared value, `> 1` for two. See [[Designing Recipes]].

In [[Power Search]] the ready tags come first in the field list: **is** matches a whole value (`Funk`, not
`JazzFunk`), **contains** also matches part of one, and **missing** finds tracks without the tag. Spaces,
dots and capitals are ignored, so `R.D. Burman` and `rdburman` are the same.

A tag counts as **ready** once it has a line on the Advanced page and an export has finished. A saved Power
Search that uses a tag no longer ready is erased, and that player's Filter goes back to (None).

## Where they don't show

* MusicIP's window cannot show a custom field as a column.
* The Mixer's filter editor picks fields from a dropdown, and custom fields are not in it — they cannot be
  used in named filters. Use Power Search instead.

Never use `!=` on a custom tag in a recipe: a track without one has no such field, and the rule fails.
