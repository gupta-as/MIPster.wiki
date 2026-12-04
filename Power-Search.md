# Power Search

**MIP Power Search** (button on MIP Controls; one page per player) builds a filter from boxes, without
writing one in MusicIP. It needs the MusicIP **Mixer**, registered; on the headless server it is hidden.

## Building a search

Each row is one condition: a field, an operator and a value.

* **Fields:** your ready [[MIP Custom Tags]] first (`mipgenre`, `mipmood` …), then Album, Artist, Composer,
  Conductor, File, Genre, Orchestra/Band, then Bitrate, Added, Last Play, Play Count, Rating in stars and
  Year.
* **Operators:** contains, does not contain, is, is not, missing, and range for numbers and dates.
* Rows are grouped into sets, each matching **all** or **any** of its rows; **More Params** adds a set,
  joined to the others by "and". Use a second set when one all/any is not enough.

Worth knowing:

* Text matches ignore case and match part of a word: `beat` finds the Beatles and any artist with "Beats".
* On a custom tag, **is** matches a whole value (`Funk`, not `JazzFunk`); **contains** also matches part of
  one.
* MusicIP fills an empty genre with "Miscellaneous" and an empty artist with "Various Artists". If those are
  real values in your tags, they count as "missing".
* Dates are entered as mm/dd/yyyy. A row with no value is ignored. MusicIP cannot take `&` in a search.

## Checking it before you use it

Before saving, MIPster asks MusicIP how many tracks the search leaves, so a typo or a search that is too
narrow shows up at once. You set a **Min**imum; a search below it is refused ("Leaves less than…"), and
anything above 500 is accepted. A low-yield search is worthless for a mix.

Once saved it appears as **(Power Search)** in that player's Filter list, and works like any other filter
for chains and batches. Each player keeps one; a new save replaces it.

## Power Search or a named filter?

Use Power Search for a mood of the moment — "Latin from the 70s, no live albums" — and for anything on
custom tags, which named filters cannot use. Turn the searches you keep coming back to into named filters
in the Mixer (see [[Designing Filters]]).

A Power Search replaces the named filter, so exclusions you always want must sit in MusicIP's **Mix
Exclusion** to apply here too.
