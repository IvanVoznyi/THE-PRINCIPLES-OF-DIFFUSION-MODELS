# Diffusion Formula Deck: GitHub Pages bundle

A static site: no server code, nothing to build. `index.html` is the deck.

## Put it online

1. Make a new GitHub repository (for example `diffusion-deck`).
2. Copy everything in this folder (including the hidden `.nojekyll`) into it, commit and push.
3. On GitHub: Settings -> Pages -> Source "Deploy from a branch" -> branch `main`, folder `/ (root)` -> Save.
4. After a minute the deck is at `https://<your-user>.github.io/diffusion-deck/`.

## Or look at it locally

```bash
python -m http.server 8000      # then open http://localhost:8000
```

(Opening index.html straight from disk does not work: the slides load on demand, which browsers allow
only over http.)

The slides only display. Training runs on your own machine: `downloads/diffusion-deck-code.zip` holds all
the code (the deck's "Download code" button serves it).
