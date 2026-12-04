# Ratings and Play History

Ratings, play counts and last-played dates are what recipes rank on. This is the quickest win of all.

## Install two plugins

Both are in Lyrion's plugin list (Settings > Plugins).

* **Alternative Play Count (APC)** keeps its own play counts and last-played dates, and also records
  **skips**. It can **rate automatically**: plays push a rating up, skips push it down. Switch automatic
  rating on in APC's settings.
* **Ratings Light (RL)** lets you rate from the player menus and web interfaces (half stars if you like),
  and shows ratings while you browse.

When APC is installed, MIPster uses APC's play counts and dates instead of Lyrion's own, and counts a skip
as recent listening too.

## A baseline for unrated tracks

On MIPster's **Advanced** page, **Set Baseline Lyrion Rating on Unrated Tracks** gives every unrated track a
set rating when it starts playing, before APC's automatic rating moves it up or down. Use a middle value
(60 = three stars) so new music starts as "average" rather than as "nothing". Leave it empty to switch it
off. It needs Ratings Light.

## Rate as you listen

Show the rating in whatever you use to play music, and rate by hand when you can — especially the tracks
you love and the ones you never want to hear again. Automatic rating does the rest slowly; your own
ratings do it at once.

It helps to decide what each star means to you and stick to it — for example half a star for a duplicate,
one star for "never play", three for average, five for great.

## Ratings in file tags

If you keep ratings in your files (a RATING tag), the **CustomTagImporter** plugin can load them into
Lyrion at each scan. Note that such a scan also unrates tracks that have no rating tag.

## Import past history

If you have listening history elsewhere, bring it in before you start. TrackStat and Last.fm are possible
sources. A library that already knows what you played over the years ranks well from the first mix, and
recency rules in recipes have something real to work on.

## Getting it into MusicIP

MusicIP does not read ratings from file tags. MIPster sends ratings, play counts and last-played dates to
MusicIP — see [[Statistics Export]]. Until an export has run, MusicIP is working with old numbers.
