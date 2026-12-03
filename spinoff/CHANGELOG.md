# Changelog

What's new in Donut Fighters, the L.Y.S. spinoff.

## Unreleased

- **Eyes that look around.** Every character's eyes now glance about on their own, holding still a moment and
  then darting somewhere new, with a blink on a big glance. The shine in each eye stays put while the pupil moves
  under it, so the eyes look bright and wet instead of painted on.
- **Heads that move like a bird's.** A head holds still, then snaps round to what it's watching, eyes first.

## 0.0.9 — 2026-11-09: A turtle, a dragon and the first generated level

### Two new animals
- **Shelly the turtle 🐢** is a snapping turtle made round and burly: a big soft neck with folds, big low eyes, a
  blunt round head, stubby legs, and a painted turtle's colours. She's green with a yellow plastron (the plates
  underneath, fitted like a real one's), a dark shell with a bright rim, and bright stripes on her head and neck, all
  worked out from the fur.
- **Ember the dragon 🐉** is cute, not scary, and has no wings: a big round head, a snout like a bearded dragon's, big
  curled ivory horns, a big soft crest and back spikes, overlapping scales painted all over (head, arms and legs too),
  an alligator's belly of chevron plates from the neck to under the tail, and a short curled tail with a spade tip.
- Pick either one in the fighter chooser (🐾), alongside the lion, llama and owl.

### Levels
- **Level 5, the first generated level:** made by the level generator rather than by hand, the same layout every
  time: a hill, narrow gaps, a shelf too high to jump to without the step beside it, and syrup. Double jumps
  and chasing bad guys, as on level 4, and two bad guys. The bad guys grow by one a level from here.
- **Bad guys bump each other.** They used to walk through each other like the heroes do, so a pack of them chasing
  the same donut stacked into what looked like one bad guy with an afterimage. Now they jostle and jam doorways;
  heroes still pass through each other.

### For the designer (species checker)
- **The turtle's defaults are your Zephyr's shape:** green with a yellow plastron, low eyes, broad and short, with the
  shoulders set a little wider (0.82) so the arms hang and swing clear of the body, and a slightly longer neck (0.095)
  so scarves sit under the eyes. Scarves and shawls fit her: a shawl rides up over arms set that high.
- **A new dance, the booty shake, a taunt:** back turned, sat back as into a chair and bent right over so the bum sticks
  out, a look back over the shoulder, wiggle wiggle with the tail wagging, a slap on the bum, and round again. Every
  animal has it, in the dance menu here and in dress-up. Not yet a move in a match.
- **Menus by part of the body:** Character, Look (with the paint sliders named by style), Body, Head & face (eyes, face
  paint and each animal's own face parts together), Coat, Tail, Rig, Animation (raw pose sliders tucked into a debug
  folder), View. Saved settings still load.
- **Dress-up** shows however many animals there are.
- **Five slots** (A to E, one per animal; partners A↔B and C↔D square up, E faces D), and **edit all slots at once**: a
  trait changed on one goes to every slot whose animal has it.
- **Accent stroke size:** the lion's mane and the llama's wool get their own fur stroke size slider ("fur accent stroke
  size"), apart from the rest of the fur.
- **New paint defaults**, picked in the checker: broad fur planes on the body, small busy ones on the mane and wool,
  softer band edges, a stronger ink fray and feather rows. The checker opens with the game's look switched on.
- **The look is the default everywhere:** painterly, shaped faces, eye glint and look-at are on for every character, in
  this game and in the yarn shop (which keeps its own yarn-shop colours). `?plain` still turns it off here.

### Under the hood
- **New animals are easy to add:** one list of species, each animal describing itself (its emoji, first fur colour,
  coat colour, where its gloves go), shared building blocks, and a step-by-step recipe
  (`ai_planning_sessions/characters/ADDING-A-SPECIES.md`). The turtle and the dragon were made with it.
- **The match code is in reusable pieces:** the stage, getting round it, fighting, the build round and the donut game
  each in their own file, so a different game could take the levels without the fighting, or the fighting without the
  levels. A recorded set of matches checks that nothing plays any differently.
- **Fixed:** 👋 while waiting for the next round was wired twice; it waves bye once now.

## 0.0.8 — 2026-11-05: Characters that look alive

The first art pass. Before and after: `ai_planning_sessions/characters/EVOLUTION.md`.

### Characters that look alive (every fighter, in every match)
- **They square up.** A fighter looks at the nearest bad guy whenever one is close enough to hit, so two
  fighters face off before they swing. Otherwise it looks at the spot you tapped until it gets there. The eyes
  move a moment before the head does.
- **Painted.** Lions and llamas have broad flat colour planes for fur, like Franz Marc's blue horse; owls are
  an ink wash with dark feather rows and a ragged outline. Painted fighters are never darker than plain ones.
- **Cuter faces.** A curled owl beak, a split llama lip, a lion's triangle nose and whisker pads. Shapes only,
  no drawn-on lines.
- **A glint in every eye.**
- To compare with the old look, add `?plain` to the page's address.

### Game face paint
- **Pick your face paint** in the fighter chooser (🎭): rings round the eyes, slashes under the eyes, or a
  heart on one cheek, in the colour opposite your fur on the colour wheel. Computer fighters wear it too.
  More to unlock later.

### Fighting
- **A knocked-loose donut flies with whoever was carrying it**, landing just past them, so a big hit doesn't
  leave you metres from your donut while a bad guy lands right on top of its own.

### For the designer (species checker)
- A **style** menu to switch each look on and off and compare, with live sliders for the paint (bands, band
  spacing, brush, fur stroke size, ink fray, feather rows) and a **match camera** that shows a character as a
  match does.
- **Eyes & face** settings: face paint, its size, placement and colour (a picker that shows the colour worked out
  from the fur until you pick one).
- **Randomise** uses the game's bright fur colours, so a checker character looks like one in a match.

## 0.0.7 — 2026-11-04: Tricks, trick shots and the sweep

### Fighting
- **A secret move: the sweep.** Hold 🦶 (or X) until the button fills, then let go: you drop low and sweep your
  leg all the way round the floor, tripping every bad guy around you onto their back for a moment, then freeze in a
  kung fu pose. An ink line follows your foot round. A tap is still a kick.
- **Trick shots.** With a trick on your gloves, sword or scythe, hold 🥊: you wind up, the button fills, and the
  longer you hold, the further your trick flies off your swing when you let go. Each trick has its own range (a shooting star goes furthest, a bubble
  drifts slowly). Hold too long and it fizzles, and 🦶 while you hold drops it. A tap is still a punch.
- **Hit someone while they're down and they skid.** A bad guy on their back slides away along the floor when you
  punch or kick them, still lying flat, and you can skid them right off the edge.
- **A bad guy who walks past you still gets hit.** If there's nothing to hit in front of you and a bad guy is
  right behind you, 🥊 or 🦶 turns you round to face them first. Punching while you walk away works too: you
  keep facing them until the punch is done. Gloves, sword, scythe and hammer all do it, on a tablet or a keyboard.
- **Stomps you can actually land.** 🦶 in the air now pops you up a little into a backflip, then you
  dive. On the way down you steer onto the nearest bad guy below you, so you don't have to be right on top of
  them, just close. Press 🦶 on the way up instead and you spin round in a jump kick.
- **Smoother when walls come down.** A wall knocked over no longer makes the game stutter while its blocks fall.
- **Sword tricks follow the swing.** A sword's trick now stays on the tip of the blade all the way through the
  swing. Some leave a trail: their bits drop off the tip one by one along the arc and fly on the way the blade was
  going, so a swing draws a streak of stars through the air.
- **Tricks fade away.** At the end, a trick now fades out where it is instead of shrinking back into a dot.

### Dress up
- **New tricks for your gloves.** Tap your gloves again to go through them:
  - 🌟 **Star punch**: a line of shiny stars fired straight out of your fist.
  - ☄️ **Fireball**: a glowing ball of flames and lightning bolts.
  - 💗 **Love tap**: one big shiny pink heart that drifts out slowly.
  - 🍬 **Bubblegum pop**: a big bubble that shoots out, bobs, swells up and turns pink as it pops.
  - ⚡ **Power puff**: a ring of neon lightning that bursts forward off your punch.
  - 🪄 **Magic star**: a spiral of glowing mint hearts and twinkles that corkscrews out of your fist.
  - 💞 **Heart blast**: a star of outlined pink, purple, blue and white hearts blasted out wide.
  - ☀️ **Smite of light**: glowing streaks of light that shoot out one after another and curve up, like a beam.
  - 💨 **Speed lines**: shiny silver streaks that zip out of your punch.
  - ⛈️ **Lightning storm**: a spiral of glowing orange, yellow and white bolts that flicker and shrink away.
  - ⚛️ **Atomic ball**: glowing sunset donuts whirling round each other that swell up as they fly.
- **New tricks for your sword.** 🌠 **Shooting star**: a trail of tiny glowing stars along your swing. The sword
  can do 🍬 **Bubblegum pop** too, swelling right on its tip, and ☀️ **Smite of light**, which spreads its streaks
  of light along your swing, 💨 **Speed lines**, ⛈️ **Lightning storm** and ⚛️ **Atomic ball** too.
- **A new trick for the Greathammer.** Tap the hammer again: 🌩️ lightning, or 💥 **Zap**, a big glowing green
  ZAP! on the hammer's head.
- **Owls get proper tails.** A new owl's tail is longer, and random owls get anything from short to very long,
  so owls look more different from each other (the longest go to owls with long legs, so tails stay off the floor).
- **The flame is a real fire.** 🔥 is now a cartoon flame with embers flying off it, and off your gloves it flies
  the way you punched.

### For grown-ups: the dance lab
- **Gymnastics in the species checker.** A back tuck, a wuxia sweep turn (one low spin with the leg along the
  floor, then a kung fu freeze), and Simone Biles's skills: her beam dismount, her floor Biles, the triple-double,
  the Yurchenko double pike, and the beam dismount ending in her 2½ wolf turn. A "side view" switch shows the flips
  side on, and a slow-motion dial slows any dance down.
- **Leotards.** Each Biles move sparkles in one of her leotards' colours: Rio 2016 red, the Rio Games' colours,
  Tokyo's red-white-blue fade, Paris "power red", and Paris's night-sky blue. The sparkles cling to the body and
  leave a trail through the air that draws each flip.
- **Uptown Funk** gets sunglasses for the strut and neon speed lines off every snap; the wuxia sweep leaves an ink
  line round the floor.

### For grown-ups: the trick workshop
- **Make new tricks.** Open the fighter chooser with `?debug=1` and a 🧪 button shows up: tap your gloves or your
  sword again to roll a random trick and see its recipe. Open it with `?debug_menu=1` for the full workshop: sliders
  down the left for everything about a trick, your fighter at the size it is in a real fight, punching on a loop so
  you can watch, and buttons to copy a recipe out and paste one back in (📥 reads the clipboard, and says what's
  wrong if it isn't a recipe). Sliders that don't do anything for the trick you've got go grey, and hovering says
  why.
- **What a trick can be.** A trick is lots of little bits:
  - **Shapes:** balls, bubbles, stars, hearts, music notes, flames, lightning bolts, streaks, twinkles, donuts,
    balls of yarn, gems, teardrops, petals, swirls, and words or emoji (POW!, BAM!, ZAP!, 🍩, 💖, ✨…). Each
    trick has one main shape, and can have small twinkles sprinkled in.
  - **Colours:** one family per trick: sunset, sea, berry, lime, candle, mint, ice, gold, bubblegum, galaxy,
    grape, ember, or riot (a bit of everything).
  - **Finishes:** flat paper, glowing, neon (a white-hot middle in a bright glow of its colour), cartoon, sticker
    (cartoon with a white outline), shiny candy, chrome, glitter, or knitted yarn. Everything but paper and the
    glows is puffy, so the light catches it.
  - **Where the bits start:** a scattered ball, all in the middle, a ring, a line, a spiral, a heart or a star.
  - **How they move:** how long they last, how fast they spin, how far they fly, how much they spread along the
    punch and across it, all at once or one after another, bending up or down, wiggling, corkscrewing, shooting
    out and slowing down, growing or shrinking, flickering, and changing colour as they go.
- **Better rolls.** The dice now roll inside what's been picked as favourites so far, instead of anywhere: spins
  that are still, slow or fast, never in between, 6 to 24 bits or one big one, and so on.

## 0.0.6 — 2026-11-01: The Greathammer and the chasing level

### Dress up
- **The Greathammer.** Beat level 4 and a fourth choice shows up: a ridiculously huge, spiked, grey-and-black
  hammer, bigger than you, that looks like it wandered in from a much scarier game. It's forged, faceted metal
  engraved with Celtic knots, with cracks that glow in the colour you pick and lightning crackling off it when it
  hits. It swings like the sword. Hold 🥊 and a see-through path shows where it will fly; keep holding and the
  loop gets bigger. Let go and it flies round the loop like a boomerang and comes back to your hand. If it hits
  a bad guy or a bad-guy block on the way, it knocks them flying and is back in your hand straight away.
- **Play a bad guy! 🥷** Tap 🥷 on the fighter chooser and your fighter turns into a bad guy, in bad-guy grey,
  black and purple. You still pick your animal, hat, cape, bag and weapon, and a bad guy gets every weapon,
  Greathammer throw and all. Bad guys only play in a room with heroes: open one with 🏠 or join with 🔑, and you
  take the bad guy's place. Tap 🥷 again to go back to your own colours.

### Levels
- **Level 4: the bad guy fights back.** Beat level 3 and level 4 opens: a flat level where each team's
  shelf sits near the edge of the stage. There's still only one bad guy, but it's faster now, and if you
  run past it with a donut it chases you and punches. Get punched near the edge and you'll fly off!

### Fighting
- **Every punch reads.** The jab now winds up and turns almost as far as the cross, the uppercut crouches deeper
  and comes up higher, and every punch stays out at full reach a little longer before it comes back. It's still the
  same punch, just as fast: you can see which one it was.
- **Bubbles, sparkles and flames you can see in a fight.** They used to flicker at a third of their size for a
  moment. Now every punch shows them as big as on the dress-up page, and off a glove they fly on the way the punch
  went (forward for a jab or cross, up for an uppercut), spreading out, instead of going back with your fist.

### Playing on a laptop
- **Keyboard keys.** ← → walk, ↑ walks to the back and ↓ to the front, Space jumps (twice for the double jump),
  Z punches (hold it to aim the Greathammer, just like holding 🥊) and X kicks. Clicking does what a tap does. Press
  any other key and a card in the corner shows the keys; it goes away as soon as you play. Walking with the keys
  stops at the edge, just like tapping.

### Building
- **⬇️ only shows where your pancake can go.** Carrying a pancake, walk out of your end of the stage, or up to a
  stack that's already as tall as it can be, and ⬇️ disappears. Walk back and it's there again.
- **Pancakes go where you tap.** Carrying a pancake, tap the spot you want it and your fighter walks up next
  to that spot, facing it, so ⬇️ puts the pancake right where you tapped, not a step past you.

### Donuts
- **One donut at a time for bad guys.** Knock a bad guy's donut loose and it can't grab a fresh one from your
  shelf while its dropped one is still on the floor: it goes back to pick it up instead, so kicking it into your
  shelf no longer spills all your donuts on the floor.

### End card
- **You'll know when you've won something new.** Beat a level that unlocks a sword or the scythe and a
  bouncing button pops up on the score card with the new thing, ✨ and ✏️ on it. Tap it to go and dress up: the
  dress-up page opens on the weapons, so your new one is right there.

### Fixes
- **No more getting stuck on ⏳.** A tablet that's slow to load the round tries again by itself after a few
  seconds, and 👋 under ⏳ always takes you back to the lobby.
- **Other players walk smoothly on a fast screen.** On a laptop or other fast screen in someone else's room,
  walking players stuttered, stopping and jumping, while the bad guy looked fine. Now everyone walks smoothly.

## 0.0.5 — 2026-10-17: The Music Scythe and the jumping level

### Dress up
- **The Music Scythe!** Beat level 2 and a third choice shows up next to the 🥊 gloves and the sword: a
  short pole with a glowing blue moon-shaped blade, a point on top and a star at the bottom, drawn by
  Stella. Hold it in both hands and it stabs and chops just like the sword, with sparkles, stars, hearts
  and music notes flying out past its point every time you swing. The pole comes in any colour; the blade
  always glows blue.

### Levels
- **Level 3: the jumping level.** Beat level 2 and level 3 opens. Each team's donut shelf is up on a tall
  pancake tower, too tall to jump onto from the floor. Jump onto the step in front of it, then tap the top:
  your fighter jumps, and jumps again in the air to get up. The middle has pancake stacks to jump on too.
  There's a build round with 5 pancakes each, and one slow bad guy, but this one can knock you off. Try
  punching it while it's jumping!

### Fighting
- **Double jump by tapping twice.** Tap just above your fighter's head to jump, then tap there again any
  time in the air: it jumps again at the top. No timing needed.
- **The sword and scythe slash is a big chop you can see.** The blade swings up over your head and down
  in front, with a white swoosh behind it. The old flat swing round the front was hard to see.
- **Bumping into someone never knocks you off a ledge.** Only a hit can send you over the edge.

### Building
- **Stand in your gap to stop the bad guy.** Stand in a gap next to your blocks and the bad guy can't
  shove you out of the way any more: it stops and kicks your blocks, which gives you time to knock it
  back. Without blocks beside you, it still pushes past.
- **The box showing where your pancake goes is easy to see.** Its outline is thick now, even on a phone.

### Fixes
- **Playing on a phone works better.** On the dress-up page every hat, cape and bag shows, wrapping onto
  a second line instead of hiding off the edge. Turned sideways, the room code keys and the level numbers
  spread out in wider rows, so they all fit on the screen. Held upright, the lobby's big buttons shrink just
  enough to fit four in a row. The lobby's fighters fill the screen again after you turn the phone.
- **Punches, kicks and swords move on slower tablets.** They used to jump between a few still poses.
  Now every swing shows as a movement, even if it shows a moment late. On other players' tablets,
  swings move smoothly too.
- **White outfits show on the dress-up page.** A white hat, cape, bag or sword now has an outline, so it
  doesn't disappear into its white button.
- **The colour you pick stays in the middle of its circle** on the dress-up page. It used to slip off-centre.

## 0.0.4 — 2026-10-17

### Dress up
- **Swords!** Beat level 1 and a sword shows up next to the 🥊 boxing gloves on the dress-up page. Pick
  one or the other, in any colour. It's a chunky toy sword with its own moves: 🥊 stabs straight
  ahead, then slashes across, then stabs up at the sky, with a whoosh. A sword makes you a bit wider, so
  your hits land a little further out, and you're a little easier to hit.
- **Change your outfit without leaving your friends.** In a room, ✏️ is there in the lobby and on the
  score card between rounds. Dress up and tap 👍: you're still in the room, and everyone sees your new
  look. If the next round starts while you're dressing up, you wait with ⏳ and play the one after.
- **Tricks.** Tap your gloves or your sword again for a ✨ sparkle, 🫧 bubbles or a 🔥 flame that pops out
  when your punch lands. Tap again for the next one. Your fighter shows it off on the dress-up page, so
  you can see what each one does before you play.

### Levels
- **Pick where to play.** 👍 in the lobby (instead of ▶️) shows the stages to choose from (🥞 breakfast
  for now), then a number pad of levels. Only the levels you have reached have a number; tap one
  and ▶️ to play it. In a room, the host picks and everyone else waits in the lobby until the host
  taps ▶️. A room only offers levels that everyone in it has reached.
- **Win a level to unlock the next one.** After a win, ▶️ on the score card plays the next level;
  after a loss or a tie it plays the same one again. Your tablet remembers how far you've got,
  even if you make a new fighter.

### Building
- **Build a wall before the match.** On level 2 a match starts with building time. Your blocks are
  the little heap next to you, topped in your own colour. Tap the heap to pick one up, walk to where
  you want it, and press ⬇️ to put it down in front of you; the outline shows where it will go. Stack
  blocks two high, too tall for anyone to jump. Tap one of your own blocks to pick it back up (not
  one with a friend's block on top).
- **👍 when you're ready.** The match starts when everyone has tapped 👍; tap it again if you want
  to keep building. Grown-ups and kids who can read can hold 👍 for two seconds to start straight away.
  Then 🥊 and 🦶 pop back in and the clock starts.

### Bad guys
- **A bad guy comes for your donuts on level 2.** It runs to your shelf, grabs a donut and runs home
  with it. A wall one block high it just jumps; a taller wall it kicks down, one block at a time.
  Once it has one of your donuts, it goes home and guards its shelf, so you have to knock it out of
  the way to get your donut back. On level 2 it never hits you, only your blocks.
- **The level 2 bad guy is slower.** It walks at a fifth of your speed and hops slowly too, so you can
  catch it, and it can't hop out of the way of your punch.
- **More room to knock the bad guy off on level 2.** The bad guys' deck, where their donuts are, is
  twice as deep, so up there you can kick the bad guy off the end of the stage from anywhere along it.

### Fighting
- **Everyone has their own start spot.** Each hero starts the match in a spot of their own, out in
  front of the shelf, with room beside them for their blocks. Every tablet puts everyone in the same spots.
- **Bad guys guard their donuts.** Tap a shelf with a bad guy standing in front of it and you walk
  up to the bad guy instead, and it shakes "no". Knock it out of the way and you grab a donut. Kick
  the dummy off the stage and it pops back in right in front of its donuts, after a few seconds.

### Fixes
- **After you knock someone off, they take a few seconds to come back**, so you can grab a donut. A
  big 3, 2, 1 counts down over the spot where they'll drop back in. It's the same for you.
- **You can put blocks in more places.** Right up against the deck, the fence or the end of your side,
  ⬇️ puts the block at your feet instead of shaking its head.
- **Stacking blocks works every time.** Tapping one of your blocks while you carry another turns you to
  face it, and ⬇️ stacks the new one on top. Before, the block you tapped could jump back into your
  hands, or you got a head-shake, so you couldn't plug a gap with more than one block. Big fighters
  (a cape, a sword) now put blocks down in front of them too, not short of where they're looking.
- **Tapping a bad guy takes you the short way.** You walk straight up to it from the side you came
  from, facing it, so your kick sends it off the way you were heading. Before, you were sometimes walked
  all the way round it.
- **Big fighters fit everywhere.** A big fighter could get stuck at level 2's fence gap, beside a step up
  or between a pillar and a trampoline. The gaps are wider now, and a big fighter finds a way round, or
  tries again, instead of pushing on the spot. Every level is now checked with the biggest fighter before it ships.
- **The lobby fits on a tablet that isn't fullscreen.** Picking a level, the bottom buttons were hidden
  under the browser's bars. Now 👋 and ▶️ sit beside the level numbers, so it all fits, and the lobby
  stops above the bars and scrolls if a screen is shorter still.
- **You can bank anywhere along your shelf.** With blocks in front of the middle of it, the open ends
  bank too, and tapping the shelf walks you to the nearest open spot. The shelf is also solid all the
  way to its ends now.
- **Fighters fit where they look like they fit.** A tail, a capelet or a sword no longer makes a fighter
  bump into things from further away. You can stand on your deck behind a block in front of your shelf
  without being pushed off.
- **The level 2 bad guy doesn't get stuck at walls.** It could stand pushing into a deck or a wall forever;
  now it hops up and kicks through like it should.
- **Knocking a bad guy off doesn't send you to its donuts.** If you were chasing it, you stop where
  you are instead of following it back to its shelf.
- **You can't get stuck on top of your own blocks** any more, or a friend's: tap where you want to go
  and your fighter steps off.
- **Syrup is easy to spot.** It's a darker, thicker syrup now, so you can see the sticky puddles on the
  waffle even on a small tablet. The waffle's holes, the top of the pancake hill and the cake stage's gumdrop
  hill are a little darker too, so an orange or green fighter stands out on them.
- **Matches start more reliably on tablets.** Pressing ▶️ sometimes left both tablets stuck on an empty
  stage with only the score showing. When the game is played from a computer at home (`serve.py`), it now
  loads over far fewer connections, so a match comes up every time. Playing from the website was already
  fine.
- **Matches come up faster, and you see ⏳ straight away.** After ▶️ the ⏳ shows at once instead of a
  blank screen. While it waits for the other tablets, your tablet already sets up the stage and your
  fighter, so the match starts sooner once everyone's there, and the first moment of play doesn't stutter.
  On the dress-up page the choices show up straight away, before your fighter appears.

## 0.0.3 — 2026-10-16: Combos, and playing together that holds

### Play together
- **Playing together is much more reliable.** Tablets stay connected from the lobby through every
  round, so starting a match and ▶️ for the next round no longer leave anyone stuck on ⏳.
  - A friend who taps 🔑 and the code while the host is still on ⏳ comes along into this match.
  - A friend who goes back to the lobby mid-match and types the code again is back in the match.
  - If the host's game reloads mid-match, everyone starts the round again together.
  - If a tablet's game reloads while its fighter was sitting (screen off), the fighter stands back up.
  - Opening the lobby or a match from an old link goes through 🍩👆 first, so it stays connected too.
- Your own fighter walks smoothly on every tablet, not just the host's: it no longer stutters and
  jumps when the Wi-Fi is busy.
- **Late friends play the next round.** Tap 🔑 and the room's code while a match is on: your
  fighter waits in the lobby with ⏳ (👋 to leave), and when the host taps ▶️ on the end card you
  come along into the next round.
- The room's code (🍩🧁🍪🍒🍓🍰) shows on the end card, the ⏸ card and the ⏳ card, so a late friend
  can find it.
- When time runs out, the score shows on its own first; tap 👍 (or anywhere on it) to get ▶️ and
  👋, with the room's code underneath.

### Fighting
- **Punches look like punches**, and every punch that lands on a bad guy, the dummy or a fort brick moves you along a string: jab, cross, uppercut, uppercut, and round again. A miss waits; only a pause of a couple of seconds starts you again at jab, so chasing a bad guy you knocked back keeps your string going.
- **Kicks come in twos**: a quick front kick, and once it lands, a big movie-style thrust kick: the fighter throws its whole body way back, arms and head flung behind, and lunges in foot-first. Then round again; a miss waits, a pause starts again.

### Fixes
- A fighter whose bag is full shakes its head again when it tries for another donut.
- Fighters' legs keep up when they run: no more feet skating along under a gliding body.
- **Brighter colours, as you picked them.** Fighters, treats and sprinkles were coming out washed out
  and pastel. Now loud colours like hot pink stay hot pink, and the colour buttons on the fighter
  screen match the 3D fighter.
- The colour buttons go in rainbow order, and no two look alike any more (the two blues and the two
  pinks moved apart). A colour you already picked moves to the nearest new one.

### Buttons
- 👍 means "done, next" everywhere: the fighter chooser's ✅ is now 👍.

## 0.0.2 — 2026-10-15: Play together

### Play together
- **Play a match together.** In a room, the tablet that opened it (🏠) has ▶️: tap it and every
  tablet in the room goes to the same stage, everyone a hero against the training dummy. ⏳
  shows while everyone arrives, with 👋 to go back. Only the host can start.
- Tablets find each other within a few seconds when a match starts, even when their clocks are a
  little apart and lots of tablets share one home Wi-Fi.
- Each tablet's camera follows its own fighter.
- ⏸ on the host pauses everyone. Leaving the screen on the host pauses everyone too; leaving it
  on another tablet makes that fighter sit down until you're back.
- If the host leaves, everyone else sees 🏠💨 and 👋 back to the lobby.
- When time runs out, the end card shows on every tablet; ▶️ on the host plays again together.

### Playing at home
- **Tap 🍩👆 to play.** The game starts with one big button: tap it and the game fills the whole
  screen, and stays that way from the fighter chooser to the lobby to the match. Add the game to
  the home screen to hide the browser's bars for good.
- Pinching and double-tapping no longer zoom the game. (Triple-tap zoom is a tablet accessibility
  setting; turn it off in the tablet's settings if it gets in the way.)
- Served from a computer at home, the game needs its `https://` address so tablets can find each
  other; the first time, each tablet asks you to trust it once. An old `http://` link goes to the
  `https://` one.

### Small tablets
- The score and clock are much smaller, and the 🥊 🦶 ⏸️ 👋 buttons shrink to fit small tablets.
- The end card and pause card shrink to fit a small tablet turned sideways.

### Stages
- **Two stages, breakfast and cake.** While there's no button for it, pick one in the address:
  `play.html?stage=breakfast` or `play.html?stage=cake`. Plain `play.html` is still the practice
  stage where you break into the bad guys' fort.
- **Surprise stages, for testing.** Add `&seed=` with a number, and `&difficulty=1` to `5`, for a
  made-up stage (for example `play.html?stage=cake&difficulty=3&seed=8`): walls, gaps, syrup and
  hills laid out fresh from the number, the same stage every time for the same number, and fair
  to both sides. Higher difficulty adds narrower gaps, choke points and a higher deck. Surprise
  stages never put a donut somewhere you can't reach.
- The bad guys' wall in practice now goes all the way across and is too tall to jump: punch or
  kick a brick out of it to get to their shelf.
- **Butter is slippery.** On breakfast, step on a shiny yellow butter slick and you slide: it's
  hard to stop and turn, and you skid past where you tapped, then come back.
- **Cake is bouncy.** Every jump on cake goes half as high again, and you squish when you land.
- **Icing trampolines.** Bright blue icing pads with a pink rim on cake launch you way up when
  you step or land on one, and squash when they do.
- **A crazy tall cake stage,** with high decks you can only reach with a cake jump and a giant
  gumdrop tower in the middle you can only get up by bouncing off the trampoline in front of it.
- The butter and syrup that were only painted on the pancake hill are gone, so any butter you
  see is real and slippery.

### Fixes
- The hit wobble no longer goes glitchy-fast late in a round, or as a fighter calms down.

## 0.0.1 — 2026-10-14: Fun to hit, one tablet

### Choose a fighter
- Pick a lion, a llama or an owl, then its fur from twelve loud colours.
- Dress it in a hat, a cape and a bag, each in your own colour, and pick your boxing gloves.
  The owl wears its gloves on its wing tips.
- Tap the hat or cape you're already wearing to knit it in a new stitch: rib, garter, cable,
  crochet, waffle or lace.
- 🎲 makes a surprise fighter. Your fighter is saved as you go, with no save button.

### Lobby
- 🏠 opens a room with a four-treat code; 🔑 joins one by tapping the code in. Everyone in the
  room stands together on the floor.
- **Games stay in your home.** Tablets only play with other tablets on the same home Wi-Fi, and
  your fighters and games are never sent anywhere else. The internet is used just to load the
  game and to pass a scrambled hello so your tablets can find each other.

### Practice
- ▶️ in the lobby plays by yourself against a training dummy on a breakfast stage you can walk
  all around: across the waffle floor, toward the camera, away from it, and up onto the stacks
  of waffles and the big stack of pancakes in the middle.
- You can't walk through bad guys any more: bump into one and you shove them aside.
- Sticky syrup puddles slow you down.
- Falling off a waffle stack, you keep facing the way you walked off instead of spinning round. There's one in each gap around the bad guys' wall: wade
  through, or smash the wall instead.
- The more hits a fighter takes, the more it wobbles, and the further your next hit sends it.
  Knock a really wobbly one off the stage to spill its donut. Leave it alone for a few seconds
  and it steadies again.
- Tap where you want to go, 🥊 to punch and 🦶 to kick. Hits land with a BAM, a little freeze and
  a wobble; knock down the bad guys' wall of pancake stacks, stuck together with purple whipped
  cream (they burst into sprinkles), or find the gap in it.
- Grab a donut and it flies into your bag. Steal one from the bad guys' shelf for a happy dance, then run it home for
  confetti. Your bag holds one donut: try for a second and your fighter shakes its head.
- ⏸ pauses the game, clock and all; ▶️ plays on. Leaving the screen pauses it too, and the screen
  stays awake while you play.
- When time runs out, a card shows who has more donuts and gives the winners a 🏆, with ▶️ to play again and 👋 back to the
  lobby.
