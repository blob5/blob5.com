# blob5.com

A DVD-screensaver-style website: a fried fish sandwich bounces around the
screen forever. When it hits a corner, confetti. Tap the sandwich to speed
it up, grab it and throw it, or click the empty void to fire a shockwave
its way — every bit of energy stacks, and there is no speed limit.
Press G or double-click the void to give the room gravity.

Built with [Hugo](https://gohugo.io/). Two templates: `layouts/index.html`
is the screensaver, `layouts/404.html` is where the sandwich ends up when
a corner goes wrong. The sandwich lives in `assets/`.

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
