# Letter Portrait Studio

Turn any photo into an interactive typographic portrait made of thousands of words.

**Live Demo:** [https://letter-portrait-studio.vercel.app/](https://letter-portrait-studio.vercel.app/)

---

## Features

- **Upload Any Photo**: Drag-and-drop or upload any `JPG`, `PNG`, or `WebP` image directly in your browser (100% client-side — your photos never leave your device).
- **Choose Your Text**:
  - **I Love You** across 35+ world languages
  - **Happy Birthday** across 24+ world languages
  - **Custom Text** — enter any name, phrase, quote, or multi-line message
- **Choose How Many Times**: Set your exact target count (`200` to `25,000`, default `7,777`) and the grid automatically tunes its resolution to match.
- **Interactive Exploration**:
  - **Hover / Tap** any part of the portrait to highlight that exact phrase and reveal its language, native script, and pronunciation.
  - **Scroll / Pinch** to zoom smoothly into individual letters, and **drag** to pan around.
  - **5-second cinematic zoom-out intro** from a single phrase to the full portrait.
- **Styles & Export**: Switch between **Black & White** and **Original Color**, tune contrast/brightness, and export as a high-resolution **PNG**.

## Run Locally

No build tools or dependencies required — it's a single static `index.html` file:

```bash
git clone https://github.com/010pra/letter-portrait-studio.git
cd letter-portrait-studio
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

## License

[MIT](LICENSE) — free to use, remix, and share. If you like this project, consider giving it a ⭐!
