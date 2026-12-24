# Cozy management game (working title)

This file is the source of truth for the game. If a chat, thread or note
disagrees with it, this file wins. Update it when a decision changes.

## Decided
- A new, real game to sell (not a tech demo)
- Genre: cozy management, with its own particular art style
- Art style: slightly hand-drawn and painted, RimWorld-like, beautiful and polished, never childish (our own original art). The first mockups in `concepts/` were rejected
- Camera: almost true top-down, very slightly tilted
- What you manage: a campsite. Lay it out, campers visit, earn and expand
- Sold on itch.io first
- No deadline
- Scope: sized for one person

## How it plays
- Main puzzle: where you place things, and growing the business
- Buy more land, renovate, and decorate with beautiful things
- No set goals beyond earning money and buying more land
- Time is always running
- Edit on the fly: place, move and remove things while the game runs
- No setbacks for now

Loop: arrange the campsite, campers stay and pay, spend on land,
renovations and decorations, repeat.

## Potential ideas (not decided)
- Trouble from weather: rain floods low spots, wind knocks things about
- Trouble from animals: raccoons raid coolers, ducks steal sandwiches
- Fussy campers: snorers, guitar players and early sleepers who clash
- Stay pure chill: no setbacks, the fun is decorating

## Open
- [ ] Engine or tools
- [ ] Name
- [ ] Price

## Order of work
No playable for a long while. Full plan, then concepts and mockups, then code.

1. Game plan (below), approved
2. Concepts and mockups (first pass in `concepts/`), approved
3. Art style test: tent, firepit, one camper, one patch of ground
4. Only then, the first playable

## Full plan (everything below is PROPOSED until approved)

### Pitch
Turn a scrappy patch of meadow into the loveliest campsite around, one
hand-drawn tent at a time.

### Start
One small plot, a little money, a gate, a water tap and three pitches' worth
of grass.

### Campers
| Camper | Likes | Dislikes |
|---|---|---|
| Stargazer | dark, open sky | lanterns close by |
| Family | toilets and water nearby, open grass | the pond edge |
| Angler | pond or stream | crowds |
| Music friends | firepit, benches | being alone |
| Quiet reader | trees, flowers | noise |

Each arrives, picks the best free pitch, stays a while, pays and leaves a
short note saying what they liked. Those notes teach the player.

### Placement
- Things give off a few effects in a circle: cosy, noise, light, pretty
- A camper's happiness is their likes minus dislikes around the pitch
- Happier campers pay more and tip
- Moving things is free; removing refunds in full, so editing is relaxed

### Things to place (first set)
| Thing | Cost | Effect |
|---|---|---|
| Tent pitch | 20 | a camper can stay |
| Firepit | 15 | cosy |
| Lantern | 8 | light, pretty |
| Bench | 10 | cosy |
| Flower bed | 6 | pretty |
| Tree | 12 | shade, quiet |
| Water tap | 25 | needed by families |
| Toilet hut | 40 | needed by families, unpleasant very close |
| Path | 2 | campers walk faster, pretty |
| Snack stall | 60 | extra income |

### Growing
- Buy neighbouring plots one at a time; each costs more than the last
- Plot types: meadow, woodland, pond, hilltop, riverside
- Renovate: worn things upgrade to nicer versions (canvas tent, bell tent, cabin)
- New campers and decorations appear as the site grows

### Screen
Top: money, campers on site, pause and speed. Bottom: build bar (Stay,
Comfort, Pretty, Land). Click a camper to see likes and mood.

### Look and sound
- Slightly hand-drawn ink lines, painted pastel colours, very simple shapes, little detail
- Campers are small chunky people with a hat or prop that tells them apart
- Day slowly turns to lantern-lit night
- Birds, fire crackle, soft acoustic loops

### Tools
Browser game in TypeScript on a 2D canvas: runs on itch.io and on a
Cloudflare test link. A downloadable version can come later.

### Selling
- itch.io, around 5 USD
- A free demo with one plot
- Post progress drawings while building
- Needs: capsule art, 5 screenshots, a short clip, a description

### Not in version 1
Isometric view, weather, animals, camper conflicts, seasons, multiplayer,
phones.

## Hosting
Cloudflare for a playable test link (planned, not set up yet).

## Threads
Suggested split, one topic each:
- **Art:** style, references, assets
- **Design:** what you manage, rules, rewards
- **Build:** code and test link

When a thread decides something, record it here.
