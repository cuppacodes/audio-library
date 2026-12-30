# M249 · V7 sound effects

[Download the audio and FiveM pack](https://raw.githubusercontent.com/cuppacodes/audio-library/main/packs/m249/cuppa_m249.zip) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · **cuppacodes**

Start at low volume. These are designed game effects with sharp transients. The ZIP includes six stereo mixes with their V7 recipes, 23 mono events and a FiveM sound bank. All WAVs are 48 kHz PCM16.

## Listen

| Perspective | MP3 | Master |
|---|---|---|
| Two short bursts in the open | [Play](../../scenes/m249_bursts_v7.mp3) | [WAV](../../scenes/m249_bursts_v7.wav) |
| Longer burst close to the action | [Play](../../scenes/m249_close_v7.mp3) | [WAV](../../scenes/m249_close_v7.wav) |
| Reflections in a concrete underpass | [Play](../../scenes/m249_underpass_v7.mp3) | [WAV](../../scenes/m249_underpass_v7.wav) |
| Suppressed effect with exposed mechanical noise | [Play](../../scenes/m249_suppressed_v7.mp3) | [WAV](../../scenes/m249_suppressed_v7.wav) |
| Distant fire beyond a ridge | [Play](../../scenes/m249_distant_v7.mp3) | [WAV](../../scenes/m249_distant_v7.wav) |
| Belt, box and reload Foley | [Play](../../scenes/m249_reload_v7.mp3) | [WAV](../../scenes/m249_reload_v7.wav) |

## Use the bank

Install only the `cuppa_m249` directory as a FiveM resource. This is a standalone sound bank. Your client script supplies the triggers, playback position and animation timing. It leaves native weapon audio unchanged.

- Request bank `DLC_CUPPA_M249\cuppa_m249` and use sound set `cuppa_m249_set`.
- Use one randomly chosen event per trigger and avoid consecutive repeats. The full stereo previews are for listening.
- Each mono event plays once. The shot edits have the ambient beds and additional V7 room return removed. Retain the optional tails only if the game environment needs them.
- Use `reload` for the continuous 4.8 second action or trigger the five short events separately. Cancel outstanding events if the animation stops.

| Event | Use |
|---|---|
| `shot_1` through `shot_6` | Near shots |
| `quiet_1` through `quiet_4` | Suppressed shots |
| `far_1` through `far_3` | Distant shots |
| `stop`, `links` | End of a nearby burst and optional metallic scatter |
| `tail`, `far_tail` | Optional near outdoor return or softer distant decay |
| `reload` | Complete mechanical sequence |
| `cover`, `box`, `belt`, `shut`, `rack` | Individual Foley cues |

The bank passed offline stream, routing and PCM readback checks. In-game playback, animation alignment and replication have not been verified.

## Remix

Use [sound-design](https://github.com/cuppacodes/sound-design) with the full audio library checkout. From the skill directory, run the following command to regenerate the outdoor mix and separate its layers.

```sh
python scripts/synth.py scene ../audio-library/scenes/m249_bursts_v7.json --library ../audio-library --stems -o out/bursts.wav
```

The V7 scenes layer procedural impacts and noise with edits of this library's locally generated V6 rifle, gunshot and door sounds. The recipe names the sources and their checksums. The close mix emphasizes the first crack and trailing mechanism. The suppressed and distant perspectives are creative interpretations.

[FN's product information](https://fnamerica.com/products/machine-guns/fn-m249-saw/) and field footage from the [Pennsylvania Army National Guard](https://www.dvidshub.net/video/892442/m249-range-b-roll) and [11th Marine Expeditionary Unit](https://www.dvidshub.net/video/1020977/b-roll-11th-meu-marines-conduct-live-fire-m249-range) informed the cadence and timbre. No field recording audio is included.

Credit **M249 V7 effects by [cuppacodes](https://github.com/cuppacodes/audio-library/tree/main/packs/m249), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** and describe any edits.
