# Strawberry and EasyEffects

We used Strawberry for music playback and EasyEffects for system playback equalization on an Arch-based Omarchy desktop. Both applications were installed from the official Arch repositories. Our tested versions were Strawberry 1.2.31 and EasyEffects 8.3.0, with LSP LV2 1.2.35 and Calf 0.90.9 providing additional effects.

## Keep the folder arrangement

Music libraries can be shown from embedded artist and album tags, or browsed by their actual folders. Strawberry's Artists and Albums collection pages are metadata views. To follow a collection whose folder names are organized deliberately, use Strawberry's **Files** browser and navigate the intended music root. That lets you browse the existing hierarchy without moving, renaming or retagging files.

## Start with a neutral equalizer

The saved **Flat 10-Band** output preset used ten bands per stereo channel, all at **0 dB**:

| Band | Frequency |
|---:|---:|
| 1 | 31.5 Hz |
| 2 | 63 Hz |
| 3 | 125 Hz |
| 4 | 250 Hz |
| 5 | 500 Hz |
| 6 | 1 kHz |
| 7 | 2 kHz |
| 8 | 4 kHz |
| 9 | 8 kHz |
| 10 | 16 kHz |

The flat preset is a neutral starting point, not a bass boost. EasyEffects also offers a Calf Bass Enhancer, but it was available outside the active effect chain. Open the output Equalizer to adjust bands; use global bypass to compare the processed signal with the unprocessed sound.

## Verify the route and know the limits

Our test linked a stereo playback stream into the EasyEffects output sink, through the equalizer, and onward to both channels of the selected analog output. The temporary test stream passed through that path. Strawberry's player opened normally and was assigned a collection root; its Files browser is the way to preserve an existing folder hierarchy when choosing music.

The tested audio route is evidence for that setup, not a guarantee that every codec or every sound card will work the same way. Our installed system included FFmpeg decoders for AAC, MP3, FLAC, Opus and Vorbis, but the internal audit did not test every format in Strawberry. Check actual playback in the chosen player instead of inferring support from a package name alone.
