# Tagging Your Library

Filters, recipes, Power Search and Relay all work on tags. Their ceiling is your tag vocabulary.

## The fields MusicIP knows

MusicIP reads a fixed set of tags from your files and keeps a few facts of its own. These are the names
recipes and Power Search use. Anything else — MOOD, OCCASION, a second genre system — reaches MusicIP only as
a custom field (see [[MIP Custom Tags]]).

**Text** — matched with `contains`, `is` (whole string) or `overlap()` (shared words):

| Field | Holds |
|---|---|
| `artist` | Artist. Empty = "Various Artists" |
| `album` | Album. Empty = "Miscellaneous" |
| `title` (`name`) | Song title |
| `genre` | Genre. Empty = "Miscellaneous" |
| `composer` | Composer |
| `conductor` | Conductor |
| `orchestra` | Orchestra/Band — in practice your Album Artist tag |
| `lyricist` | Lyricist |
| `publisher` | Publisher |
| `file` (`path`) | Full path of the file |
| `status` | Analysed, to be analysed, unanalysable |

**Numbers** — compared with `=`, `<`, `>`:

| Field | Holds |
|---|---|
| `year` | Year (0 when missing) |
| `rating` | Stars, 1–5 |
| `playcount` | Times played |
| `track` | Track number (0 when missing) |
| `disk` | Disc number |
| `bitrate` | Bitrate |
| `seconds` (`length`) | Length in seconds |
| `bytes` (`size`) | File size |
| `albumtracks`, `albumartists`, `albumgenres` | Tracks, artists, genres on the track's album |
| `artisttracks`, `artistalbums`, `artistgenres` | Tracks, albums, genres of the track's artist |

**Dates** — compared with `now` and `days`, as in `lastplayed > now - 30 days`:

| Field | Holds |
|---|---|
| `lastplayed` | Last played |
| `added` | Added to MusicIP |
| `modified` | File last changed |

**True or false:**

| Field | True when |
|---|---|
| `unplayed` | Never played |
| `haslyrics`, `hasimage`, `hasanalysis` | Lyrics, a picture, MusicIP's analysis embedded in the file |
| `vbr` | Variable bitrate |
| `enabled`, `disabled` | Enabled or disabled in MusicIP |

Worth knowing:

* `rating`, `playcount` and `lastplayed` come from MIPster's export, not from your files. On a track with no
  rating or no plays they are **missing**, not 0 — never compare them with `!=` (see [[Designing Recipes]]).
* Every text field is **one string**. A track's several genres, composers or artists arrive joined by `;`.
* The MusicDNS fields in MusicIP's help (popularity, reach, artist type) hold no data any more.

## Automatic tagging, confirmed by hand

Tag from online sources automatically, then confirm each album yourself if possible. Tools such as Mp3tag,
MusicBrainz Picard or The GodFather fetch artist, album, year, genres, moods and more. Automatic tagging
saves the hours; your confirmation catches the wrong album being matched or spelling things your way.

Online moods and themes (AllMusic's, for example) are usually given to a whole album or artist, not always
to each song, so they are coarse. Hand edit if you care.

## Several values in one tag

A track can have several genres, composers or moods. Write them so every program sees them all:

* **FLAC:** true separate values (in Mp3tag, `\\` between values).
* **MP3:** one text with `; ` between values. Some programs read only the first of several separate values
  in an MP3 tag.

Lyrion splits a tag into values only at `;`, so other separators (`/`, `,`) stay inside one value.
MusicIP itself sees all the values of a tag as one string.

## What matters most for mixes

* **Genre.** The most used field in filters and recipes. Use a vocabulary you will actually filter on, and
  several values per track where it helps (`Country; Country Pop`). Keep spelling consistent — `Soul-Jazz`
  and `Soul Jazz` are different genres to every tool.
* **Year.** Recipes can favour or avoid tracks from distant years, and Relay can play a decade. A missing
  year disables those rules. Use the recording year where you can — a 2005 compilation of 1955 recordings
  belongs to 1955. Put the 2005 in some other field, album perhaps.
* **Artist and Album Artist.** Clean artist names make artist rules, Reject Size and the blocks work.
  MusicIP treats `Billie Holiday; Teddy Wilson` as one artist, different from `Billie Holiday`, and keeps
  Album Artist in its Orchestra/Band field. Spell co-artists the way the library already has them.
* **Composer, conductor, orchestra.** Optional, but each is another handle for filters, recipes and Relay.
* **Moods and occasions.** Tag them (MOOD, OCCASION), bring them into Lyrion with the **CustomTagImporter**
  plugin, and MIPster can send them to MusicIP as `mipmood` and `mipoccasion` — see [[MIP Custom Tags]].
  Keep the list of labels short, each with a clear purpose. A label on half the library steers nothing; a
  narrow one makes a real filter or Relay line.

## Words, values and CamelCase

Because every text field is one string, searching it catches more than you mean. Ask for the artist Prince:

* `artist contains "Prince"` finds Prince — and also Prince Buster, Prince Far I, The Fresh Prince and any
  Princess, because "contains" matches any part of the text.
* `overlap(artist, "Prince")` is a little tighter: it counts shared **words**, so Princess drops out, but
  Prince Buster, Prince Far I and The Fresh Prince still share the word "Prince". In the same way
  `Country Pop` overlaps with `Pop` and with `Country`.
* `artist = "Prince"` matches the whole string — until a track is credited `Prince; The Revolution`, which
  is no longer equal to "Prince".

The answer is **one word per value**. MIPster writes a copy of the tag into a MusicIP custom field with each
value turned into one CamelCase word: `Prince`, `PrinceBuster`, `PrinceFarI`; `CountryPop`, `Country`. On
those fields a value is matched whole:

* In Power Search, `mipartist` **is** `Prince` finds Prince only, also on tracks shared with other artists.
* In a recipe, `overlap(seed field "mipgenre", field "mipgenre") > 0` lets Country Pop meet only Country Pop.

You don't type CamelCase into your files — MIPster makes it from your ordinary tags at every export. You
choose which tags get a custom field (`mipgenre`, `mipartist`, `mipcomposer`, `mipmood` …) on MIPster's
Advanced page. See [[MIP Custom Tags]].

## Files MusicIP cannot analyse

If MusicIP leaves a file unanalysed, check its tags and file name first — a damaged tag or an odd file
name is a common cause. MusicIP cannot analyse 24-bit FLAC at all. See [[Library Maintenance]].
