# Linux audio routing: follow the sound all the way out

## What we learned

An application can show that audio is playing while the speakers stay silent. Playback in the browser or music player proves only that the application is producing a stream; the stream still has to travel through the desktop audio server, the selected output, and the physical connection to the speakers.

In our troubleshooting, changing software volume controls alone did not establish that sound was reaching the intended speaker connection. A short test sound helped confirm the output path. This was a useful correction to our early assumption that visible software playback meant the physical setup was working.

## A practical check

1. Play a short test sound at a modest volume and make sure the source application is not muted.
2. In the desktop sound controls, select the intended output device and analog port. Confirm that the output is not muted and that its level is reasonable.
3. Check the application's own output stream. If an effects processor is in use, confirm that the stream is routed into its playback sink and that the processor sends it onward to the selected device.
4. Check the physical cable, speaker input and speaker power. A different analog jack may be a different route even when the software device name looks right.
5. Listen at the speakers while the test is playing. A moving meter is useful evidence, but it cannot replace this final check.

## Keeping the signal path understandable

PipeWire and WirePlumber can route streams between applications, effects and hardware outputs. An effects application such as EasyEffects can sit in that path. If sound disappears after enabling an effect, compare with the processor's bypass control and confirm that the playback stream is connected to the effect output.

Change one control at a time. Avoid turning every level close to maximum: that can make distortion or sudden loud sound more likely without fixing a wrong route. Once a known-good device and connection are working, preserve that route while adjusting tone or application volume.

These checks describe the path we verified; device names, controls and available ports differ between Linux distributions and hardware.
