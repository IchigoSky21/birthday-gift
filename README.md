# 🎂 Birthday Card Generator

![HTML5](https://img.shields.io/badge/HTML5-Static_App-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Animations-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

An interactive birthday card experience built as a single-page static web application. Enter a recipient's name and age, then reveal a personalized animated card with a randomized soft/organic visual theme, royalty-free background music, sound effects, confetti, and a downloadable PNG version.

## 🌐 Live Demo

**[Open the Birthday Card Generator](https://ichigosky21.github.io/birthday-gift/)**

## ✨ Features

- **Personalized greeting** — Generates the birthday card from the recipient's name and age.
- **Five randomized soft/organic themes** — Honey Mint, Lavender Bloom, Blush Petal, Sage Garden, and Peach Sunset.
- **Interactive door sequence** — Unlock the card through an animated door-and-key interaction, styled with soft rounded "blob" shapes.
- **Age-based badge** — Displays the recipient's age as an organic medal-style badge with a gentle wobble animation.
- **Dynamic celebration effects** — Rounded confetti and floating key emojis are generated during the experience.
- **Three message variations** — One of three greeting styles (warm & heartfelt, cheerful & playful, sincere & reflective) is picked at random for each card, in both the on-screen note and the downloaded image.
- **Background music player** — Randomly selects one bundled royalty-free track and provides play/pause, progress, and seeking controls.
- **Web Audio UI sounds** — Generates short interaction sounds with the Web Audio API instead of additional sound-effect files.
- **Save as PNG** — Uses `html2canvas` to capture the generated card as a square image.
- **Responsive interface** — Tested at 360px (mobile) through 1440px (desktop) with no layout overflow.
- **Keyboard-friendly controls** — Interactive controls include keyboard handling and ARIA labels in the interface.

## 🎬 User Flow

```text
Enter name & age
       ↓
Create personalized card
       ↓
Random theme + music selected
       ↓
Unlock the animated door
       ↓
Birthday badge + celebration effects
       ↓
Reveal the birthday message
       ↓
Play music or save the card as PNG
```

## 🎨 Visual Themes

The application currently contains five soft, pastel-toned themes. Each theme changes the accent, background, medal, and door colors:

| Theme | Style |
|---|---|
| **Honey Mint** | Cream background, warm honey accent, soft mint door |
| **Lavender Bloom** | Soft lavender background with purple/pink accents |
| **Blush Petal** | Soft pink background with rose/peach accents |
| **Sage Garden** | Soft sage-green background with lime/cyan accents |
| **Peach Sunset** | Soft peach background with orange/rose accents |

A theme is selected randomly when the card is created.

## 🎵 Background Music

The playlist uses royalty-free tracks (Pixabay Music license — free for commercial/public use, no attribution required). Current playlist defined in `index.html`:

| Track | Artist | File |
|---|---|---|
| Happy Birthday I | Sub Clair | `birthday-1.mp3` |
| Happy Birthday II | Sub Clair | `birthday-2.mp3` |
| Birthday | Sub Clair | `birthday-3.mp3` |
| Birthday | Atlas Audio | `birthday-4.mp3` |
| Happy Birthday | Andriih | `birthday-5.mp3` |

The application randomly selects a track when a new card is generated. Music playback starts from the beginning (`startAt: 0`) after the interactive door is opened, subject to browser autoplay policies.

> ⚠️ **Known issue:** `birthday-4.mp3` is referenced in the `PLAYLIST` array but is not currently present in this repository. When it is randomly selected (~1 in 5 card generations), the music fails to play silently (no audio, no visible error). Upload `birthday-4.mp3` to the repository root to fix this — see the attached files from the assistant.

## 🖼️ Saving the Card

After the birthday message is revealed, the **Save as photo** action captures the card using `html2canvas` and generates a square (1080×1080) PNG file named using the recipient's name.

Because `html2canvas` is loaded from jsDelivr, an internet connection may be required for the image-export feature if the library has not already been cached by the browser.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure and semantic markup |
| CSS3 | Layout, responsive styling, organic/soft themes, glassmorphism, and animations |
| Vanilla JavaScript | Application logic, personalization, randomization, audio controls, and interactions |
| Web Audio API | Short UI sound effects |
| html2canvas 1.4.1 | Client-side PNG capture |
| Google Fonts | Fredoka and Karla typefaces |

There is **no package manager or build step**. The application is designed to run directly as a static website.

## 📁 Project Structure

```text
birthday-gift/
├── index.html          # Complete application: HTML, CSS, and JavaScript
├── birthday-1.mp3       # Bundled royalty-free track (Sub Clair)
├── birthday-2.mp3       # Bundled royalty-free track (Sub Clair)
├── birthday-3.mp3       # Bundled royalty-free track (Sub Clair)
├── birthday-4.mp3       # Bundled royalty-free track (Atlas Audio) — currently missing, see Known issue
├── birthday-5.mp3       # Bundled royalty-free track (Andriih)
└── README.md            # Project documentation
```

## 🚀 Running Locally

Clone the repository:

```bash
git clone https://github.com/IchigoSky21/birthday-gift.git
cd birthday-gift
```

Then open `index.html` in a modern browser.

For the most reliable behavior—especially when testing external CDN resources—serve the directory through a local HTTP server instead of relying on a `file://` URL.

For example, with Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## 🎵 Adding or Replacing Music

The playlist is defined directly in `index.html`:

```javascript
const PLAYLIST = [
  { file: 'birthday-1.mp3', title: 'Happy Birthday I', artist: 'Sub Clair', startAt: 0 },
  { file: 'your-song.mp3',  title: 'Your Song',        artist: 'Artist Name', startAt: 0 }
];
```

Place the corresponding audio file next to `index.html`, then add it to the `PLAYLIST` array. Prefer music licensed for public/commercial redistribution (e.g. Pixabay Music, YouTube Audio Library) since this project is public.

## 💌 Editing the Messages

The three variations live in the `MESSAGES` array in `index.html`. Use `{name}` and `{age}` as placeholders:

```javascript
const MESSAGES = [
  { greeting: '{name}, 생일 축하해! 🎉', body1: '...', body2: 'Turning {age} is ...',
    closing: '...', signoff: 'Happy birthday, {name}! 🎂💛', short: '...' }
];
```

`short` is the condensed line used in the downloadable PNG. Add or remove entries freely; a random one is chosen per card.

## ♿ Accessibility & Compatibility

The interface includes keyboard interactions for key and music controls, ARIA labels for relevant interactive elements, and responsive layouts for smaller screens — verified with no horizontal overflow from 360px to 1440px wide.

The project targets modern desktop and mobile browsers with support for standard HTML5, CSS3, JavaScript, Web Audio API, and client-side canvas rendering.

## 📌 Current Limitations

- The application is intentionally a static, client-side experience; there is no backend, database, or user account system.
- `birthday-4.mp3` is missing from the repository (see Known issue above) — one of five random song picks currently fails silently.
- Background music depends on the bundled audio assets and browser media policies.
- The PNG export depends on the `html2canvas` CDN resource being available.
- Birthday messages come from a fixed set of three templates (`MESSAGES` in `index.html`); only the recipient's name and age are customizable.
- The project does not currently include an open-source license file.

## 🤝 Contributing

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Make and test your changes.
4. Commit your changes.
5. Push the branch and open a pull request.

When contributing, please keep the project lightweight and preserve its static, dependency-free architecture where practical.

## 📄 License

No `LICENSE` file is currently included in this repository for the source code. Bundled audio tracks are sourced under the Pixabay Content License (free for commercial/public use, no attribution required) — see [Pixabay's license terms](https://pixabay.com/service/license-summary/) for details.

---

<div align="center">

**Made with ❤️ by [IchigoSky21](https://github.com/IchigoSky21)**

🎂 *A small interactive way to make someone's birthday a little more memorable.* 🎂

</div>
