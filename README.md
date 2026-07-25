# Doom Heaven

Doom Heaven is a preserved archive of Doom II levels, utilities, cheats, links, works in progress, and community material. Originally established in 1996, the site retains its original artwork and archive content while its entry page is being gradually made easier to use on modern devices.

## Browse locally

This is a static website; no build step or package installation is required.

```bash
cd /home/alastair/gitrp/doomheaven
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Serving the site locally is preferred over opening files directly, as it matches the deployed site and makes relative links easier to check.

## Project layout

- `index.html` — the responsive archive landing page.
- `assets/` — styles used by the refreshed landing page.
- `html/` — original archive pages and navigation.
- `images/` and `img/` — original site artwork, buttons, and screenshots.
- `wads/` — downloadable WAD archive content.
- `tut/` and `tut2/` — legacy tutorial material.

## Contributing

Keep the archive’s retro character and original material intact. Prefer small, focused changes that improve usability, preserve working paths, and avoid changing or removing archive content unless it is clearly intended.

Before opening a pull request, check that internal links and referenced assets exist, and run:

```bash
git diff --check
```

## Credits

Copyright © 1997 Andy Mckie & Alastair Montgomery.

Page design and graphics by Alastair Montgomery.
