# Audio visualiser (p5.js)

A music visualiser I built in p5.js for the Introduction to Programming module at Goldsmiths (2021–22). It plays a track and draws it live in nine visualisations, which you switch between with the keyboard.

The sound is analysed with p5.sound's `FFT`:

- `analyze()` gives the amplitude of 1024 frequency bins.
- `waveform()` gives the raw waveform.
- `getEnergy()` gives the energy in named bands (bass, mid, treble).

## Visualisations

| Key | Visualisation | File |
| --- | --- | --- |
| 1 | Frequency spectrum (bars) | `spectrum.js` |
| 2 | Waveform | `wavepattern.js` |
| 3 | Needle meters for each frequency band | `needles.js` |
| 4 | Triangle spectrum | `triangleSpectrum.js` |
| 5 | Circular waveform | `circularWavePattern.js` |
| 6 | Optical wave pattern | `opticalWavepattern.js` |
| 7 | Sound bars | `soundbar.js` |
| 8 | Lines | `lines.js` |
| 9 | Circular waveform with particles | `circularWavePatternAndParticles.js` |

The spectrum, waveform and needles came with the module's case-study template. I wrote the other six, along with the extended menu.

## Structure

- `sketch.js`: loads the track, sets up the FFT and registers each visualisation.
- `visualisations.js`: a small registry. Each visualisation is a constructor with a `name` and a `draw()`, so adding one means adding one file and one `vis.add(...)` line.
- `controlsAndInput.js`, `playbackButton.js`: the on-screen menu, the play/pause button, and keyboard and mouse input.

## Run it

Browsers block audio from `file://`, so serve the folder:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

Controls:
- Click the play button to start or pause the track.
- **Space** shows or hides the menu.
- **1–9** switch between visualisations.

## Tests

There is no automated test suite. These are real-time p5.js drawings, so I checked them by watching them.

## Credits

The case-study template and the sample track `assets/stomper_reggae_bit.mp3` were provided by the Goldsmiths module. [p5.js](https://p5js.org) and p5.sound are included in `lib/`.
