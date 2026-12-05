# Jumpy Jumpy

A game-show runner made up by Greyson.

A man with a big beard and ripped clothes enters the TV game show **Jumpy Jumpy** with his big fluffy dog (who has a bit of dirt in his ear). The show goes on tour, and to win the one million pound jackpot he has to get through nine places full of monsters, plus slimy green aliens and **Bob**, a wobbly black gooey monster with clawy ears and creepy hands.

- **Tap** to hop, **hold** to jump higher, **duck** (button bottom-left, or the down arrow) to get under low signs, branches and banners. Duck in mid-air to drop fast
- Grab **hot dogs** to pull the finish flag closer. Golden hot dogs count as three
- Land on a monster's head to **squash** it, and chain stomps for bonus money. Spiky ones (hedgehogs, bees, ghosts, barbed wire, shells) can't be squashed
- **Golden scissors** appear once on every stop. Grab them for a makeover: from sleeping rough, to a fresh trim, smart casual, suited, big shot, a top-hatted high roller, a hairy-chested beach hunk, a movie star, and finally King of the World with a crown and cape. The dog gets cleaned up and dressed up too. The more money in the bank, the more bling (gold chain, medallion, sparkles)
- Grabbing the scissors makes a huge rainbow unicorn fly out of his bum. Reaching the end of a stop plays one of three routines in turn: a hot dog cannon, wink, fart and cool strut; being violently sick and passing out (then the dog eats it); or a heel click, headspin and POW
- Beating the show: a mansion, a supercar and a fancy lady, while the dog gets a gold collar, a velvet bed and a poodle girlfriend
- **Bob chases you** partway through each stop. Grab hot dogs to get away from him
- Twelve stops, each with its own monsters:
  1. **City Streets**: pigeons, rats, hopping bins, a runaway taxi
  2. **Wild Woods**: jumping frogs, hedgehogs, bees, a grizzly bear, falling acorns
  3. **Sunny Beach**: crabs, dive-bombing seagulls, beach balls, flying fish, sandcastles
  4. **Spooky Museum**: mummies, a T-rex skeleton, ghosts, lasers
  5. **Mega Mall**: runaway trolleys, moving mannequins, a mall cop, bouncy balls
  6. **Fun Fair**: clowns, bumper cars, hook-a-duck ducks, balloons, a candy floss monster
  7. **Jungle Temple**: cheeky monkeys, snakes, a crocodile, a gorilla, parrots
  8. **Snowy Mountain**: evil snowmen, sliding penguins, giant snowballs, icicles, a yeti
  9. **Pirate Ship**: pirates, cannons, octopus tentacles, rolling barrels
  10. **Candy Land**: gummy bears, lollipop soldiers, jellies, gingerbread men
  11. **Army Base**: tanks firing shells, alien paratroopers, barbed wire
  12. **Bob's Spaceship**: robots, laser turrets, drones, baby Bobs, and Bob himself
- Squashed monsters' heads explode into spinning pieces, with cartoon goo and flying eyeballs. The voice only announces the winner (it can be turned off on the title screen), and the host bar only shows tips for new monsters and Bob
- Two original synth themes: a heavy metal one (also Bob's chase theme) and a party EDM one with a build-up and drop. Each stop uses one of them
- A shared online scoreboard (Everyone) plus a per-device board (This device)
- Recorded sound effects live in `public/sounds/` (`hit.mp3` plays when he gets hit)
- Each stop takes about a minute. Stops you've reached can be picked from the title screen

The game is plain HTML and JavaScript in `public/` (open `public/index.html` to play offline).
It's deployed as the Cloudflare Worker `greysonetestgame` (`wrangler.jsonc`): the Worker in `worker/index.js` serves the game and a small shared scoreboard at `/api/scores`, stored in a SQLite-backed Durable Object, so there's nothing to set up in the dashboard.
