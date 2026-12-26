# 🌹 Roses (Love You)

> **A multilingual "I love you" rose — an interactive 3D web experience powered by Three.js.**

A romantic, single-page web experience that blooms a glowing, particle-built rose while thousands of **"I love you"** phrases in **71 languages** orbit around it. Fully responsive, touch-friendly, and customizable with a personal name and message.

---

## ✨ Features

- 🌹 **Procedural 3D Rose** — petals generated mathematically from layered cupped geometry, assembled from thousands of glowing particles
- 🌍 **71 Languages** — "I love you" rendered in native scripts from Arabic to Welsh, each drawn into a live text atlas
- ✨ **Animated Starfield** — custom GLSL shaders with twinkling, colour-varied stars
- 💫 **Cinematic Timeline** — fade-in → bloom → particle explosion → finale, scrub-able in real time
- 💌 **Personalization** — set a recipient's name and a personal message; the rose blooms around them
- 📱 **Mobile-First** — adaptive quality, high-DPI aware, safe-area aware, touch controls
- ⚙️ **Live Controls** — Apply, Replay, Pause, and a timeline scrubber

---

## 🚀 Live Demo

Open the experience directly:

```
roses (love you).html
```

Or serve it locally:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/roses%20(love%20you).html
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| 3D Rendering | Three.js r128 (WebGL) |
| Shaders | Custom GLSL (starfield) |
| Text Atlas | HTML5 Canvas 2D |
| Styling | Pure CSS (glassmorphism) |
| Scripting | Vanilla JavaScript (ES5-compatible) |

No build step, no dependencies to install — just one self-contained HTML file.

---

## 🎮 How to Use

1. Open `roses (love you).html` in any modern browser (Chrome, Safari, Firefox, Edge).
2. Tap the **⚙** button to reveal the control panel.
3. Enter a **Recipient** name and a **Personal message**.
4. Press **Apply** — the rose re-blooms with your words.
5. Use **Replay**, **Pause**, or the **scrubber** to control the animation timeline.

---

## 🧩 Customization

All configuration lives at the top of the `<script>` block:

```js
const TIMELINE = {
  fadeIn:        1.8,
  bloomStart:    1.2,
  bloomEnd:     11.5,
  explodeStart: 15.0,
  explodeEnd:   21.0,
  total:        30.0
};
```

- Add or remove languages in the `LANGUAGES` array.
- Tune the rose shape in `PETAL_LAYERS`.
- Adjust particle density via `PETAL_PARTICLES` and `CORE_PARTICLES`.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

---

## 👤 Author

**ZORO-PLAYZ**

- GitHub: [@ZORO-PLAYZ](https://github.com/ZORO-PLAYZ)

---

<p align="center">
  Made with 💗 and a little bit of math.
</p>
