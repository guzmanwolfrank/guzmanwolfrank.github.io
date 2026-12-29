![WOLF banner](docs/banner.png)

# Wolf: Escape from the Bronx!

A 16-bit, SNES-style side-scrolling beat-'em-up built with **Phaser 3** and plain JavaScript. Ride your skateboard through the Bronx, Wall Street, a zombie-infested hospital and Maryland, beat zombies, witches, nurses and bosses, and rescue Allison.

![All sprites](docs/all_sprites.png)

## Play
Open **`index.html`** in Chrome, Edge or Firefox. It is one self-contained page: the Phaser engine, every sprite, the world map, the Wall Street and hospital backgrounds, the music and the sound effects are all inside it.
Stages 1-7 load their scrolling backgrounds from the web, so be online for those.

To host it on **GitHub Pages**: push this repo, then *Settings -> Pages -> Deploy from branch -> main / root*. The game is served at `https://<you>.github.io/<repo>/`.

## Controls
| Action | Keyboard | Xbox controller |
|---|---|---|
| Move (up/down = depth) | Arrow keys | Left stick / D-pad |
| Attack / fire weapon | Z | X |
| Kick (kickflip in the air) | X | B |
| Ollie (jump) | Space | A |
| Super: plátano (stash or 35% meter) / Sandal & Plantain (100%) | C | Y |
| Fireball (↓ ↘ → + attack) | V | RT |
| Weapon wheel (hold) | Q | LB |
| Quick-swap weapon | E | RB |
| Use (pull switches and levers) | R | Back / View (touch: USE) |
| Full screen | F | |
| CRT scanlines on/off | G | |
| Mute | M | |
| Start / confirm | Enter | Start / A |

**Map:** arrows or stick jump to the nearest stop in that direction, **1-9** jump straight to a stop, hover or click to select, **Enter / A / GO** to deploy. **Q / E** or **LB / RB** switch between **MAP**, **BRIEF** (mission briefing) and **STATS**.

## Stages
| # | Stop | Boss |
|---|---|---|
| 1 | Bronx Street | The Enforcer |
| 2 | Kingsbridge Bodega (lime power drink hidden in the 2nd crate) | Super Bully |
| 3 | 1 Train Platform | Patient Zero |
| 4 | UMD Campus Mall | The Undead Dean |
| 5 | Academic Mall | Prof. Rothwell |
| 6 | Maryland Suburb | Hood King |
| 7 | Super's Apartment (unlocks last) | The Super, then the rescue cut scene |
| 8 | Wall Street (Charging Bull stampedes, taxis) | The Hedge Fund Heavy |
| 9 | Mercy General Hospital (zombie nurses spit venom) | Head Nurse Havoc |

## Features
- Combos, launchers, juggles, wall bounces, hit-stop and comic-book impact bursts
- Weapons: bat, zap gun, water gun, slingshot, La Chancla; supers with Street Fighter-style cut-ins
- Skateboard ollies, kickflips and ramps
- Pickups: plantain stash (up to 9), salchichón (double strength), lime power drink (infinite ammo and bananas), first aid, food
- Smashable props, vending machines that shoot out items, GTA-style pedestrians, rats
- Witch quiz duels, poison venom and puddles, stage-clear celebration, rescue ending and credits
- Original bachata soundtrack and retro sound effects, synthesized live with Web Audio

## Project layout
```
index.html               the whole game in one page (open this)
src/game.js              game code: world scene, UI scene, music engine and sound effects
assets/sprites/          atlas.png + atlas.json (every sprite, with frame rectangles)
assets/backgrounds/      map, Wall Street and hospital backgrounds (embedded at build time)
assets/source/           original source sprite sheets
tools/build.py           builds index.html
tools/asset-pipeline/    Python scripts used to cut, key and pack the sprites
docs/all_sprites.png     every sprite on one labelled sheet
```

