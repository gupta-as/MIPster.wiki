# Installing MIPster

1. In Lyrion: **Settings > Plugins**, scroll to **Additional repositories**, and paste:

       https://raw.githubusercontent.com/gupta-as/MIPster/main/repo.xml

2. Click Apply. **MIPster** appears in a group of its own. Tick it, click Apply, and restart Lyrion.
   Lyrion offers new versions from then on.
3. Open MIPster's settings. The **Basic** page opens first.

## Basic settings

* **MIP Server** — address and port of MusicIP. Default `localhost` and `10002`. With Docker on host
  networking, `localhost` works when both run on the same machine; otherwise use the MusicIP machine's
  address.
* **Music Path** — only if Lyrion and MusicIP see your music under different paths. The LMS box is needed
  only if Lyrion has more than one music folder; the MIP box holds MusicIP's path for the same folder, for
  example `/music` for Lyrion and `Z:\music` for MusicIP. Empty means the same as Lyrion. A wrong pair makes
  every seed unknown to MusicIP.
* **Block Following Tracks**, **Auto Sleep Settings** and **Exports to MusicIP** — see [[Playing Mixes]],
  [[Auto Sleep and Alarms]] and [[Statistics Export]].

## Advanced settings

* **Unrated Tracks Export As** and the five **rating bands** — how Lyrion's ratings become MusicIP stars.
  See [[Statistics Export]].
* **Set Baseline Lyrion Rating on Unrated Tracks** — see [[Ratings and Play History]].
* **SQLite Timeout** — raise it on a slow device such as a NAS if queuing glitches.
* **Pause before Next Fetch** — seconds MIPster waits after a track starts before asking for the next one.
  If queuing is erratic, increase it.
* **Send Lyrion tags to MIP Custom Tags** — see [[MIP Custom Tags]].

## First steps

1. Run **Export Now** (Basic page) once, so MusicIP gets your ratings and play history.
2. Open **MIP Controls** (Extras, one page per player), pick a Filter, set **Automatic queuing** to
   **Chain**, and play a track.
