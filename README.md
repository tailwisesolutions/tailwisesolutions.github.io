# tailwisesolutions.github.io

Public pages for Tailwise Solutions games, served by GitHub Pages.

- `/` home
- `/ringside-rise/` game page
- `/ringside-rise/privacy/` privacy policy (linked from both app stores)
- `/ringside-rise/support/` support (App Store support URL)
- `/posyplot/` game page, privacy (EN/TR) and support
- Home lists every live app (Ringside Rise, Trivia Depth, Posyplot, Snoutly) with store links; icons in `assets/<app>-icon.png` (256 px)
- `/app-ads.txt` add once the AdMob account exists (one line from AdMob › Apps › app-ads.txt)

- `/brand/` brand style guide (copied from `tailwise-studio/brand` by `node brand/build.mjs --site`)
- Brand files: `assets/brand/` (logo SVGs, favicon, og-image, hello-scene art), `/favicon.ico`, `/apple-touch-icon.png`.
  Source of truth is `tailwise-studio/brand`; never edit them here by hand.
- `assets/site.css` is shared by every page (home, 404 and each game's pages): check the game pages after changing it.

Fonts: Fredoka, plus Baloo 2 for the Turkish letters ş ğ İ that Fredoka lacks (`assets/baloo2-tr.woff2`); both SIL Open Font License 1.1 (see `assets/LICENSE-*.txt`). `assets/lilita-one.woff2` (OFL) is no longer used by the styles.
