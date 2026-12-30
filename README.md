# Kitsune Japanese Study Hub

An all-in-one, static web app for learning and teaching Japanese grammar, verb/adjective conjugation, and JLPT study pacing—built with zero build steps so it deploys directly to **GitHub Pages**.

## Included Tools

1. **Conjugation Teacher** (`五段` · `一段` · `不規則` · `い形容詞`)
   - Interactive 9-row 5-step (Godan) hiragana chart + `て`/`た` forms with furigana and romaji toggles
   - 1-step (Ichidan) stem builder with look-alike Godan verb warnings
   - Irregular verbs (`する` · `来る`) and minor single-form exceptions
   - `い`-Adjective conjugation builder (including irregular `いい → よ`) and look-alike `な`-adjective notes
   - Logical-order grammar attachment panel with **Core Teaching** / **Full AMB Chart** toggle and live conjugated previews
2. **JLPT Grammar Randomizer**
   - 830 deduplicated JLPT N5–N1 grammar points with level filters, Fisher-Yates shuffle, Quiz Mode (click-to-reveal meanings), and one-click Copy List
3. **JLPT Study Calculator**
   - Daily vocabulary, kanji, and grammar targets across N5–N1 or custom counts, plus quick study presets and cumulative JLPT benchmarks

## Run Locally

Open `index.html` directly in any modern web browser, or run a lightweight local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g., `kitsune-japanese-study-hub`).
2. Unzip this archive and push the contents to your repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Kitsune Japanese Study Hub"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**. Your site will be live in ~1 minute.

## Credits & Licensing

- **Conjugation grammar reference:** Adapted from *Aeron Buchanan's Japanese Verb Chart v3.0*, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- **JLPT grammar list:** Inspired by JLPT Sensei study lists.
- **Application code:** MIT License (see `LICENSE`).
