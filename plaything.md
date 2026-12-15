# PLAYTHING

[Explore the studio collection](https://plaything-studio.dramaglobale202384.chatgpt.site) · Music software for macOS

I design digital instruments and plug-ins around a practical question. How quickly can a musician find a sound, change it and return to it later?

## Instrument design

The synthesizer interface groups oscillator, filter, envelope and modulation controls on a hardware-inspired panel. The rhythm tools explore a related workflow, starting with a preset and generating variations while keeping older sounds reproducible.

## RHYTHM-08 · version 0.6.6

For this build, I wanted to check both new variations and compatibility with existing presets.

| Local check | November 2026 result |
| --- | --- |
| Preset tests | 294 passed |
| VST3 output checks | 8 passed |
| Rendered variations | 140 rendered without clipping in this test |
| Legacy preset comparison | 259 presets were byte-identical to version 0.6.5 |

The byte comparison checks that saved preset data stayed unchanged. Testing sound and behavior inside a host is a separate step. Ableton Live integration was still untested at this checkpoint.

## Next checks

Host compatibility, preset recall across sessions and audio behavior under more extreme control settings.
