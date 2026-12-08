# Ukiyo

*A quiet fishing game. Ukiyo means "the floating world": the passing beauty of each moment, and the float you watch on the water. It used to be called Pier Pressure.*

A calm pixel-art fishing game in one HTML file. Swipe up to cast, tap to hook, hold to reel, and slide your thumb to lean against a running fish.

It adapts to the screen. Phones get a tall, narrow pond. On iPads and desktop browsers the water widens to fill the screen, with more fish, a longer reach and larger controls. With a mouse, the hints say "drag" and "click", and the keyboard works too: space, arrow keys, 1–3 for bait, Esc for the menu.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game: code, art and sound. It runs on its own. |
| `manifest.webmanifest` | Lets phones "Add to Home Screen" and open it full-screen like an app. |
| `sw.js` | The service worker. It caches the game so it loads instantly and works offline. |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Home-screen icons (iOS, Android). |

## Hosting it on your own site

1. Upload all six files to one folder, for example `yoursite.com/ukiyo/`. Any static host works: GitHub Pages, Netlify, Cloudflare Pages, or plain shared hosting.
2. Serve it over **https**. Browsers only run the service worker (offline play, faster repeat visits) on https or `localhost`. Without https the game still works, just without offline caching.
3. No server code, database or build step is needed.

### When you update the game

Change `VERSION` in `sw.js` (for example `pp-v15` → `pp-v16`) whenever you upload a new `index.html`. Returning players get the cached copy instantly and the new version in the background. They see it on their next visit.

## Sound

All sound is synthesised in the browser with the Web Audio API, with no audio files. Each spot has its own Japanese instrument:

| Spot | Instrument |
| --- | --- |
| Willow Pond | koto (plucked zither, with its pitch bend) |
| Swift River | shakuhachi (bamboo flute) |
| Harbour Pier | shamisen |
| Lantern Lake | biwa (lute) |

Daytime uses the yo scale (hirajōshi at the pond) and dusk and night use the darker in scale. A distant temple bell sounds at dawn and dusk, and legends arrive with a singing bowl. The instrument plays the bite, catch and win sounds, plus a short phrase every 12–26 seconds.

The garden has its own continuous music: a slow koto song over a quiet shō drone, with the shakuhachi sometimes answering. Each tune is built from one motif (stated, varied, moved, then resolved), so it sounds composed rather than random. The tempo follows the season, and dusk and night switch to the in scale. Around the music are water-chime drips (suikinkutsu) tuned to the scale and the hollow knock of the bamboo fountain every 14 seconds, all in a soft reverb.

## How repeat visitors are kept

- **Progress is saved in the player's browser** (`localStorage`): the fish log, best scores, cleared stars, unlocked hats, docks and floats, and the daily streak. Nothing is sent anywhere. There are no accounts and no cookies.
- The game asks the browser to keep this storage (`navigator.storage.persist()`), so it is less likely to be cleared.
- **Saves are per browser and per device.** To move to a new phone, open **Tackle box → Save code → Copy code**, then **Load code** on the other device.
- Reasons to come back:
  - **Today's water.** A daily challenge with the same spot, weather and fish line-up for everyone that day. It has a day streak and a shareable emoji result.
  - **A living calendar.** The water follows the player's real season and clock. Each spot has a visitor for every season (spring blossom, summer, autumn leaves, winter snow). Dawn and dusk bring big fish up, and late at night the day spots go dark. The hemisphere is guessed from the time zone. For testing, add `?season=spring&time=dusk` to the URL.
  - **Legends.** Each spot hides one very rare fish that only appears under its own conditions, hinted at by a rumour in the fish log.
  - **The almanac.** Three gentle goals at a time, such as "land a fish in the mist", ticked off quietly. Haiku are kept for special moments: a legend, a golden fish, a gold-size fish, pleasing the cat, a seasonal visitor. Each is written once. The angler speaks them in a little bubble over his head (along with a line about each new fish), while the catch box keeps the facts: name, weight, tags.
  - **The garden.** A koi pond where the player's catches swim. Lily pads, a stone lantern, trees, a red bridge, a bamboo fountain and stepping stones appear as the log fills. Tap the water to feed the fish.
  - **Size medals.** Bronze, silver and gold sizes per species, and rare moments on the water: birds diving over a school of fish, a heron, a whale, a shooting star.
  - **Unlocks.** Hats, docks and floats unlock as the 51-entry fish log fills up.
  - **A welcome-back line** showing log progress and the daily streak.
- Add to Home Screen gives it an app icon that opens full-screen.

Note: the daily challenge uses the player's local date, so "today" changes at each player's own midnight.
