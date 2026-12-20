# Contributing to Interactive 3D Engineering & CS Learning Hub

Thank you for helping make visual and interactive engineering education easier to discover for students worldwide! 🎉

Whether you want to suggest a new interactive learning platform, fix a broken link, optimize a looping preview GIF, or improve study resources, all contributions are welcome.

---

## 🌟 What You Can Contribute

1. **Suggest a New Interactive Learning Platform**
   - Must be **free** and accessible directly in a web browser (no paid paywall required for core lessons).
   - Must teach an Engineering or Computer Science topic through **3D visualization, interactive simulations, or step-by-step animations**.
   - Must clearly credit the **original developer/creator** and link to their official site or portfolio.
2. **Fix Broken Links or Outdated Descriptions**
   - Update dead URLs, fix typos, or expand topic bullet points to match updates on the platforms.
3. **Improve or Add Looping Previews (`assets/`)**
   - Keep preview GIFs concise (5–10 seconds), smooth (`10–15 fps`), and reasonably sized (ideally under **5 MB** per GIF) so [readme.md](readme.md) loads fast on GitHub.
4. **Enhance Study Guides**
   - Add semester-wise subject mappings, practice challenges, or beginner tips in [STUDY_GUIDE.md](STUDY_GUIDE.md).

---

## 🚀 How to Submit a Pull Request

1. **Fork** this repository to your GitHub account.
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/<your-username>/interactive-engineering-learning.git
   cd interactive-engineering-learning
   ```
3. **Create a feature branch**:
   ```bash
   git checkout -b docs/add-learning-platform
   ```
4. **Make your edits**:
   - Follow the existing section format in [readme.md](readme.md).
   - Add the platform to the **Quick Platform Directory** table, its category section, and the **Table of Contents**.
   - Keep all Shields.io badges using `style=flat`.
   - Always credit the original developer/creator.
5. **Commit and push**:
   ```bash
   git add .
   git commit -m "docs: add <platform-name> to <category>"
   git push origin docs/add-learning-platform
   ```
6. **Open a Pull Request** and fill out the Pull Request template checklist.

---

## 🎞️ Guidelines for Preview GIFs

GitHub strips `<video autoplay loop>` tags in Markdown, so looping previews use `.gif` files stored in `assets/`.

If you are recording a new preview GIF from a `.mp4` or `.mov` screen recording, compress it with `ffmpeg`:

```bash
ffmpeg -i recording.mp4 \
  -vf "fps=12,scale=760:-1:flags=lanczos,split[s0][s1];[s0]palettegen=max_colors=128[p];[s1][p]paletteuse=dither=bayer" \
  -loop 0 assets/<platform-slug>.gif
```

---

## 💡 Suggesting Without Coding

Don't want to open a Pull Request? You can still contribute by opening an Issue using our templates:
- Use **Suggest Learning Resource** to recommend a new website.
- Use **Report Broken Link / Issue** to flag dead URLs or typos.

---

## 📜 Attribution Policy

This repository is a **curated directory**. Original code, 3D scenes, animations, and educational content of any linked website belong strictly to their respective creators (including all 12 platforms created by [Dilum Sanjaya](https://dilum.dev/)). Never misrepresent third-party platforms as your own work.

Please follow our [Code of Conduct](CODE_OF_CONDUCT.md) in all interactions.
