# Neuro8DynQ

An 8-band dynamic equalizer (VST3). Every band has its own detector and acts as a compressor or expander on a narrow part of the spectrum. Free, non-commercial, part of the Neuro plugin family.

![Neuro8DynQ](Neuro8DynQ-screenshot.png)

## Features

- Same 8 bands and graph as Neuro8Q. Bell and shelf bands can be dynamic, High/Low Pass bands are static.
- A band's **GAIN is its maximum effect**. The **RATIO** knob is bipolar: positive = Compress (acts above the threshold), negative = Expand (acts below it), around zero = ordinary static band.
- Per band: threshold, ratio, knee, attack and release. The detector is filtered at the band's frequency, so bands do not influence each other.
- The graph shows what the bands do right now, with the full dynamic range dashed.
- **STEREO** or **M/S** with a per-band target (Both / Mid / Side).
- **Internal or external sidechain** (the band filter stays in the detector, so a kick can duck 100 Hz of a synth).
- Zero latency. With all bands off or at 0 dB the output is bit-identical to the input.
- There is also a small hidden surprise at extreme ratios.

## Download

Get the latest build from the [Releases](../../releases) page: `Neuro8DynQ-VST3-win64-v0.1.0.zip`.
Unzip it and copy `Neuro8DynQ.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

For an external sidechain, pick the source in the Sidechain section of the plugin's track in Ableton, or Key Input in Pro Tools.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
