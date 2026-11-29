# Sky Clock — Live Ongoing Event Progress Edition

A zero-build static web app for **Sky: Children of the Light**, inspired by [Sky Clock (`sky-clock.netlify.app`)](https://sky-clock.netlify.app/) ([`Silverfeelin/sky-clock`](https://github.com/Silverfeelin/sky-clock)) and upgraded with **real-time ongoing event progress tracking**.

## What's New Compared to Classic Sky Clock

Classic Sky Clock switches immediately to the *next* scheduled run as soon as an event begins, hiding how far along an active event currently is. This version adds:

- **Ongoing & Prep Events Right Now Spotlight**: Live cards for every active event (and 5-minute prep windows before Polluted Geyser and Grandma's Dinner) showing elapsed time, percentage complete, active start–end window, and exact remaining time (`Ends in Xm Ys`).
- **Inline Progress Bars Across All Categories**: Collapsible category tables (`Wax`, `Quests`, `Concerts & Shows`, `Anniversary Events`, `Shops & Spirits`, `Resets`) with live progress bars for active runs, prep windows, and daily/weekly reset cycles.
- **2-Hour Wax & Show Horizon**: Visual `-15m` to `+105m` timeline bar with a live `NOW` playhead so you can plan candle-run transitions at a glance.
- **Aviary Village 60-Minute Sky Tracker**: Live progress across Sunrise (`:00–:10`), Fog (`:10–:15`), Daytime (`:15–:40`), Golden Sunset (`:40–:50`), and Starry Night (`:50–:00`).
- **Interactive Time Preview Simulator**: Test how ongoing progress bars behave at key Sky Mean Time windows (`Geyser`, `Grandma`, `Turtle`, `Dreams Skater`, `Aviary Fireworks`, `Traveling Spirit`) or scrub `-120m` to `+120m`.
- **Player Utilities**: Local vs. Sky Mean Time (`America/Los_Angeles` PST/PDT) toggle, `12h`/`24h` toggle, Dark/Light surface toggle, pinned favorites, and optional Web Audio bell chimes.

## Verified Event Schedule & Active Durations (Sky Mean Time — `America/Los_Angeles`)

| Category | Event | Schedule (Sky Time PT) | Prep Window | Active Duration | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Wax** | Polluted Geyser | Every 2h at even `:05` (`00:05`, `02:05`, …) | `5m` (`:00–:05`) | `10m` (`:05–:15`) | [Additional Light Sources Wiki](https://sky-children-of-the-light.fandom.com/wiki/Additional_Light_Sources) |
| **Wax** | Grandma's Dinner | Every 2h at even `:35` (`00:35`, `02:35`, …) | `5m` (`:30–:35`) | `10m` (`:35–:45`) | [Additional Light Sources Wiki](https://sky-children-of-the-light.fandom.com/wiki/Additional_Light_Sources) |
| **Wax** | Sunset Sanctuary Turtle | Every 2h at even `:50` (`00:50`, `02:50`, …) | — | `10m` (`:50–:00`) | [Additional Light Sources Wiki](https://sky-children-of-the-light.fandom.com/wiki/Additional_Light_Sources) |
| **Wax** | Dreams Skater | Fri–Sun odd hours at `:00` (`01:00`, `03:00`, …) | — | `15m` (`:00–:15`) | [Village of Dreams Wiki](https://sky-children-of-the-light.fandom.com/wiki/Village_of_Dreams) |
| **Quests** | Passage Quests | Every 15m (`:00`, `:15`, `:30`, `:45`) | — | `15m` cycle | [Passage Rock Wiki](https://sky-children-of-the-light.fandom.com/wiki/Passage_Rock) |
| **Quests** | Nest Sunset | Every hour at `:40` | — | `10m` (`:40–:50`) | [Season of Nesting Wiki](https://sky-children-of-the-light.fandom.com/wiki/Season_of_Nesting) |
| **Concerts** | AURORA Concert | Every 2h at even `:10` (`00:10`, `02:10`, …) | `10m` (`:00–:10`) | `48m` (`:10–:58`) | [AURORA Concert Wiki](https://sky-children-of-the-light.fandom.com/wiki/AURORA_Concert) |
| **Concerts** | Aviary's Firework Festival | 1st of month, every 4h (`00:00`, `04:00`, …) | — | `10m` (`:00–:10`) | [Aviary's Firework Festival Wiki](https://sky-children-of-the-light.fandom.com/wiki/Aviary%27s_Firework_Festival) |
| **Anniversary** | Ball Game / Oreo / Parade / Fireworks | Odd hours (`:00–:12`, `:15–:27`, `:30–:47`, `:46–:00`) | — | `12m` / `12m` / `17m` / `14m` | [Sky Anniversary Wiki](https://sky-children-of-the-light.fandom.com/wiki/Sky_Anniversary) |
| **Anniversary** | Wireframe Galleries | Even hours (`:00–:00`) | — | `60m` | [Sky Anniversary Wiki](https://sky-children-of-the-light.fandom.com/wiki/Sky_Anniversary) |
| **Shops** | Traveling Spirit Visit | Biweekly Thu `00:00` – Mon `00:00` PT | — | `96h` (`4 days`) | [Traveling Spirits Wiki](https://sky-children-of-the-light.fandom.com/wiki/Traveling_Spirits) |
| **Shops** | Store & Spell Shop Rotation | Every Monday `00:00` PT | — | `7d` cycle | [Aviary Village Wiki](https://sky-children-of-the-light.fandom.com/wiki/Aviary_Village) |
| **Reset** | Daily Reset / Weekly Eden Reset | Daily `00:00` PT / Sunday `00:00` PT | — | `24h` / `7d` cycle | [Thatgamecompany Reset FAQ](https://thatgamecompany.helpshift.com/hc/de/17-sky-children-of-the-light/faq/661-when-do-daily-quests-and-candles-reset-1615485312/?mobile-app=true&theme=wiki), [Eye of Eden Wiki](https://sky-children-of-the-light.fandom.com/wiki/Eye_of_Eden) |

For Red & Black Shard Eruptions, the app links directly to [Sky Shards (`sky-shards.pages.dev`)](https://sky-shards.pages.dev/en) and the [Shard Eruptions Wiki](https://sky-children-of-the-light.fandom.com/wiki/Shard_Eruptions).


## Featherweight Architecture & Inline Shard Eruptions

- **Zero External Requests (~11 KB gzipped)**: Pure semantic CSS + vanilla JS with zero CDN runtime compilers, zero webfont blocking requests, and zero GPU `backdrop-filter` blur shaders.
- **1Hz Drift-Free Timer + Hardware `scaleX` Interpolation**: Wakes up once per second (`0` wakeups/sec when hidden in a background tab) and uses GPU-composited `transform: scaleX()` linear transitions plus retained-DOM dirty checking (`0` node allocations per tick).
- **Built-In Red & Black Shard Eruptions**: Computes the deterministic 5-realm × 12-day [Shard Eruptions cycle](https://sky-children-of-the-light.fandom.com/wiki/Shard_Eruptions) directly on the same page—including the `8m 40s` sky-red pre-eruption phase, `3h 51m 20s` landed progress bar, all 3 daily landing windows, rewards (`200 Light` vs. `2.0–3.5 Ascended Candles`), and a 7-day forecast.

## Deploy to GitHub Pages in 60 Seconds

1. Create a new public repository on GitHub (for example, `sky-clock`).
2. Extract this repository folder and push to `main`:
   ```bash
   git init -b main
   git add index.html .nojekyll README.md .github
   git commit -m "Initial commit: Sky Clock with live ongoing event progress"
   git remote add origin https://github.com/vinyas-shiv/sky-clock.git
   git push -u origin main
   ```
3. In your GitHub repository, open **Settings → Pages**, and set **Source** to either **Deploy from a branch** (`main` / `/ (root)`) or **GitHub Actions** (using the included `.github/workflows/deploy-pages.yml`).
4. Your site will go live at `https://vinyas-shiv.github.io/sky-clock/`.

## Credits

- Original [Sky Clock](https://sky-clock.netlify.app/) created by Chris Stead and maintained by [Silverfeelin & contributors](https://github.com/Silverfeelin/sky-clock).
- Fan-made companion utility; not affiliated with or endorsed by Thatgamecompany.
