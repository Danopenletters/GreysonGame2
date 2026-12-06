# Jumpy Jumpy

A game-show runner made up by Greyson.

A man with a big beard and ripped clothes enters the TV game show **Jumpy Jumpy** with his big fluffy dog (who has a bit of dirt in his ear). The show goes on tour, and to win the one million pound jackpot he has to get through eighteen places full of monsters, plus slimy green aliens and **Bob**, a wobbly black gooey monster with clawy ears and creepy hands.

- **Tap** to hop, **hold** to jump higher, **duck** (button bottom-left, or the down arrow) to get under low signs, branches and banners. Duck in mid-air to drop fast
- Grab **hot dogs** to pull the finish flag closer. Golden hot dogs count as three
- Land on a monster's head to **squash** it, and chain stomps for bonus money. Spiky ones (hedgehogs, bees, ghosts, barbed wire, shells) can't be squashed
- **Golden scissors** appear once on every stop. Grab them for a makeover: from sleeping rough, to a fresh trim, smart casual, suited, big shot, a top-hatted high roller, a hairy-chested beach hunk, a movie star, King of the World, a cowboy, a rock star, a superhero, an astronaut, a knight in armour, and finally the Diamond Emperor. From stop 7 on there are two pairs of scissors per stop. The dog gets cleaned up and dressed up too. The more money in the bank, the more bling (gold chain, medallion, sparkles)
- Grabbing the scissors makes a huge rainbow unicorn fly out of his bum. Reaching the end of a stop plays one of three routines in turn: a hot dog cannon, wink, fart and cool strut; being violently sick and passing out (then the dog eats it); or a heel click, headspin and POW
- Beating the show: a mansion, a supercar and a fancy lady, while the dog gets a gold collar, a velvet bed and a poodle girlfriend
- **A boss at the end of every stop**, Sonic style, themed to the place: King Rat's Wrecking Ball, Grizzly's Drill Car, Captain Crab's Copter, the Museum Phantom (a giant ghost with laser eyes), Mega Mannequin's Claw, Bonkers the Clown, King Gorilla's Totem, the Pharaoh's Sphinx, the Yeti's Snow Cannon, Captain Cutlass, the Gingerbread King, General Goo's tank, and Bob's Giant Robot for the final stop. Jump into the boss (or land on top) to bash him, or throw hot dogs with the **Throw** button (F, X or Enter on a keyboard). You start each fight with three hot dogs and more float in, plus hearts if you're hurt (one is guaranteed halfway through). High attacks must be ducked, low ones jumped. The boss music is the stop's own theme, sped up. One of Greyson's six recorded boss shouts plays when he arrives (`public/sounds/boss1.mp3` to `boss6.mp3`)
- **Movie night stops** (13 to 17) are inspired by 80s action films, with original characters: each opens with a VHS-style title card, has a special **outfit** to grab (Hover Hero with a hoverboard and floaty jumps, Robot Wrangler, Ghost Grabber with a backpack vacuum, Toy Soldier, Jungle Commando), and the stop's own villain chases you instead of Bob before the boss fight: Mayor Mega's flying limo, the Chrome Crusher (who gets back up once), the Book Muncher ghost, Cuckoo Clockzilla, and Rex the Wrecker (who sinks into the lava). Each villain has a cheesy last line
- **Bob chases you** partway through each stop. Grab hot dogs to get away from him
- Eighteen stops, each with its own monsters:
  1. **City Streets**: pigeons, rats, hopping bins, a runaway taxi
  2. **Wild Woods**: jumping frogs, hedgehogs, bees, a grizzly bear, falling acorns
  3. **Sunny Beach**: crabs, dive-bombing seagulls, beach balls, flying fish, sandcastles
  4. **Spooky Museum**: mummies, a T-rex skeleton, ghosts, lasers
  5. **Mega Mall**: runaway trolleys, moving mannequins, a mall cop, bouncy balls
  6. **Fun Fair**: clowns, bumper cars, hook-a-duck ducks, balloons, a candy floss monster
  7. **Jungle Temple**: cheeky monkeys, snakes, a crocodile, a gorilla, parrots
  8. **Desert Pyramids**: scarab beetles, cobras, mummies, walking coffins, vultures and a grumpy camel, with giant pyramids, a sphinx and obelisks behind
  9. **Snowy Mountain**: evil snowmen, sliding penguins, giant snowballs, icicles, a yeti
  10. **Pirate Ship**: pirates, cannons, octopus tentacles, rolling barrels
  11. **Candy Land**: gummy bears, lollipop soldiers, jellies, gingerbread men
  12. **Army Base**: tanks firing shells, alien paratroopers, barbed wire
  13. **Neon Future** (movie night): skater punks, robot dogs, holograms, flying cars
  14. **Robot Rampage** (movie night): marching robots, rolling bots, sparky drones, crushing pistons
  15. **Haunted Library** (movie night): flying books, ghost librarians, walking candles, runaway book carts
  16. **Toy Shop Mayhem** (movie night): tin soldiers, chattering teeth, jack-in-the-boxes, toy cars
  17. **Volcano Island** (movie night): raptors, lava blobs, pterodactyls, tiki warriors
  18. **Bob's Spaceship**: robots, laser turrets, drones, baby Bobs, and Bob himself
- Squashed monsters' heads explode into spinning pieces, with cartoon goo and flying eyeballs. The voice only announces the winner (it can be turned off in Settings), and the host bar only shows tips for new monsters and Bob
- Fifteen original themes, one to suit each place: Hot Dog Drop (city EDM), 8-Bit Bounce (woods), Surf Bum (beach), Haunted Halls (spooky organ, harpsichord and theremin for the museum), Hot Dog Disco (mall and candy), Big Top Bounce (circus), Jungle Rush (drum and bass), Sands of Bob (desert drums and oud), Snowy Sleigh (sleigh bells and glockenspiel), Yo Ho Hot Dog (sea shanty), March of the Goo (army march), Star Chase (synthwave for the spaceship), Neon Nights (80s synth-pop), Action Hero (80s action) and Beard Metal (Bob's chase). Pick one or shuffle in Settings. The music is pre-rendered into seamless loops when the game loads, so it doesn't crackle or break up during long sessions
- A shared online scoreboard (Everyone) plus a per-device board (This device)
- Recorded sound effects live in `public/sounds/` (`hit.mp3` plays when he gets hit)
- Each stop takes about a minute. Stops you've reached can be picked from **Stops** on the title screen
- **Settings** (title screen, or the pause button in a stop): music on/off and volume, soundtrack, sound effects volume, host voice, screen shake, and Full or Fast graphics. Fast turns off the lighting and blur effects for older phones; the game also switches to Fast by itself if it's running slowly and you haven't picked
- Graphics: hazy depth on far scenery, soft-focus backgrounds, per-place lighting and colour, sun rays, weather and particles (leaves, snow, confetti, embers, sprinkles, warp streaks), a blurred foreground layer, running and landing dust, and a glassy HUD

The game is plain HTML and JavaScript in `public/` (open `public/index.html` to play offline).
It's deployed as the Cloudflare Worker `greysonetestgame` (`wrangler.jsonc`): the Worker in `worker/index.js` serves the game and a small shared scoreboard at `/api/scores`, stored in a SQLite-backed Durable Object, so there's nothing to set up in the dashboard.
