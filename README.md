# The Spelling Spellbook

A spelling-practice game for kids with a wizard-school theme. Enter a list of words, and the
game reads them aloud for you to type. A word is learned once you spell it right 3 times in a row.
Correct answers earn points that buy a pet.

**Play:** https://shnayder.github.io/harryspelling/

It's a single page (`index.html`) with no build step. Words are spoken with the browser's
built-in voice, and progress is saved in the browser on each device.
See [spec.md](spec.md) for the full design.

To run it locally:

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.
