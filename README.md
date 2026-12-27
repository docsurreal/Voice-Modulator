# Voice Modulator

A browser-based text-to-speech playground with voice selection, real AM, FM and filter effects, looping, a musical tone keyboard, and a live waveform.

Built as a standalone HTML, CSS, and JavaScript project by **Doc Surreal**.

**[Live demo](https://docsurreal.github.io/Voice-Modulator/)**

## Features

- **Studio voices:** Six English voices generated in the page as real audio, so they can be modulated and measured.
- **Browser voices:** Your browser's own voices, grouped by language and region.
- **Speech controls:** Adjust speaking rate, pitch, and volume.
- **Real modulation (studio voices):** An oscillator varies loudness (AM) or speed and pitch (FM), with adjustable shape, speed and depth. Filter Mod is a low-pass filter. All of them can be changed while the voice speaks.
- **30 modulation patterns:** Presets from Doc Surreal's Dual Bank Audio Synthesizer.
- **Looping playback:** Repeat speech until stopped.
- **Musical notes:** Play notes C through C5 with Web Audio oscillators.
- **Live waveform:** For studio voices and notes, the p5.js wave is drawn from the actual audio signal through an `AnalyserNode`.
- **Responsive interface:** Dark-themed single-page layout.

## Getting started

No build step, package installation, or backend is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/docsurreal/Voice-Modulator.git
   cd Voice-Modulator
   ```

2. Open `index.html` in a modern browser. You can also serve the directory with a simple static file server:

   ```bash
   python3 -m http.server 8000
   ```

   Then visit `http://localhost:8000`.

3. Enter text, select an available voice, change the controls, and select **Speak**. Use **Stop** to cancel playback or **Loop** to repeat it.

> **Note:** The page loads p5.js, Lucide icons and meSpeak from CDNs, so those assets require an internet connection unless you host them locally.

## Technologies

| Technology | Purpose |
| --- | --- |
| HTML, CSS, JavaScript | Interface and application logic |
| Web Speech API (`speechSynthesis`) | Browser-provided text-to-speech voices |
| Web Audio API | Voice playback, AM/FM modulation, filter, notes, and signal analysis |
| [meSpeak](https://www.masswerk.at/mespeak/) (eSpeak) | Studio voices, run in a Web Worker |
| [p5.js](https://p5js.org/) | Interactive waveform animation |
| [Lucide](https://lucide.dev/) | Interface icons |

## Usage notes and limitations

- This project **synthesizes spoken text**. It does **not** currently process microphone input or modify a live person's voice.
- Available voices and speech quality depend on the browser and operating system.
- Studio voices are English only and sound robotic. They need a download of about 1 MB on first load.
- Browsers do not give pages access to the audio of their own voices. For those voices the modulators and filter are switched off, and the waveform is **estimated**: loudness comes from the letters in the text, and the browser's word events keep it in time. Voices that send no word events run on estimated timing.
- Speech synthesis behavior, including voice availability and boundary events, may vary across browsers.
- The page is intended as a creative experiment; automated cross-browser testing has not been established.

## Project structure

```text
Voice-Modulator/
├── index.html      # Interface, styling, and application code
├── README.md       # Project documentation
└── LICENSE         # MIT License
```

## License

This project is licensed under the [MIT License](LICENSE). Copyright © 2026 Doc Surreal.

meSpeak is loaded from a CDN, is not included in this repository, and is licensed under the GNU GPL. Third-party libraries and browser APIs remain subject to their respective terms and licenses.
