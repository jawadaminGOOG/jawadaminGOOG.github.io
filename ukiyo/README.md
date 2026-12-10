# Ukiyo

*A quiet fishing game. Ukiyo means "the floating world": the passing beauty of each moment, and the float you watch on the water. It used to be called Pier Pressure.*

A calm pixel-art fishing game in one HTML file. Swipe up to cast, tap to hook, hold to reel, and slide your thumb to lean against a running fish.

It adapts to the screen. Phones get a tall, narrow pond. On iPads and desktop browsers the water widens to fill the screen, with more fish, a longer reach and larger controls. With a mouse, the hints say "drag" and "click", and the keyboard works too: space, arrow keys, 1–3 for bait, Esc for the menu.

The scene is drawn at a small size and scaled up with hard pixel edges. Every round shape in the scenery (tree shadows, shore stones, the misty trees of Misty Lake, islands, the garden) is filled as a stepped pixel shape rather than a smooth circle, so nothing in the scene looks blurred next to the pixel art. Only moving mist and light are left soft on purpose.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game: code, art and sound. It runs on its own. |
| `manifest.webmanifest` | Lets phones "Add to Home Screen" and open it full-screen like an app. |
| `sw.js` | The service worker. It caches the game so it loads instantly and works offline. |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Home-screen icons (iOS, Android). |
| `PERFORMANCE.md` | How the game was performance-tested, the results, and what was tuned. |
| `press/` | Screenshots of the Dragon of the Tides for marketing. Not needed to run the game. |

## Hosting it on your own site

1. Upload all six files to one folder, for example `yoursite.com/ukiyo/`. Any static host works: GitHub Pages, Netlify, Cloudflare Pages, or plain shared hosting.
2. Serve it over **https**. Browsers only run the service worker (offline play, faster repeat visits) on https or `localhost`. Without https the game still works, just without offline caching.
3. No server code, database or build step is needed.

### When you update the game

Change `VERSION` in `sw.js` (for example `pp-v49` → `pp-v50`) whenever you upload a new `index.html`. Returning players get the cached copy instantly and the new version in the background. They see it on their next visit.

## Sound

All sound is synthesised in the browser with the Web Audio API, with no audio files. Each spot has its own Japanese instrument and its own quiet background sound:

| Spot | Instrument | Background |
| --- | --- | --- |
| Willow Pond | koto (plucked zither, with its pitch bend) | almost still air |
| Swift River | shakuhachi (bamboo flute) | running water, the odd bird |
| Harbour Pier | shamisen | slow waves |
| Lantern Lake | biwa (lute) | crickets |
| Mountain Tarn | rin (singing bowls) | thin mountain air, a far-off call |
| Misty Lake | jūshichigen (deep bass koto) | water lapping the hull |
| Firefly Canal | fūrin (glass wind chimes) | slow drips |
| Tide Pools | mokkin (wooden xylophone) | soft surf |

Daytime uses the yo scale (hirajōshi at the pond) and dusk and night use the darker in scale. A distant temple bell sounds at dawn and dusk, and legends arrive with a singing bowl. The instrument plays the bite, catch and win sounds, plus a short phrase every 12–26 seconds.

The garden has its own continuous music: a slow koto song over a quiet shō drone, with the shakuhachi sometimes answering. Each tune is built from one motif (stated, varied, moved, then resolved), so it sounds composed rather than random. The tempo follows the season, and dusk and night switch to the in scale. Around the music are water-chime drips (suikinkutsu) tuned to the scale and the hollow knock of the bamboo fountain every 14 seconds, all in a soft reverb.

## How repeat visitors are kept

- **Progress is saved in the player's browser** (`localStorage`): the fish log, best scores, cleared stars, the Tabi road and its lore, unlocked hats, docks and floats, and the daily streak. Nothing is sent anywhere. There are no accounts and no cookies.
- **It saves as you play, even partway through a Tabi stop.** Closing the tab mid-stop and coming back resumes the stop with the same catch and casts ("where you left off"). Finishing the stop clears that snapshot.
- The first time a journey starts, the game asks the browser to keep its storage (`navigator.storage.persist()`), so it is less likely to be cleared. Firefox is skipped unless the game is installed, because Firefox asks the player first. On an iPhone, when the game runs in Safari from your own site, the first finished stop suggests adding Ukiyo to the Home Screen, because Safari can clear the data of sites you haven't visited for a week.
- If the browser won't store anything (private browsing, or storage blocked), the game still plays from memory. The start card warns once, and the disk button shows a red dot.
- Other open tabs pick up a finished stop without a reload.
- **Moving to another device.** The pixel floppy disk at the top right of the start card opens *Your journey*. It shows where the journey stands, with **Send link** and **Load save**.
  - On your own site, Send link shares (on phones) or copies a link like `…/index.html#ukiyo=PP2.…`. Opening it on the other device shows *A journey arrives*, a "here vs arriving" card. The road (five trip pips and the age) and counts of fish kinds, sketches, pages and keepsakes are set either side of small pixel icons, with the higher number in each row in dark ink. Nothing is replaced until **Bring it here**.
  - In the claude.ai artifact, links can't open the game, so it copies a save code instead. Codes and links work in both directions between the artifact and your site.
  - `PP2.` codes are compressed (deflate, base64url). Older `PP1.` codes still load.
