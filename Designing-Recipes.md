# Designing Recipes

A filter decides what *may* play. A recipe decides what comes *first* among what is left. It is a set of
rules, each with a weight, that MusicIP applies to every candidate track before it hands back the list.

Recipes take longer thinking than anything else here, and they improve with listening. Start simple, live
with it for a while, then adjust one rule at a time.

## How a rule works

Recipes live in `recipes.xml`, in MusicIP's profile folder (the folder that also holds `Moods`).

```xml
<recipes>
  <recipe name="1-Stats">
    <modifiers>
      <modifier weight="5.1">rating = 5</modifier>
      <modifier weight=".01">lastplayed &gt; now - 30 days</modifier>
    </modifiers>
  </recipe>
</recipes>
```

* A **modifier** multiplies a track's chances when its rule is true. `weight="2"` makes it twice as
  likely, `weight="0.5"` half as likely, `weight=".01"` nearly never.
* A **constraint** limits how much of the list may match a rule. To keep matching tracks out entirely:
  `<constraint max="0" cutoff="0">…</constraint>`. Without `cutoff="0"` MusicIP gives up after skipping 50
  tracks and lets the rest through. Anything that must be kept **out** belongs in a constraint or a filter,
  not in a low-weight modifier.
* `cond="…"` applies a rule only when its condition holds, and may refer to the seed track:
  `cond="seed year != 0"`.
* In XML, write `&lt;` for `<` and `&gt;` for `>`.

**MusicIP reads `recipes.xml` only when it starts.** Restart MusicIP after every edit.

## A recipe switches off Style and Variety

As soon as any recipe is used, MusicIP ignores the Style and Variety settings — so MIPster hides them while
a Recipe is chosen. Reject Size still works. The same seed, recipe, filter and size give the same list every
time; MIPster supplies the variety, by skipping recently played and queued tracks and by moving the chain on
from the best survivor.

## Building blocks

These come from recipes in daily use. Adjust the numbers to taste; each step here is about 1.5 times the
last.

**Ratings — favour what you like:**
```xml
<modifier weight="1.5">rating = 2</modifier>
<modifier weight="2.3">rating = 3</modifier>
<modifier weight="3.4">rating = 4</modifier>
<modifier weight="5.1">rating = 5</modifier>
```

**Recency — let recently played tracks rest, and bring back the long forgotten:**
```xml
<modifier weight=".01">lastplayed &gt; now - 30 days</modifier>
<modifier weight=".13">lastplayed &gt; now - 140 days and lastplayed &lt;= now - 30 days</modifier>
<modifier weight=".20">lastplayed &gt; now - 350 days and lastplayed &lt;= now - 140 days</modifier>
<modifier weight=".30">lastplayed &gt; now - 665 days and lastplayed &lt;= now - 350 days</modifier>
<modifier weight=".45">lastplayed &gt; now - 1138 days and lastplayed &lt;= now - 665 days</modifier>
<modifier weight=".67">lastplayed &gt; now - 1846 days and lastplayed &lt;= now - 1138 days</modifier>
```

**Unplayed tracks — give them a chance:**
```xml
<modifier weight="1.5">playcount = 0</modifier>
```
How strong to make this depends on how much of your library is unplayed. Where two thirds of it is, a weight
of 2.3 already plays almost nothing else.

**New arrivals — music added in the last 90 days and not yet heard:**
```xml
<modifier weight="3.5">added &gt; now - 90 days and playcount = 0</modifier>
```

**Similarity by tags — stay near the seed's genre, mood, composer and era:**
```xml
<modifier cond="seed genre != 'Miscellaneous'" weight="1.5">overlap(seed field "mipgenre", field "mipgenre") &gt; 0</modifier>
<modifier cond='strlen(seed field "mipmood") > 0 and artist != seed artist' weight="1.5">overlap(seed field "mipmood", field "mipmood") &gt; 0</modifier>
<modifier cond='strlen(seed field "mipcomposer") > 0 and artist != seed artist' weight="1.5">overlap(seed field "mipcomposer", field "mipcomposer") &gt; 0</modifier>
<modifier cond="seed year != 0 and artist != seed artist" weight="1.5">abs(year - seed year) &lt; 5</modifier>
<modifier cond="seed year != 0" weight="0.75">abs(year - seed year) &gt; 15</modifier>
```
`mipgenre`, `mipmood` and `mipcomposer` are MIPster's one-word copies of those tags — see
[[MIP Custom Tags]]. On a standard field, `overlap()` matches single words, so `Country Pop` would also
match `Pop`. For a recipe that leans harder on genre, raise the first weight (3.4, say).

If only part of your library has moods, the mood rule favours tagged tracks over untagged ones. A matching
boost for untagged tracks evens that out:
```xml
<modifier cond='strlen(seed field "mipmood") > 0 and artist != seed artist' weight="1.5">not strlen(field "mipmood") &gt; 0</modifier>
```

**Personal nudges — a little less of an artist or genre you hear too often:**
```xml
<modifier weight="0.7">artist = "Frank Sinatra"</modifier>
<modifier weight="0.7">field "mipgenre" contains "TraditionalCountry"</modifier>
```

**Only the best — for a special occasion:**
```xml
<constraint max="0" cutoff="0">rating = 1</constraint>
```
plus steeper rating weights and a short recency ladder (days rather than months).

**Weights decide how far tags outrank sound.** A large weight on a tag rule pulls in tracks that share the
tag but sound nothing like the seed. Keep tag weights modest if you want the mix to keep its character.

**Moods and seed rules don't mix.** A mood batch has no single seed track; rules that compare with the seed
latch onto the mood's first track and collapse the batch onto its genre. Use a recipe without seed rules for
moods — see [[Designing Moods]].

## Pitfalls

* **One typo kills every recipe.** Malformed XML makes the whole `recipes.xml` unreadable, and every recipe
  disappears. Keep a backup before each edit.
* **A refused rule** shows a popup naming the recipe and the rule when MusicIP starts. The recipe is still
  listed but mixes as if it had no rules.
* **A rule that fails at mix time fails silently.** In the Mixer, the recipe quietly becomes unselected in
  its preferences — that is the only sign. Test new rules one at a time.
* **Never use `!=` on a field that can be missing.** `rating != 2` breaks on unrated tracks, because an
  unrated track has no rating at all. Use `=`, a range (`rating &lt; 2 or rating &gt; 2`), or check the
  field exists first with `strlen(…) > 0`. Ratings, play counts, custom tags, composer, lyricist and year
  can all be missing. Artist, genre and album never are (MusicIP fills them with "Various Artists" and
  "Miscellaneous").
* **Power words** in a recipe work on the Mixer but are ignored silently by the headless server — write the
  expression out instead.
* **Many rules on an unfiltered library are slow**; word `overlap()` on standard fields is the slowest. A
  filter makes the cost disappear.
* **Fields that are dead.** The MusicDNS fields listed in MusicIP's documentation (song popularity, artist
  reach and the like) hold no data any more, and tempo and energy cannot be used.

## Testing a rule

Put the rule alone in a test recipe, with a large boost (weight 100), and compare the mix with and without
it. A boost is far easier to see than a suppression; turn a suppression into a boost for the test, then
back.
