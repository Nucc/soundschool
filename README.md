# Chord Room

A piano practice page in one HTML file, in English, Italian and Hungarian, with each language's note names (C D E · Do Re Mi · C D E … H, B).

- **Chords** (`#chords`): pick a root and chord type to see the keys on a keyboard and hear the chord, with its variations, inversions and the chords of the key (tonic, subdominant, dominant). Play chords from the computer keyboard (1–7, T, S, D) and build a sequence to play back.
- **Scales** (`#scales`): type or pick a scale (major, natural, harmonic and melodic minor, pentatonics, blues and modes) to see which keys to press, with right- or left-hand fingering. Practise it by tapping the keys up and down, and learn the patterns that link scales: step recipe, matching halves, one-note differences, relative keys, key signature, neighbours on the circle of fifths and fingering groups.
- **Frequency** (`#frequency`): an interval and roughness explorer for learning harmony. Sweep or drag the ratio between two tones, hear them together, and see where they land on the Plomp–Levelt roughness curve, with their combined waveform, the beat rate, a harmonics ladder showing which harmonics line up or rub, and the just intervals ranked from smooth to rough at the chosen root and timbre. A "Just or piano?" keyboard and list play each interval and the major, minor and dominant seventh chords in just tuning, piano tuning, or one after the other, with how many cents the piano is off and how fast it beats.

## Run it

Live at **https://nucc.github.io/soundschool/** (`#scales` for the Scales page, `#frequency` for the Frequency page). Every push to `main` publishes it again through GitHub Pages (`.github/workflows/pages.yml`).

To run it locally, open `index.html` in a browser. Nothing to build or install; fonts load from Google Fonts and sound is made with the Web Audio API. Choices (language, key, scale, sequence) are remembered in the browser's local storage.