- Reasons to come back:
  - **Tabi** (旅, "journey"), the main mode. The story is set in a world borrowed from the late Heian period, without ever naming it: a capital with a court and ministries, taxes paid in rice and dried fish, ferrymen, sweetfish grilled on skewers, letters tied to sprigs, sedge hats and straw sandals. The gear follows suit: a woven creel on the dock, a shell lure that flashes like a minnow in place of a spinner, and junk from the period (an old sedge hat, a straw sandal, a cracked pot). Internal ids stay the same, so saved logs carry over. A man walks the road his father once walked with him, eight places from the willow pond to the mountain tarn: pond, Lantern Lake, Misty Lake, the harbour, the tide pools, the canal, the river, the tarn. He walks it five times in his life, at 19, 31, 44, 60 and 76: each time he reaches the tarn, years pass and the next trip begins. The start card has a journey or chill switch, labelled 旅 (journey) and 憩 (chill). On a first visit the stars sit under the switch, so the player chooses a difficulty as they embark, then Begin journey. After that it shows Continue journey, which picks up at the next stop, and Start a new journey, which swaps the switch for the stars so the player can choose a new difficulty and begin again from the pond (Keep current journey backs out). Pages and keepsakes always stay. Finishing a trip says so by name ("The first trip is walked"), and its button goes straight on to the next age ("On to age 31"); only the fifth trip ends with "The road is walked". After Start a new journey, Begin new journey ignores taps for a moment, so a quick second tap cannot restart the road by accident. A small ? beside the place name explains this, and shows once by itself. Every stop opens with a short story card and a thought in his bubble. Filling the creel (or, at the tide pools, sketching a few creatures) keeps that place's lore: an old tale of the water, told briefly and lightly, in a page or two turned with one button (or a tap on the page). If he falls short and tries again straight away, the story shrinks to one line; coming back to a stop from the menu always tells it in full. On the way the cat says things a cat should not know, sketching an animal brings back a memory of Father, and each finished trip writes a haiku. He grows older on the dock (coat, grey hair, then a walking stick), the cat never does, and on the last trip his granddaughter Sora walks with him. Everything is kept in the garden, under The road, and each finished trip leaves a keepsake by the koi pond: Father's rod, a paper lantern, a carp kite, a willow cutting and Sora's wish on a bamboo branch. Chill keeps every place open, endless and unscored, with him at his current age. Places reached on the road also open for chill. The start card keeps to the map, the switch and, only while choosing, the stars. It stays one size in every state: the top half never changes, and the area from the switch down is measured once for the tallest state on that screen (again on resize), so pressing buttons never makes the card grow, shrink or move. The states are built to be nearly the same height, so little room is reserved: choosing a new journey puts the stars where the switch was and Keep current journey where Start a new journey was, and in chill the note and Play sit centred in the same space. The note under the switch always stays on one line: on narrow screens it drops "here", then the difficulty's description.
  - **The lore follows real Japanese folklore** and the lake country is loosely the Hakone, Mt Fuji and Shōnan-coast area. The map only hints at it (a broad snow-capped cone above the tarn, a small island on a causeway off the rocks) and nothing is named:

    | Place | Loosely based on | Tales |
    |---|---|---|
    | Willow Pond | a foothill village | Aoyagi the willow wife, the kappa |
    | Lantern Lake | a lake in the woods | Obon lanterns, welcome and farewell fires, fireflies as souls |
    | Misty Lake | Lake Ashi | the nine-headed dragon fed red rice, the upside-down mountain, Hōrai, the shrine gate in the water |
    | Harbour Pier | the Sagami coast | Ebisu, the fox's wedding, the whale as Ebisu, Urashima Tarō |
    | Tide Pools | Enoshima | Benzaiten and the five-headed dragon, the pool that holds the sky |
    | Firefly Canal | Mishima's spring-fed streams | Benzaiten's coins, water that fell as snow decades ago, carp streamers, the Dragon Gate |
    | Swift River | the Hayakawa | Tanabata, the kawauso, Kintarō, the *Hōjōki* |
    | Mountain Tarn | the springs at Fuji's foot | yamabiko, the mountain god, the blossom goddess, the elixir burned on the summit |

  - **The nushi.** Old belief says every water has a master, a creature older than the fish. Once on each trip, at one stop, the water goes dark and glassy, the ambient sound falls away, fish scatter, and a shape far larger than any fish passes under the float. The bottom hint says only "something is here · be still". The test is the opposite of fishing: do not reel. Holding to reel, or swiping, sends it back into the deep with "be still" (quick taps are forgiven), and it returns on a later cast; the cast it interrupted is given back. Stay still and it rises between the float and the dock, facing the angler, the cat says something knowing, and a story page (set low on the screen so the creature stays in view) tells what it says. Pages are kept short, and on small phones the page uses smaller type and, if it must, scrolls, rather than climb over the creature's head. Every one of them knew Father, and each tells him something about Father he never knew, picking up a thread the road already left loose. It leaves a totem and sinks away, and he answers in his bubble. The garden keeps each fact beside its totem. If the creel fills before it has come, the stop waits ("stay a while · the water is not finished"); after three scares it lets the stop end and waits for the next journey. Met once per journey; after the totem is kept, later journeys bring a short "Still here. Good." The five:
    - Trip 1, Misty Lake: **the Great Carp of the Mist**, gold, longer than the boat, with a forked tail and eyes like rice bowls. It tells him Father could not swim: it once held him up until the ferry came, and that is why he never let anyone raise the sail (he always said it was for the mist). Leaves a **carp scale**: bigger fish.
    - Trip 2, Firefly Canal: **a kappa**, who bows back and spills the water from its dish. The coin Father left on the canal wall every summer was never for the goddess: as a boy he stole cucumbers from her shrine, and paid the kappa back a coin a summer for the rest of his life. Leaves a **holed stone**: new faces on the dock (a wandering monk, a court poet with a black cap and a mountain hermit in white, each with their own words; the poet leaves a short poem, the hermit a fishing tip).
    - Trip 3, Harbour Pier: **the Dragon of the Tides**, horned and whiskered, with white spines longer than the pier. At sixteen Father ran away on a boat bound for the far islands; the dragon sent a little storm to turn it back, and on that pier a fish-wife's daughter brought him a towel and laughed at him. He married her. Leaves a **sea pearl**: the dragon's flute, a high bamboo flute that sometimes answers the place's own music.
    - Trip 4, Lantern Lake at night: **a white serpent** that coils among the lanterns and glows. The dock lantern that "somebody" kept lighting from the second trip on: the winter he was dying, Father paid the lantern keeper a year of dried fish to light it once his son had walked the road. Leaves a **white skin**: shy animals come more often, and two new ones appear only to its keeper, a White Fox and a White Heron (each with a memory of Father).
    - Trip 5, Mountain Tarn: **the Catfish Under the Mountain**, broad as an ox cart, with long whiskers; stones click on the shore as it rises. "Now you know the way" was never Father's own: his father said it to him on that rock, and his father before that, and each thought he had made it up. Leaves a **long whisker**: slower time, a wider moment to hook.
    The creatures are drawn live as hard-edged pixel art: a chain of body segments, shaded from the upper left, with scales, spines or mottling, and faces, fins, horns and whiskers drawn on top; under the water they are one soft dark shape. Totems live in the tackle box under Totems. The three that change the world (stone, pearl, skin) are always on. The two that touch the score (scale, whisker) are carried one at a time: tap one to carry it, tap again to put it down. They never apply to the daily water, so its scores stay fair. The garden lists every totem kept, where it came from and what it does. Totems survive Start a new journey, like pages and keepsakes, and travel in save links.
  - **Today's water.** A daily challenge with the same spot, weather and fish line-up for everyone that day. Each day is a slice of Tabi: one stop from the second, third or fourth trip, with that stop's opening and difficulty. A win keeps its page for the road. It has a day streak and a shareable emoji result.
  - **A living calendar.** The water follows the player's real season and clock. Each spot has a visitor for every season (spring blossom, summer, autumn leaves, winter snow). Dawn and dusk bring big fish up, and late at night the day spots go dark. The hemisphere is guessed from the time zone. For testing, add `?season=spring&time=dusk` to the URL.
  - **The fish log** is a quiet table of contents: Almanac, one line per place with its count, then Legends, Sketchbook, Letters and haiku. The Tabi journal lives in the garden instead. Tap a heading to fold it open. The place you are fishing opens by itself, and the log remembers what you left open.
  - **Legends.** Each spot hides one very rare fish that only appears under its own conditions, hinted at by a rumour in the fish log.
  - **The almanac.** Three gentle goals at a time, such as "land a fish in the mist", ticked off quietly. Haiku are kept for special moments: a legend, a golden fish, a gold-size fish, pleasing the cat, a seasonal visitor. Each is written once. The angler speaks them in a little bubble (along with a line about each new fish), while the catch box keeps the facts: name, weight, tags. The cat talks too, in its own small bubble: what it wants, what it thinks of your catch, and the odd remark about the weather.
  - **The garden.** A koi pond where the player's catches swim. Lily pads, a stone lantern, trees, a red bridge, a bamboo fountain and stepping stones appear as the log fills. Tap the water to feed the fish. Below the pond sit The road (every lore page, cat line and memory, by trip) and the Keepsakes.
  - **Size medals.** Bronze, silver and gold sizes per species, and rare moments on the water: birds diving over a school of fish, a heron, a whale, a shooting star.
  - **Unlocks.** Hats, docks and floats unlock as the 79-entry fish log fills up.
  - **The lake country.** Eight places on a small illustrated map in the menu. On the Tabi road, walked places turn ochre and the next stop has a soft ring. Four are open from the start; the rest wait in the mist until enough kinds of fish are found:
    - **Tide Pools** (3 kinds): rock pools at low tide, with nothing to catch. Tap the starfish, anemones, crabs and sea slugs to sketch them. Swipe sideways (or tap the faint ‹ › at the edges) to walk the shore: the cove, the weed shelf, the near rocks, the far point and the harbour wall each have their own pools and creatures.
    - **Mountain Tarn** (6): cold clear water under the peaks, with char and trout.
    - **Firefly Canal** (10): an old canal at lantern-time, always at dusk, with koi and fireflies.
    - **Misty Lake** (15): fished from a rowboat, usually in mist. Swipe sideways (or use the ‹ › at the edges, or the arrow keys) to row: the reed bed (roach and ruffe, the odd muskellunge in ambush), lily bay (bream), open water, the deep (zander, muskellunge and vendace) and the island (pearl roach). Swiping up still casts; only a clearly sideways swipe rows.
  - **Seasons at each spot.** The pond freezes at the far edge in winter (a float that lands on ice skitters off), the river runs swift and milky with snowmelt in spring, and an autumn swell rolls in at the pier.
  - **The real sky.** The moon follows its real phase (the Moon Koi comes up when it is bright), the real meteor showers fall on their nights, and a rainbow can follow the rain, bringing up rainbow trout.
  - **The sketchbook.** Birds and animals come and go: a kingfisher, an otter, cranes, deer, a fox, an owl, a loon, a seal and more, each in its own place and season. Tap one to sketch it into the log. Sightings are rare on purpose: one or two animals per spot in a session, and at most one bottle.
  - **Letters in gourds.** Now and then a sealed gourd drifts past. Tap it to read one of eight letters from the dock's old keeper. The last one leaves something in the garden.
  - **Visitors.** An old fisherman (who shares a rumour) or a child sometimes comes down to the bank. Let a fish go while the child is watching.
  - **Catch and release.** Every catch can be let go. The fish arcs back to the water, kindness is counted, and lotus flowers come to the garden.
  - **Rest.** Leave the game alone for a while and the angler dozes, the words fade away, and only the water is left. Any tap wakes them.
  - **A welcome-back line** showing log progress and the daily streak.
- Add to Home Screen gives it an app icon that opens full-screen.
- The small arrow button beside the disk on the start card adds Ukiyo to the Home Screen. Where the browser can install apps itself (Chrome, Edge, Android), it opens the browser's own install prompt. Elsewhere (iPhone and iPad Safari, Mac Safari, Firefox, or inside Claude) it shows a short card of pictured steps for that browser. The button hides once Ukiyo runs as an installed app.

Note: the daily challenge uses the player's local date, so "today" changes at each player's own midnight.
