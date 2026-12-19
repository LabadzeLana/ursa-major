# Ursa Major in 3D

Interactive 3D page: the seven Big Dipper stars wake and sparkle when the cursor touches them, inside a spiral galaxy you can fly around. It also has a Solar System and asteroid 6892 Lana with the story of its name.

Plain HTML, CSS and JavaScript in one file. No build step, no dependencies to install, not a git repository (as of 19 December 2026).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole project: styles, markup, code, textures drawn in code |
| `og.png` | Share image, 1200 × 630, rendered from the real scene |
| `favicon.svg` | Favicon source. `index.html` also carries a base64 copy inline, so update both |
| `favicon-32.png`, `apple-touch-icon.png` | PNG versions (32 and 180 px) |
| `ursa-major.zip` | The five files above, for uploading. Rebuild it after any change |

Loaded from the web: Three.js r128 (cdnjs, global `THREE`), Google Fonts Marcellus and Figtree.

## Run and publish

- Preview: `python3 -m http.server 8765 --bind 127.0.0.1` in this folder, then open http://localhost:8765
- Online version: https://claude.ai/artifact/BDKa6Roado829jGeHdTsjA (slug `52b3c1a1-308d-4c93-8f7d-7800f13bcda5`, private to the owner when last checked). Update that same artifact instead of creating a new one, and get its live version first. It holds `index.html`, `og.png`, `favicon-32.png` and `apple-touch-icon.png`.
- Rebuild the zip: `rm -f ursa-major.zip && zip ursa-major.zip index.html og.png favicon.svg favicon-32.png apple-touch-icon.png`

## How index.html is organised

All code sits in one `{ }` block, so its variables can't be reached from the browser console. Sections are marked `// ---------- Name ----------`.

- **Scene space:** 1 unit = 1 light-year. The Dipper's middle is the origin, Earth / the Solar System is at `(0, 0, 90)` (`earthP`, `SOL`), north is up, and east is left as in the sky.
- **`STARS`, `EDGES`, `BEAR`, `BEDGES`:** the seven stars and their lines, then the rest of the bear. `wake(i)` lights a star. When all seven are lit, `finale` starts and draws the bear.
- **`cloud()`, `sprite()`, `line()`, `emit()`:** point clouds, glows, sparkling lines and sparks.
- **`WORLDS`:** Sun, planets and Lana. To add a body, add an entry here. One without a fixed orbit radius (`R: 0`, like Lana) needs its own position code in `moveWorlds()`.
- **`sc`:** scale of the Solar System group. It shrinks to nearly nothing in the "From Earth" view because the camera sits inside it. This is deliberate.
- **Camera:** `goal` is where it is heading, `now` glides toward it. Use `fly(target, angle, elevation, distance)` or `visit(i)`. `follow` keeps the camera on a moving body.
- **Time:** `jdNow()` is today plus `off` days. The page opens on today's date with time held. "Run time" moves 2 days per second.
- **`frameView()`:** on screens up to 760 px it shifts the scene up so the story card doesn't cover Lana.

## What is real and what is artistic

Keep this honest in the page's footer text whenever it changes.

- **Real:** sky positions and approximate distances of the seven stars; directions of the planets from the Sun; the orbit and position of 6892 Lana.
- **Artistic:** the galaxy, the depth of the other bear stars, planet sizes and spacing (`squeeze()` maps real distance to scene distance), the Solar System's tilt toward the Dipper, Lana's shape and surface, Earth's simplified coastlines.

Positions were checked against NASA/JPL Horizons for 19 December 2026: planets within 0.1°, Lana within about 0.00003 au. Check again after touching `kepler`, `planetLon`, `lanaAt` or `LANA`.

## Asteroid 6892 Lana

Source: NASA/JPL Small-Body Database, `https://ssd-api.jpl.nasa.gov/sbdb.api?sstr=6892&discovery=1&full-prec=1`

- Named after Francesco Lana (1631–1687), Italian Jesuit, professor of physics and mathematics. He explored the idea of a vacuum airship and an alphabet for blind people, later developed by Louis Braille.
- Discovered 7 November 1978 at Palomar by E. F. Helin and S. J. Bus. Main belt, 4.1-year orbit.
- The story is in the `#story` card. Don't add facts without a source.

## Design

- Night palette only: background `#05070c`, text `#f3efe6`, warm accent `#ffd9a0`, pink `#ffb3c7` for Lana.
- Marcellus for titles, Figtree for everything else. Simple English.
- Must work at phone width, with touch, and with reduced motion.

## Remaking the share image

In a temporary copy of `index.html`: hide the buttons, hints and labels with CSS; enlarge the title and add the line "Wake the seven stars in a 3D galaxy"; and just before the final `requestAnimationFrame(frame)` light every star, set `finale=5`, set every line's `go.value` to 1.12, and set both `goal` and `now` to target `(8,-5,0)`, distance 76, angle 0, elevation .02. Then take a 1200 × 630 headless Chrome screenshot with `--enable-unsafe-swiftshader --virtual-time-budget=6000`.

## Still open

- `og:image` and `twitter:image` point to `og.png`. For the owner's own site they need the full address, for example `https://example.com/og.png`. The address isn't known yet.
- Not tested on a real phone, only at phone size in a desktop browser.
