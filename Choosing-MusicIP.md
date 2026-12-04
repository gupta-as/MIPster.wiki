# Choosing MusicIP

MIPster works with MusicIP 1.8 and 1.9, as the headless **server** or the windowed **Mixer**. It is tested
on 1.9 (1.96b). The Mixer, registered, gives every feature and is recommended; the headless server is
easier for adding new music unattended.

| | Server (headless) | Mixer (windowed) |
|---|---|---|
| Chain, batches, filters, recipes, moods | yes | yes |
| Statistics export, writing custom tags | yes | yes |
| Relay | no — MIPster hides it | yes |
| Power Search | no — MIPster hides it | yes, registered |
| Clearing a removed custom tag | no | yes |
| Mix Exclusion (global exclusions) | no | yes |
| Power words inside a recipe | ignored silently | yes |
| Largest mix | 75 tracks | no limit |
| Binary `.m3mood` moods | no | yes |
| Adding and validating new music unattended | yes | no |

MIPster asks MusicIP whether it can take a Power Search before offering Power Search or Relay, so where it
can't, they don't appear.

On 1.8, FLAC files keep only the first value of a repeated tag (a second genre, say), so filters and
Power Search on those fields see less. 1.9 keeps every value.

## Docker images

* [`saysaar/musicip-1.9-headless`](https://hub.docker.com/r/saysaar/musicip-1.9-headless) — the server.
* [`saysaar/musicip-1.9-gui`](https://hub.docker.com/r/saysaar/musicip-1.9-gui) — the Mixer, with its window
  in your web browser (noVNC).

The two can share one MusicIP folder (cache, recipes, moods), but must never run at the same time. A
practical pattern: run the Mixer all day for playing; at night stop it, start the headless server to add
and validate new music, save its cache, then switch back. See [[Library Maintenance]]. Lyrion needs no
restart when MusicIP restarts.
