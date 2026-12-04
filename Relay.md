# Relay

Relay is the third way of queuing, beside Off and Chain. Instead of one acoustic match at a time, it queues
a **packet** of tracks that all share one value with the seed — one of its genres, its composer, its decade
— then turns to the next **line** for the next packet. In a well-tagged library this gives short "themes":
five tracks of the seed's composer, then five from its decade, then five sharing one of its moods.

Relay needs the MusicIP **Mixer** (registered). On the headless server it is not offered; a player left in
Relay gets ordinary Chain picks until the Mixer is back.

## Setting it up

Open **MIP Relay** (button on MIP Controls; one page per player).

* **Lines** — the fields Relay turns through, in order: your ready [[MIP Custom Tags]] first, then album,
  artist, composer, conductor, genre, lyricist, orchestra, and **Decade** (the seed's year ±5).
* **Tracks per packet** — 3 to 10 (default 5).
* **Repeat a line to weight a field.** Genre, composer, genre, decade plays twice as many genre packets.

Saving starts the rotation again at line 1. Saved with no lines, Relay makes ordinary Chain picks until a
line is added.

Then choose **Relay** under Automatic queuing at the top of MIP Controls. **Start New Relay** clears the
queue and starts afresh.

## How a packet is chosen

* Relay takes **one value** of the seed's field, at random when there are several (one of its genres, say).
* A one-word value — every `mip…` tag, or a CamelCase value of your own — is matched whole. Any other value
  is matched with "contains", so `Jazz` would also find `Soul-Jazz`. Use custom tags for clean lines.
* The value is held for the whole packet, so it does not drift. The next packet is seeded from the last
  track of this one.
* Your **Recipe**, **Size** and **Reject Size** apply, and so do the **Block Following Tracks** settings.
  Reject Size is not used on an artist line (it spaces artists, and every track there has the same one).
* The **Filter is not used** during Relay play — the held value takes its place. It applies only to Start
  New Relay and to the Chain picks below. Exclusions that must always hold belong in MusicIP's **Mix
  Exclusion** (see [[Designing Filters]]).

## When a line fails

If the seed has no value for a line, or too few tracks survive to fill a packet, the line is **owed** and
the next line is tried. Owed lines are tried first at the next packet, so every field gets its turn. If
every line fails, MIPster makes **one ordinary Chain pick** from the seed, and Relay carries on from that
track.

## What you see

The status line in [[Live View|Live View and Troubleshooting]] says what Relay is doing:

| Status | Meaning |
|---|---|
| Relay: *line*, packet of *n* | The packet now playing |
| Relay: the first packet comes when the queue runs down | Relay waits for the queue to reach its last track |
| Relay: no lines set on the MIP Relay page - Chain picks meanwhile | Add lines |
| Relay: this MusicIP host cannot do it - Chain picks meanwhile | MusicIP is the headless server |
| Relay: no line gave *n* tracks from this seed - one Chain pick | The dead end above |

**Refresh Pick** and **Use as Next Track** do nothing while a packet is still queued ahead.

## Getting good packets

Relay is only as good as the tags it reads. A broad value (a mood on half the library) barely narrows the
choice; a narrow one gives a real theme. Clean, consistent genres and composers, and moods kept to labels
with a clear purpose, pay off here more than anywhere. See [[Tagging Your Library]].
