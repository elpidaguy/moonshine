# Name Reveal

A single-file, mobile-friendly jungle-themed baby name reveal. The info cards now appear as a vertical story, with the family wishes entered directly in the config. Open `index.html` locally, or upload it to Netlify Drop to publish it. Fonts and the QR code library load from CDNs; the page itself has no ads, analytics, or trackers.

## Edit the family details

Open `index.html` and find `const BABY_CONFIG` near the beginning of the JavaScript. Replace the sample name, animal icons, name meaning and origin, birth details, occasion, nicknames, grandparent wishes, and parents' message. The reveal is styled for a short five-letter name; edit the five `animalIcons` to match. Add or remove wish objects in `grandparentWishes` to edit the wishes section. Birth date uses `YYYY-MM-DD`; weight is in grams and length in centimetres. Set `password` to a family password to show a simple password prompt, or leave it `""` to keep the page open. The password gate is client-side convenience only and does not secure a public static website.

The reveal makes one leaf for each letter, with a small animal icon on every tile. It plays a soft Web Audio marimba note per letter and a short chord at the end; the sound toggle mutes both. Ambient pollen, fireflies, drifting leaves, and the reveal burst are drawn locally on a small canvas and pause or simplify for reduced-motion preferences. The family wishes are hardcoded in `BABY_CONFIG.grandparentWishes`. There is no guestbook form in this version.

## Publish with Netlify Drop

1. Visit [Netlify Drop](https://app.netlify.com/drop) and sign in or create a free Netlify account.
2. Drag the folder containing `index.html` onto the drop area. `README.md` can be included too.
3. Open the generated site URL on your phone to try the reveal, swipe cards, guestbook, keepsake download, and share controls.

The keepsake is a high-resolution PNG designed for A5 portrait printing. Google Fonts and the QR library are optional CDN dependencies; the guestbook and basic reveal work without a backend.
