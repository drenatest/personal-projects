# PLAYTHING · The Studio Collection

[Explore the studio website](https://plaything-studio.dramaglobale202384.chatgpt.site/) · [Browse all 12 plug-ins](https://plaything-studio.dramaglobale202384.chatgpt.site/#collection) · [Plaything Central](#plaything-central)

I design music software for Mac. A question I keep coming back to is how much of a session a musician can preserve while trying a different sound. In RHYTHM-17, you can replace the whole drum kit and keep the groove. In PlayVocal, you can switch presets and keep the song’s key.

**Apple silicon · macOS 14 or later · AU and VST3**  
The PLAYTHING synthesizer also runs as a standalone app. The website is a preview, with audio examples and interactive product pages.

## Instruments and voice

| Product | Type | What it does |
| --- | --- | --- |
| [PLAYTHING](https://plaything-studio.dramaglobale202384.chatgpt.site/plaything/) | Polyphonic synthesizer | Blend three oscillators or play either of two sampled piano banks. Generate a patch and undo the last randomization. |
| [RHYTHM-17](https://plaything-studio.dramaglobale202384.chatgpt.site/rhythm-17/) | Drum machine | Sequence eight voices over 16 steps per bar. Swap a kit without losing the pattern, or route each voice to its own output. |
| [TALK!](https://plaything-studio.dramaglobale202384.chatgpt.site/voice/#talk) | Speech synthesizer and MIDI vocoder | Type a phrase and play it as a chord through a 12-band vocoder, or retrigger it as a pitched sample. |
| [PlayVocal](https://plaything-studio.dramaglobale202384.chatgpt.site/voice/#vocal) | Vocal tuning | Correct the pitch of a solo vocal and change its character while keeping the key, scale and register across presets. |

## Saturation and rack effects

| Product | Type | What it does |
| --- | --- | --- |
| [PlaySaturate](https://plaything-studio.dramaglobale202384.chatgpt.site/saturate/) | Multiband saturation | Split the signal into three or five bands. Choose tape, tube, diode or wavefolding for each band and set its drive and mix. |
| [PlayReverb](https://plaything-studio.dramaglobale202384.chatgpt.site/effects/#reverb) | Reverb | Shape early reflections independently of the decay in a room, plate or hall. |
| [PlayDelay](https://plaything-studio.dramaglobale202384.chatgpt.site/effects/#delay) | Stereo delay | Sync echoes to the session tempo, filter the repeats and duck them while the lead plays. |
| [PlayChorus](https://plaything-studio.dramaglobale202384.chatgpt.site/effects/#chorus) | Chorus | Layer modulated voices to widen a single take and add movement. |
| [PlayCrusher](https://plaything-studio.dramaglobale202384.chatgpt.site/effects/#crusher) | Bit crusher | Adjust bit depth and sample rate independently, then add jitter or dither to change the texture. |
| [PlayDrive](https://plaything-studio.dramaglobale202384.chatgpt.site/effects/#drive) | Distortion | Choose soft clipping, hard clipping or fuzz and blend clean bass back into the signal. |

## Studio tools

| Product | Type | What it does |
| --- | --- | --- |
| [PlayImport](https://plaything-studio.dramaglobale202384.chatgpt.site/tools/#import) | Audio import | Convert a recording to a 24-bit WAV, inspect its waveform and drag the result into a DAW. |
| [PlayKey](https://plaything-studio.dramaglobale202384.chatgpt.site/tools/#key) | Key and tempo analysis | Estimate key and BPM from a track or file, then copy the suggested key into PlayVocal. |

## Plaything Central

[Plaything Central](https://plaything-studio.dramaglobale202384.chatgpt.site/#details) is the companion Mac app for installing individual products and keeping them up to date. It manages the 12 plug-ins in the collection.

## Inside the studio website

On the [synth page](https://plaything-studio.dramaglobale202384.chatgpt.site/plaything/), the same seven notes play across eight patches so you can compare their attack and tone. The [drum page](https://plaything-studio.dramaglobale202384.chatgpt.site/rhythm-17/) shows how three grooves distribute hits across a bar. The [saturation demo](https://plaything-studio.dramaglobale202384.chatgpt.site/saturate/) shows where the crossover points move when you switch between three and five bands.

## Earlier development notes · RHYTHM-08 v0.6.6

For this build, I wanted to check both new variations and compatibility with existing presets.

| Local check | November 2026 result |
| --- | --- |
| Preset tests | 294 passed |
| VST3 output checks | 8 passed |
| Rendered variations | 140 rendered without clipping in this test |
| Legacy preset comparison | 259 presets were byte-identical to version 0.6.5 |

The byte comparison checks that saved preset data stayed unchanged. Testing sound and behavior inside a host is a separate step. Ableton Live integration was still untested at this checkpoint.

### Next checks at the time

Host compatibility, preset recall across sessions and audio behavior under more extreme control settings.
