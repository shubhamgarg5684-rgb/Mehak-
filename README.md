# For Mehak — 24 February

A multi-page romantic birthday website. Tone: gentle, warm, no pressure — like asking softly and hoping, not expecting.

## Run locally

Open `index.html` in a browser, or:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Pages (8)

1. **For You** — “Hey Mehak…” → “I made something small for you. Take your time.” → Start (floating particles).
2. **24 February** — “24 · 02” then “Some dates feel warmer than others.”
3. **Trying to Say This** — Handwritten-style lines, then “Because you matter.”
4. **What I Appreciate** — Three lines with hover glow.
5. **No Expectations** — Typewriter, then “It’s just honesty.”
6. **Your Birthday** — Soft confetti, “Happy Birthday, Mehak 🎂”, “I hope today makes you smile.”
7. **The Ask** — “Would you like to go out with me sometime?” — “Yes 🙂” / “Maybe another time” (both respond kindly).
8. **Ending** — “Thank you for reading this. No matter what, I’m glad I asked.” + soft heart.

## Customise

- **Text**: Edit the HTML; each page is a `.page` block with id `page-1` … `page-8`.
- **Music**: Replace the `<audio>` source with your own file. Starts muted; click the play button. Music continues across all pages.

## Tech

- HTML + Tailwind CSS
- One-page app: 8 full-screen “pages” with fade transitions, no reload (music keeps playing).
- Minimal UI: subtle “Next” arrow only; no navbar.
