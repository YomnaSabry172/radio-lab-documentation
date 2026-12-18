# AM Radio Receiver · Team 4

A do-it-yourself guide to the medium-wave AM radio we built, milestone by milestone, for **ELEG103 Analog & Digital Electronics** (Fall 2026, Cairo University).

**Live site:** https://yomnasabry172.github.io/radio-lab-documentation/

---

## What the radio is

| Milestone | Lab | What we built | Key results |
|---|---|---|---|
| **M1** | LAB2 | A hand-wound 75-turn coil and a 20–280 pF tuning capacitor (the tank), plus a germanium-diode envelope detector | f₀ = 873 kHz · Q = 27.32 · band 560 kHz – 2.10 MHz |
| **M2** | LAB3 | Board 1′: a two-stage 2N3904 common-emitter RF amplifier with a biased 1N4148 detector, fed by a six-turn link over M1's coil | Gain ×1201 / ×901 / ×701 at 531 kHz / 1 MHz / 1.6 MHz · 100 µV in → 90 mV detector rise |
| **M3** | LAB4 | Board 1′ soldered onto a dot board, plus an LM386 audio board driving an 8 Ω speaker | LM386 gain 200 (46 dB) · soldered board's operating point compared with M2 |
| **M4** | — | To be continued | — |

## What's on the site

- **Interactive 3D bench:** the generator, test loop, tank coil, board 1′, oscilloscope, audio board and speaker. Drag to rotate, switch the scope between TP1, TP2, TP3 and the speaker.
- **Signal chain:** what the signal looks like at each block, from the air to the speaker.
- **For each milestone:**
  - the circuit (clickable schematics);
  - hand predictions, with a bias calculator for M2;
  - build steps you can tick off;
  - every table we measured, with charts;
  - the challenges we met and how we worked round them.
- **Troubleshooting guide:** symptom → cause → fix cards, filterable by milestone.
- **Beyond radio:** where the same ideas show up in MRI, GPS, radio telescopes and hearing aids.

## Repository contents

```
index.html   the whole site: HTML, CSS, JavaScript and photos in one file
README.md    this file
```

The site is a single self-contained page: the photos are embedded in it, so there is no `images/` folder. It loads two things from the internet:

- [three.js r128](https://threejs.org/) from cdnjs, for the 3D bench. If it can't load, the rest of the page still works.
- The Sora and DM Mono fonts from Google Fonts.

## Viewing it locally

Download `index.html` and open it in any modern browser. No build step or server is needed.

## Updating the site

Edit `index.html`, then commit it to the `main` branch. GitHub Pages republishes it within a minute or two (**Settings → Pages**, source: `main` / root).

## Still to fill in

- M2 · Table 7: the tuned frequency, the loop distance for a 10 mV rise, and the potentiometer setting
- M3 · Table 5: the audio board's measured gain
- M3 · Table 6: stations heard

## Team 4

- **Yomna Sabry**
- **Saja Sadek**

Systems & Biomedical Engineering, Cairo University
ELEG103 Analog & Digital Electronics · Fall 2026 · Dr. Asem Alaa
