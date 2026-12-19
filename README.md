# Talking bass wavetables (free, 8 tables)

Eight vowel wavetables for **Vital, Serum / Serum 2, Surge XT, Bitwig and Phase Plant**. Sweep the wavetable position and the
bass "says" its name: *yoi*, *wow*, *ah-oh-oo*. Made by Vowelwave.

![Formant tracks of the "yoi" table, frame 1 to 64](img/yoi.png)

*The "yoi" table: the three vocal formants (bright lines) move from "ee" to "aw" to "ih" across the 64 frames.*

## Download

- Everything: green **Code** button → *Download ZIP*, or `git clone https://github.com/mlaass/talking-bass-wavetables`
- `wav/`: 64 frames × 2048 samples, 32-bit float, with Serum's frame-size marker. Drag onto Vital's oscillator, or load in
  Serum / Serum 2 / Phase Plant.
- `wt/`: the same tables as `.wt` for Surge XT and Bitwig (Polymer, Grid). Written by our own code and read back to check them.
- `preview/`: an MP3 of each table played as a bass line.

## The tables

| Table | Vowels (frame 1 → 64) | Formants | Preview |
|---|---|---|---|
| yoi | ee → aw → ih | ![](img/yoi.png) | [mp3](preview/yoi.mp3) |
| wow | oo → ah → oo | ![](img/wow.png) | [mp3](preview/wow.mp3) |
| ah-oh-oo | ah → aw → oo | ![](img/ah-oh-oo.png) | [mp3](preview/ah-oh-oo.mp3) |
| ee-ah | ee → ah | ![](img/ee-ah.png) | [mp3](preview/ee-ah.mp3) |
| oo-ee | oo → ee | ![](img/oo-ee.png) | [mp3](preview/oo-ee.mp3) |
| eh-er | eh → er | ![](img/eh-er.png) | [mp3](preview/eh-er.mp3) |
| yoi-growl | yoi, saturating harder toward the end | ![](img/yoi-growl.png) | [mp3](preview/yoi-growl.mp3) |
| wow-growl | wow, saturating harder toward the end | ![](img/wow-growl.png) | [mp3](preview/wow-growl.mp3) |

## How to use them

Play bass notes around C1–C3 (the vowels are tuned for C2). Put an LFO or an envelope on wavetable position so the table
moves from its first frame to its last. Add a little unison and a low-pass filter. For a growl, drive the filter.

Step-by-step for Vital: https://vowelwave.netlify.app/talking-bass-vital/?utm_source=github-own&utm_medium=content&utm_campaign=020-talking-bass-tables

## How they are made

A source-filter model in Python: a band-limited buzz shaped by three vocal formants taken from the published
Peterson & Barney (1952) vowel measurements. Every frame is checked afterwards: the measured F1/F2 must match the target vowel.

## Licence

Free and royalty-free for use in your music, commercial releases included. Please don't resell or repackage the tables
themselves (alone or inside another sample or preset pack); link here instead.

## The full pack

48 tables with one Vital preset per table (macro 1 = vowel, macro 2 = growl) and an audio preview of each, $12 pre-order:
https://vowelwave.netlify.app/?utm_source=github-own&utm_medium=content&utm_campaign=020-talking-bass-tables

---

Vowelwave is a brand of Top Focus LLC. Not affiliated with Vital Audio, Xfer Records, Surge Synth Team, Bitwig or Kilohearts.
