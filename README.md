# blob5.com

A DVD-screensaver-style website: a fried fish sandwich bounces around the
screen forever. When it hits a corner, confetti. Click or tap the sandwich
to speed it up, or grab it and throw it — every bit of energy stacks, and
there is no speed limit.

Built with [Hugo](https://gohugo.io/). The entire site is one template,
`layouts/index.html`, plus the sandwich in `assets/`.

## Run locally

```sh
nix-shell -p hugo --run 'hugo server'
```

Then open http://localhost:1313/.

## Build

```sh
nix-shell -p hugo --run 'hugo'
```

Static output lands in `public/` (gitignored). Deploy it anywhere that
serves files.

## Assets

- `assets/fried-fish-sandwich-hanks.webp` — the star of the show
  (converted from the original GIF, 9.4 MB → 1.9 MB).
- `static/favicon.ico` — the sandwich in icon form.
