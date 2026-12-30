<!-- Generated from tracks.json by sound-design/scripts/library.py -->
# Audio library

Download the WAV for editing or play the MP3. Use WAV for loops. Use the [JSON catalog](catalog.json) for direct URLs, format, duration and credit.

## Credit

Audio and its accompanying recipes are offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) by **cuppacodes** to the extent rights are held. See [LICENSE](LICENSE). Keep the credit and license link, link the original where practical, and describe any changes. Here is a sample credit for an edited clip.

> Door hinge by [cuppacodes](https://github.com/cuppacodes/audio-library/blob/main/studio/hinge.wav), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Trimmed and pitch-shifted.

The [synthesizer and sound-design skill](https://github.com/cuppacodes/sound-design) are available separately under GPLv3. The [FiveM builder](https://github.com/cuppacodes/fivem-audiobuild) can package mono one-shots.

## Local neural synthesis and scene processing

V6 starts with a local [MOSS-SoundEffect v2](https://huggingface.co/OpenMOSS-Team/MOSS-SoundEffect-v2.0) generation from text. Download the JSON and its source WAV together. Recreate or edit the mix on CPU with the [V6 replay guide](https://github.com/cuppacodes/sound-design/blob/main/references/neural.md).

| Sound | Duration | Channels | Listen | Download | Recipe |
| --- | ---: | --- | --- | --- | --- |
| Interior door with latch and stop · V6 | 2.92 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/door_v6.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/door_v6.wav) | [JSON](neural/door_v6.json) / [source](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/door_v6.source.wav) |
| Rapid mallard calls · V6 | 3.47 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/duck_v6.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/duck_v6.wav) | [JSON](neural/duck_v6.json) / [source](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/duck_v6.source.wav) |
| Outdoor handgun report · V6 | 3.25 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/gunshot_v6.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/gunshot_v6.wav) | [JSON](neural/gunshot_v6.json) / [source](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/gunshot_v6.source.wav) |
| Worn wooden door hinge · V6 | 3.02 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/hinge_v6.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/hinge_v6.wav) | [JSON](neural/hinge_v6.json) / [source](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/hinge_v6.source.wav) |
| Two isolated duck quacks · V6 | 1.96 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/mallard_v6.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/mallard_v6.wav) | [JSON](neural/mallard_v6.json) / [source](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/mallard_v6.source.wav) |
| Rifle report across a valley · V6 | 3.83 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/rifle_v6.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/rifle_v6.wav) | [JSON](neural/rifle_v6.json) / [source](https://raw.githubusercontent.com/cuppacodes/audio-library/main/neural/rifle_v6.source.wav) |

## Procedural engine

Render a recipe with `python scripts/synth.py render file.json -o take.wav` in the skill folder. For a moving FiveM emitter, remove each layer's `travel` (V3 uses `speed`, set it to zero) and render with `--mono`. V3 through V5 enforce scratch mode and need no profiles. The V2 car, bike, duck, hinge, gunshot and siren use spectral measurements of the corresponding [studio clips](studio) by cuppacodes. The engine synthesizes the tones and noise locally, then adds a physical model and spatial processing. Earlier mono recipes remain available below.

| Sound | Duration | Channels | Listen | Download | Recipe |
| --- | ---: | --- | --- | --- | --- |
| Mallard calling three times · V5 | 1.90 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck_v5.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck_v5.wav) | [JSON](procedural/duck_v5.json) |
| Shot with open-air echoes · V5 | 2.48 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot_v5.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot_v5.wav) | [JSON](procedural/gunshot_v5.json) |
| Hinge with latch and stop · V5 | 2.28 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge_v5.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge_v5.wav) | [JSON](procedural/hinge_v5.json) |
| V8 revs from idle · V4 | 4.60 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/car_v4.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/car_v4.wav) | [JSON](procedural/car_v4.json) |
| Mallard double call · V4 | 1.06 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck_v4.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck_v4.wav) | [JSON](procedural/duck_v4.json) |
| Outdoor report and echoes · V4 | 1.72 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot_v4.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot_v4.wav) | [JSON](procedural/gunshot_v4.json) |
| Two worn hinges · V4 | 2.47 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge_v4.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge_v4.wav) | [JSON](procedural/hinge_v4.json) |
| Inline four on the road · V4 | 4.10 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/motorbike_v4.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/motorbike_v4.wav) | [JSON](procedural/motorbike_v4.json) |
| Street siren pass · V4 | 5.60 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/siren_v4.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/siren_v4.wav) | [JSON](procedural/siren_v4.json) |
| V8 throttle and overrun · V3 | 4.60 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/car_v3.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/car_v3.wav) | [JSON](procedural/car_v3.json) |
| Two duck calls · V3 | 1.06 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck_v3.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck_v3.wav) | [JSON](procedural/duck_v3.json) |
| Outdoor gunshot · V3 | 1.72 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot_v3.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot_v3.wav) | [JSON](procedural/gunshot_v3.json) |
| Worn door hinge · V3 | 2.47 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge_v3.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge_v3.wav) | [JSON](procedural/hinge_v3.json) |
| Inline four pass · V3 | 4.10 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/motorbike_v3.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/motorbike_v3.wav) | [JSON](procedural/motorbike_v3.json) |
| Passing siren · V3 | 5.60 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/siren_v3.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/siren_v3.wav) | [JSON](procedural/siren_v3.json) |
| V8 rev and overrun · V2 | 4.75 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/car_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/car_v2.wav) | [JSON](procedural/car_v2.json) |
| Mallard quack · V2 | 0.63 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck_v2.wav) | [JSON](procedural/duck_v2.json) |
| Outdoor gunshot · V2 | 1.24 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot_v2.wav) | [JSON](procedural/gunshot_v2.json) |
| Door hinge · V2 | 1.67 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge_v2.wav) | [JSON](procedural/hinge_v2.json) |
| Steel strike · V2 | 1.28 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/metal_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/metal_v2.wav) | [JSON](procedural/metal_v2.json) |
| Motorbike pass · V2 | 5.28 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/motorbike_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/motorbike_v2.wav) | [JSON](procedural/motorbike_v2.json) |
| Rain on glass · V2 · loop | 8.70 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/rain_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/rain_v2.wav) | [JSON](procedural/rain_v2.json) |
| Street siren · V2 | 4.72 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/siren_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/siren_v2.wav) | [JSON](procedural/siren_v2.json) |
| Vocal exhale · V2 | 1.18 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/vowel_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/vowel_v2.wav) | [JSON](procedural/vowel_v2.json) |
| Wind through branches · V2 · loop | 9.80 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/wind_v2.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/wind_v2.wav) | [JSON](procedural/wind_v2.json) |
| V8 throttle blip | 4.10 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/car.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/car.wav) | [JSON](procedural/car.json) |
| Duck call | 0.43 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/duck.wav) | [JSON](procedural/duck.json) |
| Single report | 1.06 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/gunshot.wav) | [JSON](procedural/gunshot.json) |
| Worn door hinge | 1.20 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/hinge.wav) | [JSON](procedural/hinge.json) |
| Metal strike | 1.50 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/metal.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/metal.wav) | [JSON](procedural/metal.json) |
| Motorbike acceleration | 4.60 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/motorbike.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/motorbike.wav) | [JSON](procedural/motorbike.json) |
| Steady rain · loop | 6.00 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/rain.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/rain.wav) | [JSON](procedural/rain.json) |
| Emergency siren | 4.65 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/siren.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/siren.wav) | [JSON](procedural/siren.json) |
| Breathy vowel | 1.04 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/vowel.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/vowel.wav) | [JSON](procedural/vowel.json) |
| Wind in leaves · loop | 7.00 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/wind.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/procedural/wind.wav) | [JSON](procedural/wind.json) |

## Sound plugin and editing

These earlier clips were generated with Sound, then edited. They are separate from the procedural renders.

| Sound | Duration | Channels | Listen | Download | Recipe |
| --- | ---: | --- | --- | --- | --- |
| Car rev | 4.94 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/car.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/car.wav) | — |
| Duck quack | 0.68 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/duck.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/duck.wav) | — |
| Single gunshot | 0.80 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/gunshot.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/gunshot.wav) | — |
| Door hinge | 1.97 s | Mono | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/hinge.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/hinge.wav) | — |
| Motorbike pass | 5.74 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/motorbike.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/motorbike.wav) | — |
| Piano and drums | 9.28 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/piano_drums.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/piano_drums.wav) | — |
| Police siren | 4.63 s | Stereo | [MP3](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/siren.mp3) | [WAV](https://raw.githubusercontent.com/cuppacodes/audio-library/main/studio/siren.wav) | — |
