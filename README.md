# 📞 DTMF Tone Recognizer

A browser-based DTMF (touch-tone) decoder. It listens through your microphone, or through a built-in test keypad, and identifies which phone key was pressed in real time. It uses the Goertzel algorithm and runs as a single HTML file with no libraries or build step.

**Live demo:** https://sarthakgawai84.github.io/DTMF-Tone-Recognizer

## Features

- Real-time decoding of all 16 DTMF keys (0–9, A–D, *, #)
- Test keypad that works without a microphone (audio loops straight into the decoder)
- Live bar chart of the 8 DTMF frequency energies (697–1633 Hz)
- Confidence meter and adjustable noise gate (dBFS)
- Detected-sequence history with a Clear button
- Responsive layout with light and dark theme support

## How DTMF works

Each key press plays two tones at once, one from a low group and one from a high group.

| | 1209 Hz | 1336 Hz | 1477 Hz | 1633 Hz |
|---|:---:|:---:|:---:|:---:|
| **697 Hz** | 1 | 2 | 3 | A |
| **770 Hz** | 4 | 5 | 6 | B |
| **852 Hz** | 7 | 8 | 9 | C |
| **941 Hz** | * | 0 | # | D |

## How detection works

1. Audio is captured in 4096-sample windows (about 85 ms at 48 kHz) and polled every 20 ms.
2. DC offset is removed and a Hann window is applied to reduce spectral leakage.
3. The Goertzel algorithm measures power at the 8 exact DTMF frequencies.
4. A key is accepted only if all of these checks pass:
   - The signal is above the noise gate.
   - Each group has one clear winner, at least 8 dB above the runner-up.
   - Twist (level difference between the two tones) is within limits.
   - The two tones carry at least 60% of the signal power, which rejects speech and noise.
   - Second harmonics are at least 15 dB below the fundamentals.
5. The same key must be seen in 3 consecutive frames, and it re-arms after 3 invalid frames. This allows repeated digits like "55".

## Usage

1. Open `index.html` in a browser (or use the live demo).
2. **Try it without a mic:** tap any key on the test keypad.
3. **Use the mic:** tap **Start Listening**, allow microphone access, then play DTMF tones near the mic.
4. Adjust the **noise gate** if keys are missed (lower the value) or noise is picked up (raise it).

> Microphone access requires **https** or **localhost**. Opening the file directly may block the mic, but the test keypad still works.

## Run locally

```bash
git clone https://github.com/sarthakgawai84/DTMF-Tone-Recognizer.git
cd DTMF-Tone-Recognizer
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy with GitHub Pages

1. Push `index.html` to the `main` branch.
2. Go to **Settings → Pages**.
3. Choose branch `main`, folder `/ (root)`, and save.

## Tech stack

- HTML, CSS, JavaScript
- Web Audio API (`AnalyserNode`, `OscillatorNode`)
- Goertzel algorithm

## Project structure

```
DTMF-Tone-Recognizer/
├── index.html
└── README.md
```

## License

MIT. Free to use and modify.