## Build
```
npm install      # installs Phaser 3.80.1
npm run build    # rebuilds index.html from src/ and assets/
```
The asset-pipeline scripts record how each sprite was cut and packed; they use absolute paths from the machine they were written on, so adjust the paths before re-running them.

## Adding real audio
List MP3/OGG files in `SOUND_FILES` / `MUSIC_FILES` in `src/game.js`; a listed file is used instead of the synthesized sound.

**Made by Wolfrank Guzman** · GitHub: [guzmanwolfrank](https://github.com/guzmanwolfrank)

Optimized for desktop browsers. An Xbox One controller is supported (plug it in or pair it, then press any button), and touch controls are included for mobile.

## New in this version
- **Fix:** the ending movie now plays only after you beat the Super's stage. Before, it could start after whichever board you cleared last, such as the dog park.
- **Clearer boss announcements:** every boss is shown solid on a dark spotlight panel.
- **Bipolar Betty shows up much more often:** she is in nearly every enemy wave in San Francisco, San Jose, the stadium, the dog park and Inwood Park.
- **Fix:** the boss portrait on the WARNING screen is now drawn solid and in full colour, above the dimmed background.
- **Spread-out fights:** enemies no longer arrive in a clump. They come in one after another, some from behind Wolf, and spread across five rows of the street. Enemies waiting their turn keep a wider ring around Wolf and pace back and forth.
- **More La Chola Gótica and Bipolar Betty:** both now appear in almost every enemy wave in the dog park and Inwood Park.
- **New villain, Bipolar Betty:** she stalks in, laughs, and throws cursed purple pills. She appears on all three California boards (Golden Gate Dash, San Jose and the Football Stadium).
- **La Chola Gótica** has new, detailed art: combat idle, strut, switchblade slash, chain swing and stagger. She appears on every California board (Golden Gate Dash, San Jose and the Football Stadium) and in both parks (the dog park and Inwood Park). She's still the stadium's mini-boss.
- **Boss presentations:** before every stage's boss, the fight pauses for a WARNING screen. The boss slides in with their name and "BOSS OF (stage)", then FIGHT!
- **Every stage now has a boss:** new bosses are The Mutant Hound (Inwood Park), Queen Yenta (dog park) and The Zombie C.E.O. (Midtown Trading Desk).
- **La Chola Gótica** now also shows up as a regular enemy across the California boards (Golden Gate Dash, San Jose and the Football Stadium). She's still the stadium's mini-boss too.
- **Inwood Park · 207th St** has a new, more detailed background: the playground, the ball fields, the caves, the Henry Hudson Bridge, the church, and the 207 St station.
- **San Jose Football Stadium** uses new, much clearer zombie art (linebacker #88, cheerleader, La Chola Gótica, coach, frat boy) plus new football and sports-drink icons.
- **Title screen** shows Xbox One controller support, the desktop note, and the credit.
- **New stage: San Jose Football Stadium** (on the map at the football field next to San Jose):
  - Zombie linebackers, zombie cheerleaders, zombie coaches who throw clipboards, frat boy zombies who toss cans, and the mini-boss **La Chola Gótica**.
  - Footballs lie around the field: pick them up and press C / Y to throw a spiral that hits hard.
  - Orange sports-drink bottles give +30 HP, Super meter and a speed burst.
- **Academic Mall has been retired.**
- **Kiss A and Kiss B** now also appear in Golden Gate Dash, San Jose, the Maryland Suburb and UMD Campus Mall.
- **San Jose:** tech bro zombies and zombie influencers are now the most common enemies, and the cheerleaders are gone from this stage.
- **Grappling hook as an equipped tool:** pick it on the weapon wheel and it stays in hand (the HUD shows it).
  - Hold attack (Z / X button) to aim: a dotted line and red crosshair appear, and ▲ ▼ raise or lower the aim.
  - Let go to throw. The braided rope flies out, the hook bites with a CLANK, and Wolf swings; press jump to let go.
  - USE / R still throws it at a default angle.
- **The trail behind Home** leads to Inwood Park · 207th St, then to the Canine Commons Dog Park the next time, taking turns. It no longer freezes.
- **The Hedge Fund Heavy** (Wall Street boss) has new solid art and more health.
- **The grappling hook is on the weapon wheel:** pick it and Wolf fires it straight away. USE / R still fires it any time.
- **Map:** 231st Street · Kingsbridge now sits just above the top of Manhattan, with Home right next to it.
- **HUD:** the weapon slot shows the real weapon art (and Wolf's punch for fists) instead of a blank box.
- **The lime drink is now "LIMONADA POWER!"**
- **Close-range hits:** enemies standing right on top of Wolf now take hits.
- **Z Exec** is solid and sharp, with twice the health and a harder hit.
- **Craps has been removed** from the casino.
- **Baccarat ties come up far more often:** bet Tie and it hits close to half the time at 9 to 1. Player and Banker bets win more often than they lose.
- **18th Street Subway:**
  - The station is taller, so the camera rises as you climb.
  - Easy small-step stairs, plus two ladders: hold ▲ or ▼ to climb, and let go to hang on.
  - Fewer turnstiles, and a 1 train rolls by behind the platform.
- **Baccarat:** pick Player, Banker or Tie, then the cards are dealt one at a time for suspense. The hand ends, then the table clears. The odds favour you even more.
- **Roulette:** press **X** to add another spot (number, colour, column…) to your bets; X again removes it.
- **CLEAR BETS button** in every casino game (or R / Delete / View).
- **Zombie cheerleader:** no lettering on her top, so nothing reads backwards when she turns.
- **Inwood Park · 207th St** replaces the Whispering Forest: a new background, the dog park zombie crew, and Bruce the dog dashing through to bite zombies (in the dog park too).
- **18th Street Subway is a three-level station:** walk up the stairs from the platform to the middle walkway, then on up to the top walkway, where the MetroCard waits by the token booth. The locked turnstiles are at the exit.
- **Slots** spin twice as long, with a ticking reel sound and a clack as each reel stops.
- **Roulette takes several bets at once:** tap any spots on the felt, or move with ▲ ▼ and press Y / C, to stack chips. ◀ ▶ sets the wager on each spot, and A spins. Chips stay on the felt for the next spin.
- **Card tables clear after every hand:** blackjack and baccarat show the result, then clear the cards and ask for your next bet.
- **YOU WIN! banner** pops up on every casino win.
- **The drink girl** comes by once every 10 minutes.
- **Every board is open from the start** except the Super's Apartment, which unlocks after you beat all the others. The grocery store and 18th Street are open from the start too.
- **World map cleaned up:** the old markers, number tags, purple route and hospital label that were painted into the map art have been removed, so only the game's own markers show.
- **Dog park finished:** a continuous paved path now runs along the front of all six park screens, tying them into one stage.
- **Canine Commons Dog Park** (new map stop, six screens): zombie yentas walking snapping little dogs, liberal yentas, zombie influencers, and a mental patient dragged by a giant mutant dog.
- **18th Street Subway** has its own station background and a **MetroCard gate puzzle**: beat the first gang for a MetroCard, pick it up, and the locked turnstiles open.
- **Subway cutscene** uses crisp, solid high-resolution stills, with one per beat and no flicker.
- **Shop icons** for the grappling hook, knee and elbow pads, and the MF DOOM comic.
- **Grappling hook on every board:** Wolf starts with it. Press USE (R / Back / touch USE) to fire it at the wall, building or branch above and ahead, swing forward, and press jump to let go.
- **Whispering Forest:** a new painted forest background with the waterfall stone-hop in the middle, and easier overall: fewer and weaker hunters. Salmon leap less often, do very little damage, and any punch, kick or jump knocks them away.
- **Every move in the pause menu now works:**
  - Bronx-Ouken: down then forward (no diagonal needed), then punch.
  - Spinning Backfist: punch right after you turn around.
  - Flying Dragon Kick: jump + kick (the kickflip is now jump + up + kick).
  - Meditation: F during a fight. Elsewhere F still toggles full screen.
- **Checkpoints:** clearing a wave sets a checkpoint, so losing a life puts you back there instead of at the start of the stage.
- **Save points:** the game auto-saves at every checkpoint and after every stage you clear (choose **Continue** on the title screen to pick up again). The bed at home still saves too.
- **Continue after game over:** a 10-second countdown. Press Enter / Start / A to keep playing with 3 new lives from your last checkpoint (each continue costs 10% of your score), or Esc / B to quit.
- **Bodega** is the indoor shop the whole way through, scrolling seamlessly (the street exterior was removed).
- **Map:** the markers painted into the map art are gone, so each stop shows one clear marker with a number badge. The arrow keys and the stick step through the list in order, and you can hover over or click a row to select it.
- **Play the boards in any order.** Only the last two are fixed: 18th Street Subway opens after every other board, and the Super's Apartment comes last. Each board you beat makes the next one a little tougher, whichever you pick.
- **Whispering Forest:** the blocky drawn rock ledges, mountains and branches have been removed. The painted forest, the vines, the waterfall stepping stones and the slippery logs remain.
- **All stage art is built in.** The game makes no outside requests, so it works offline and on GitHub Pages without depending on any other server.
- **The 1 Train and 18th Street walk paths** now sit on the platform.
- **Bronx Street has been retired.** 231st Street · Kingsbridge is now stage 1.
- **The sprite atlas uses 256 colours** (12.5 MB down to 2.9 MB), so the whole game is a single file of about 20 MB.
- **World map:** the map fills the left side and every location is listed vertically on the right, in play order.
- **San Jose** is twice as long, with 11 waves.
- **SJSU Zombie Cheerleader** (pom-pom swipes, pounce dash): she appears in San Jose, UMD Campus Mall and Academic Mall.
- **Grocery store:** a higher-resolution store background.
- **Stages unlock in order and get a little tougher each time** (more HP, harder hits, extra fighters). The order is: Bronx Street, Bodega, 1 Train, UMD Campus, Academic Mall, Maryland Suburb, Wall Street, Mercy General, Golden Gate, 231st Street, Forest, Midtown Desk, San Jose, **18th Street Subway** (penultimate), and **the Super's Apartment** (always last). The map numbers every stop in that order.
- **18th Street Subway:** Peter Smushpackage throws smoke bombs. Beat him, and a cutscene plays: Wolf frees Allison from the tracks, Peter grabs her and escapes into the Super's lair, and the lair access card unlocks the Super's Apartment.
- **Neighborhood Grocery** (a map stop that unlocks after 3 stages): coffee, groceries, a first-aid kit, healing herbs tonic, knee and elbow pads, a bat, a machete, the magic sword, MF DOOM comics (+25 Super meter at the start of every stage) and a **grappling hook** (press USE to haul yourself straight up).
- **Guns:** each one is held by its grip, points the way Wolf faces (the zapper was drawn backwards), and fires from its muzzle.
- **San Jose** no longer needs the forest relics to open.
- **San Francisco:** the background is colour-graded so every panel shares one lighting.
- **New world map**, with every stop pinned to its painted marker. **The Super's Apartment is the ultimate stage:** it unlocks only after every other stage (forest, office and San Jose included) is beaten.
- **The witch duel has been removed.**
- **Wall Street:** the stage is 30% wider, and Wolf always starts standing on the ground. The enemies are now the Lady in Red (she hurls sell orders), tech nerds, tech bros and zombies.
- **Whispering Forest, rebuilt:**
  - A tall stage: the camera climbs as Wolf climbs.
  - Grassy rock "foot levels" and two mountains you climb one hop at a time, with high branches above.
  - The new waterfall panorama is the stone-hopping river. Logs between the stones are slippery, and falling in the water costs a quarter of your health.
  - Less clutter: no ducks, bunnies or crabs, and fewer pickups.
  - The hunter is much tougher. The Swamp King Crocodile is far bigger, with twice the HP.
- **Midtown Trading Desk:** mixed waves with San Francisco and San Jose zombies, and the walk lane follows the aisle instead of the desk tops.
- **San Jose:** the background is drawn 1.5x bigger, so the houses match the characters, and the stage is longer.
- **Enemies arrive in three parallel rows** across the street instead of single file.
- **Baccarat** now shows both hands' cards (they were dealt but never displayed) and pays off more often.
- **Atlas style pass:** every sheet has solid interiors and crisp edges, the Lady in Red has no see-through gaps, and stray text was removed from the crocodile frames.
- **Whispering Forest, extended:** the trail is now about 20% longer, with a four-panel waterfall descent in the middle. In the river below the falls you hop across stepping stones, and the HUD fades so you can see. If you wade, you get soaked and slowed. Fallen logs, rocks and high branches can be jumped onto, and there are hanging vines every 200 to 290 px to swing from. The static bears painted into the background are gone.
- **New forest foes:** the Nasty Hunter shoots (jump over the bullets), sets bear traps (they snap shut and pin you; hit them to spring them) and drops jerky for +25 HP. Salmon leap out of the river and slap you, and crabs scuttle along the bank and pinch. The stage boss is **The Swamp King Crocodile**.
- **USE button:** the forest's ruins-gate switch now has its own button (R, Back on a gamepad, USE on touch). A prompt appears when you're close.
- **Weapons:** guns, the machete and the magic sword stay in Wolf's fist while equipped instead of popping in and out. The light gun's grip sits in his hand, and the magic sword is much bigger, with longer reach.
- **Sprite cleanup:** removed the green fringe on Bruce the dog, and the white and see-through gaps on the pickpocket.
- **Home (map stop 10):** walk through your townhouse community by the woods, go to your bedroom and use the PC. Tabs: Real Estate, Stocks, Bank (deposit and withdraw; the bank pays 3% per stage and keeps money safe, since Wolf drops 20% of his wallet when KO'd), Stats, and Trade: a 30-second fast trading game where you can go long or short, use 1x/2x/5x leverage, and borrow from a hedge fund friend for 10x/25x (10% fee, watch for margin calls).
- **Bedroom:** pick the bed (saves your game; choose Continue on the title screen), the skateboard (back to the map) or the PC.
- **231st Street · Kingsbridge (map stop 12):** Kingsbridge Ave past St. John's and the Church of the Mediator, 3044 Kingsbridge and the bus stop, the Broadway shops (pancake house, Mr. McGoo's, Sam's Pizza), the 231st Street el with 1 trains running, and the step street, where the Broadway Boss waits.
- **New enemies:** a masked street crew in clown masks, kiss-blowing zombie girls whose kisses turn into acid puddles (smooch + sizzle sounds), and rock-headed slumlord zombies on 231st Street; goalie-mask hockey goons and lacrosse players in the Maryland suburb.
- **231st Street is now 8 blocks:** Kingsbridge Ave churches, 3044 Kingsbridge and the bus stop, the Broadway shops, Broadway under the el, the 231st Street station with 1 trains, the basketball court, the park edge and the step street, where the Rock-Head Slumlord waits.
- **Bruce the German Shepherd** charges through after every 3rd zombie KO.
- **Replay any cleared stage** from the map.
- **Real estate appreciates** 8-16% every stage (and 1% a minute); buy and sell on the PC.
- **Trailing stop** in the fast trading game (T / LB): it follows your trade and locks in profit with a +25% bonus.
- **Phones and tablets:** Xbox-style touch controls: left stick, A / B / X / Y face buttons, LB / RB bumpers, and View / Menu buttons. In fights A = ollie, B = kick, X = attack, Y = super, LB = weapon wheel, RB = swap; on menus A confirms and B goes back. Turn the device sideways to play.
- **Hunts Point Casino (map stop 13):** blackjack, baccarat, cee-lo, craps, roulette and slots, plus a cashier where you can sell property, take a loan and repay it. A server stops by with a drink or more chips, and the trader portrait sweats or plays it cool with your winnings.
- **Pause:** P, Esc or Start (or the button at the top of the screen) pauses; Q or B quits to the map.
- **Widescreen:** the view widens to fill 16:9 and ultrawide monitors.
- **Intro movie:** a skippable story intro plays before the game (A/Space for the next scene, Enter/Start to skip).
- **Outfits:** the vest and hoodie you buy now show in every pose.
- **High scores:** a top-10 table saved in the browser. Enter your initials after a game over or after the ending. Press H or Y on the title screen to see the table.
- **Trick points:** ollie +50, kickflip +150, clean landing +100, ramp +100.
- **Cash:** earn it from knockouts, smashing props, bosses and stage clears. Hit a businessman on the sidewalk and he pays you, up to 4 times each.
- **SHOP tab on the map:** clothes (the vest takes 20% less damage, the hoodie is 15% faster), weapon ammo, power-ups, real estate that pays you every stage, and stocks whose prices change after every stage. Hold X to sell stock.
- **Bruce the Dog:** every 6,000 points he charges across the screen and wipes out the enemies.
- **Golden Gate Dash:** a 5-block San Francisco side-scroller (Little Italy, Chinatown, the Victorian hill, the tech district, Fisherman's Wharf) with SF buildings, tech-nerd and tech-bro zombies, a zombie-driven yellow school bus and the Kingsbridge bus, and runaway trolleys you must dodge.
- **More pedestrians:** they now walk on the sidewalk line, lower on the screen.

## Screenshots
| | |
|---|---|
| ![Wall Street](docs/screenshots/wall_street.png) | ![Hospital](docs/screenshots/hospital.png) |
| ![Golden Gate Dash](docs/screenshots/golden_gate_dash.png) | ![Shop](docs/screenshots/shop.png) |

## Hosting on your own website
The game is one file, `index.html`, so upload it to any web host and open its address. You don't need a server program or a build step.
- **Your own site:** upload `index.html` (rename it, for example to `wolf.html`) through your host's file manager or by FTP. Link to it, or embed it in a page with
  `<iframe src="/wolf.html" width="960" height="840" allow="fullscreen; gamepad; autoplay" style="border:0"></iframe>`
- **GitHub Pages (free):** push this repo, then go to Settings → Pages → Deploy from branch → `main` / root. The game will be at `https://<you>.github.io/wolf-beat-em-up/`.
- **Netlify / Vercel / Cloudflare Pages (free):** drag the project folder onto the Netlify Drop page, or connect the repo.

Stages 1–7 load their backgrounds from the hosted image links, so those links must stay reachable. To be fully self-hosted, download those backgrounds into `assets/backgrounds/` and point `BASE` in `src/game.js` at them.

## Kung-fu move list (also shown on the pause screen)
| Input | Move |
|---|---|
| Punch, punch, punch | Palm Blast (blue fireball) |
| Down, forward + punch | Bronx-Ouken fireball (or RT / V) |
| Forward, forward + punch | Tiger Rush |
| Back + punch | Spinning Backfist |
| Up + punch | Crane Beak uppercut |
| Up + kick | Crane Kick |
| Down + kick | Dragon Sweep |
| Jump, then kick | Flying Dragon Kick |
| Y / C | Plátano · full meter = **Super Plátano** |
| F / LS / ZEN button | Meditation · full meter, the frequency wipes the screen |

Chaining hits builds a combo; mixing different moves raises the STYLE multiplier and the bonus.
New: machete, retro light gun, thick water blast, Café Fuerte coffee (energy rush), more lime drinks and plantains,
zombie doctors who throw pill bottles (hospital), escaped ward patients who spit venom (San Francisco),
"Cheese it, the Feds!" on Wall St, a rapping street beggar who drops diamonds and cash, and five new pedestrians.


