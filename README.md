# 🎄 ASCII Christmas Tree

A rotating 3D Christmas tree drawn entirely in ASCII on an HTML canvas. Once the tree is built, a sparkling light flies around it, writes **"Merry Christmas!"** in red script, then the letters vanish in a burst of sparkles while the tree keeps turning.

**Live demo:** https://dhruvj-git.github.io/ASCII-christmas-tree/

## Features

- 3D tree made of thousands of ASCII characters, with lights, ornaments, garland, gifts, snow and a five-pointed star on top
- A sparkle that circles the tree (passing behind it) and writes the greeting in a flowing script font
- Sparkle-away finish, with the tree left as it was
- Optional music through Spotify's player
- Pure HTML, CSS and JavaScript. No build step, no dependencies to install

## Run it

1. Download or clone this repo.
2. Open `index.html` in any modern browser.

That's it. It needs an internet connection, because the fonts, Tailwind styling and Spotify player load from the web.

## Controls

| Action | What it does |
| --- | --- |
| Drag | Look around the tree |
| Scroll / pinch | Zoom in and out |
| Replay | Restart the animation |
| Pause | Pause and resume |
| Music button | Play or pause the song |

On most browsers sound only starts after your first tap or click. This is a browser rule, not a bug.

## Put it online for free (GitHub Pages)

1. Name the file `index.html` and push it to a public repo.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, pick **Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Customize

| What | Where |
| --- | --- |
| Your name and GitHub link in the watermark | `WM_NAME` and `WM_GITHUB` near the bottom of the file |
| Speed of the "Merry Christmas!" flight | `S_IN`, `S_ORB` and `S_EXIT` in the script (seconds) |
| When the flight starts | `S_T0` (seconds after the page opens) |
| The script font | the `Great Vibes` entries in the font link and in the letter drawing code |
| The song | `SP_URI` in the music script (a Spotify track URI) |

## A note on music

The song plays through Spotify's own embedded player. Visitors who aren't logged in to Spotify get a 30-second preview.

Please **don't commit audio files** of copyrighted songs to this repo. Publishing someone else's recording without a licence isn't allowed.

## Built with

Plain JavaScript and the Canvas 2D API, [Tailwind CSS](https://tailwindcss.com) (via CDN), and Google Fonts (JetBrains Mono and Great Vibes).

## Author

Made by [@dhruvj-git](https://github.com/dhruvj-git).

Merry Christmas! 🎅
