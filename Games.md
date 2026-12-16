>if you do not buy it, sell it as a game

## Card
* 5456600019788103
* 10/36
* 283

https://www.thegiftcardshop.com/visa-gift-cards?

## Tetris+Galaxian

* enemy_projectile destroys single block of piece or stack
* destroyed block creates "junk fragment" that falls independently
* clearing a line damages all enemies in that row's horizontal span
* if enemy reaches stack top → instant loss
* if player clears 4 lines at once → wipes entire enemy wave

## ASCII
* https://ascii.co.uk/animated-art/retro-games-lemmings-animated-ascii-art.html

## Web
* https://www.mobygames.com/platform/browser/
* https://[srufaculty.sru.edu/david.dailey/svg/newstuff/SMIL7g.svg](https://srufaculty.sru.edu/david.dailey/svg/newstuff/SMIL7g.svg)
* https://bisqwit.iki.fi/jutut/xslt-mandelbrot/mandelbrot.xml
* https://www.cssplay.co.uk/menu/cssplay-random-heroes.html
* https://[tecfa.unige.ch/guides/svg/ex/smil-dom/pendula.svg](https://tecfa.unige.ch/guides/svg/ex/smil-dom/pendula.svg)
* https://lea.verou.me/blog/2011/06/pure-css-tic-tac-toe/
* https://upload.wikimedia.org/wikipedia/commons/4/4d/Animated_analog_SVG_clock.svg
* http://slither.com/io
* https://archive.org/details/softwarelibrary_msdos_games
* https://archive.org/details/ispy_gba
* https://humanbenchmark.com/dashboard/reactiontime
* https://classicreload.com/one-must-fall-2097.html
* https://gaming.feedspot.com/retro_gaming_blogs/
* https://www.mobygames.com/info/api/

## Art
* https://www.textartcopy.com/index.html

## Counterfeit
* https://www.techdirt.com/2025/03/07/no-phil-spencer-having-ai-mock-up-an-old-game-is-not-the-same-as-preserving-it/

## Development
### CPU Specific Interpreters written in Assembly
| Variant                  | Platform/CPU | Notes                                                   | Games Associated With Platform |
|--------------------------|--------------|---------------------------------------------------------|--------------------------------|
| Altair BASIC             | Intel 8080   | Written by Gates & Allen in 8080 assembly               | Adventure, Lunar Lander clones |
| Apple Integer BASIC      | MOS 6502     | Written by Steve Wozniak entirely in 6502 assembly      | Apple II classics like Lemonade, Mystery House |
| Commodore BASIC          | MOS 6502     | Licensed from Microsoft, implemented in 6502 assembly   | Commodore 64 hits: Zork, Boulder Dash, Impossible Mission |
| TRS‑80 Level I BASIC     | Zilog Z80    | Written in Z80 assembly; shipped with TRS‑80 Model I    | Adventure games, Dancing Demon, early text RPGs |
| BBC BASIC                | MOS 6502     | Written in 6502 assembly by Sophie Wilson               | Elite, Repton, Chuckie Egg |
| TI BASIC (TI‑99/4A)      | TMS9900      | Assembly implementation tailored for TI’s 16‑bit CPU    | Hunt the Wumpus, Parsec, Alpiner |
| Atari BASIC (early cart) | MOS 6502     | Early versions implemented in 6502 assembly             | Star Raiders, Missile Command, Pac‑Man ports |

### Technically “Impossible” Achievements in *The Matrix: Path of Neo* (PS2)

#### Real-Time Multi-Character Physics-Based Combat
- Fluid combat involving dozens of Agent Smiths simultaneously.
- Semi-independent AI, ragdoll approximations, and dynamic reactions.
- Environmental props used interactively and destructibly.

#### Environmental Interaction and Destructibility
- Breakable walls, throwable objects, and reactive scenery.
- Persistent environmental state despite PS2’s memory constraints.

#### Cinematic Effects in Real-Time
- Bullet time, dynamic camera transitions, and slow-motion overlays.
- Stylized visual effects layered on active gameplay.

#### Custom Animation Blending
- Procedural transitions between combat states.
- Blended ragdoll and keyframe animations for fluidity.

#### Stylized Visual Pipeline
- Bloom, depth of field, and image warping effects.
- Blue-tinted color grading for Matrix-like atmosphere.

#### Normal Mapping on PS2
- Despite lacking hardware pixel shaders, the game used late-era techniques to simulate normal mapping on environmental textures.
- This gave walls and floors a “bumpy” appearance, enhancing realism and depth.
- One of the few PS2 titles to attempt this, alongside *Psy-Ops*, *Tekken 5*, and *Splinter Cell: Chaos Theory*.

### Late-Era Normal Mapping Techniques on PS2

Despite lacking hardware pixel shaders and having only a 4MB Graphics Synthesizer (GS), developers in the PS2's twilight years devised ingenious methods to simulate normal mapping—a technique typically reserved for more advanced platforms.

#### Technique Overview

- **DOT3 Bump Mapping via Texture Combiners**  
  Developers used the GS's texture environment combiners to perform a **DOT3 (dot product) operation** between a light vector and a normal map encoded in RGB. This simulated per-pixel lighting by faking surface detail.

- **Multi-Pass Rendering**  
  Since the GS couldn't normalize vectors per pixel, some games used **two-pass or four-pass rendering** to approximate lighting effects. The more advanced four-pass method included per-pixel normalization, though it was expensive and rarely used.

- **Pre-Baked Tangent-Space Normals**  
  Normal maps were authored in tangent space and stored as RGB textures. These were then sampled and combined with light vectors in object space, a process that required careful alignment and manual optimization.

- **VU1-Assisted Lighting Calculations**  
  The PS2's Vector Unit 1 (VU1) was leveraged to offload lighting math, including dot products and attenuation. This allowed for more complex shading without overwhelming the GS.

- **Fake Specular Highlights**  
  Some implementations added specular-like effects by manipulating alpha channels or overlaying additive textures, giving surfaces a “wet” or “metallic” sheen.

#### Epistemic Reflection

These techniques weren’t just technical hacks—they were **philosophical workarounds**, embracing the PS2’s limitations as a canvas for illusion. By simulating depth and light interaction without true shader support, developers demonstrated that **perceived fidelity** could be achieved through **architectural sleight of hand**.


## Design
* https://www.gamedeveloper.com/business/postmortem-torpex-games-schizoid
* https://www.gamedeveloper.com/programming/gameboy-advance-resource-management
* https://www.gamedeveloper.com/design/an-analysis-about-identified-patterns-in-classic-sidescrolling-games
* https://www.youtube.com/watch?v=QT7x6w90pJY
* https://www.youtube.com/watch?v=lfNTSEIT01k

### Competition
```
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0" xmlns="http://opml.org/spec2">
  <head>
    <title>2-Hour Game Contests</title>
  </head>
  <body>
    <outline text="Glimmer Jam – IF Jam [120 Minutes]">
      <outline text="Duration: 2 hours" />
      <outline text="Platform: itch.io" />
      <outline text="Focus: Interactive fiction and minimalist game design" />
      <outline text="Style: Creativity under extreme time constraints" />
      <outline text="Link: https://itch.io/jam/glimmer-jam-if-jam-120-minutes" />
    </outline>
    <outline text="2-Hour Game Jam (Reddit Community Events)">
      <outline text="Duration: 2 hours" />
      <outline text="Format: Informal jams hosted by indie devs or schools" />
      <outline text="Goal: Create a playable demo or concept" />
      <outline text="Tools: Unity, Godot, Browser-based engines" />
      <outline text="Discussion Link: https://www.reddit.com/r/gamedev/comments/1qjqs8/games_to_make_in_2_hours/" />
    </outline>
    <outline text="Personal Challenges & Tutorials">
      <outline text="Duration: 2 hours" />
      <outline text="Description: Developers document their own 2-hour game builds using AI tools and engines" />
      <outline text="Tools: Unity, Blender, Generative AI" />
      <outline text="Example">
        <outline text="Creator: Vladimir Storm" />
        <outline text="Video Link: https://www.youtube.com/watch?v=YbktGI_PI6A" />
      </outline>
    </outline>
  </body>
</opml>
```

### Charity Events

https://en.wikipedia.org/wiki/Games_Done_Quick


### Bug Ticket Anti-Pattern and Bug vs. Feature Distinction

#### Anti-Pattern: "Invisible Bug Syndrome"
- Symptoms:
  - Vague or overly general titles (e.g., "Game crashes randomly")
  - No steps to reproduce
  - Missing observed/expected behavior
  - No platform/environment information
- Impact:
  - QA cannot verify the issue
  - Developers can’t reproduce or debug it
  - Designers lack context to assess if it’s gameplay-related
- Remedy:
  - Structure bug tickets with:
    - Clear, specific title (e.g., "Camera stutters when transitioning from sprint to crouch")
    - Steps to reproduce
    - Expected result
    - Actual result
    - Platform/build info
    - Optional: video or screenshot

#### Distinguishing Bug Tickets from Feature Tickets

##### Bug Ticket
- Criteria:
  - Existing system or mechanic is behaving incorrectly
  - Symptoms are unintended or broken
- Examples:
  - Collision error with terrain
  - Enemy AI stalls when idle
  - Cutscene audio plays out of sync

##### Feature Ticket
- Criteria:
  - Desired functionality not yet implemented
  - Enhancements or new mechanics
- Examples:
  - Add sliding mechanic to movement
  - Introduce fast travel to map
  - Create accessibility option for colorblind players

#### Pro Tip: Tagging for Clarity
- Use structured ticket tags or dropdowns:
  - `ticket_type: BUG`
    - Indicates regression or deviation from expected behavior
  - `ticket_type: FEATURE`
    - Describes new design, mechanic, or UI behavior
  - Optional: `ticket_type: TECH_DEBT`, `ticket_type: ENHANCEMENT`


## Kingdom Specific Themes

| System             | Title                          | Description                                                                                                                                                                                  |
|--------------------|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **NES**           | Bible Adventures               | A collection of three games based on stories from the Bible, including Noah's Ark, Baby Moses, and David and Goliath.                                                                         |
| **SNES**          | Super Noah's Ark 3D            | A first-person shooter where players guide Noah as he feeds animals on the Ark, loosely inspired by the biblical story of Noah's Ark.                                                        |
| **Genesis**       | Exodus: Journey to the Promised Land | A puzzle game where players guide Moses through the wilderness, solving challenges and collecting manna, inspired by the Exodus story.                                                        |
| **Dreamcast**     | Messiah                        | A third-person action-adventure game where players control a cherubic angel sent to Earth to possess humans and fight corruption.                                                             |
| **Saturn**        | Heaven & Earth                 | A puzzle game with spiritual and philosophical themes, exploring the balance between divine and earthly elements.                                                                             |
| **PlayStation**    | Testament                     | A narrative-driven adventure game inspired by biblical themes, where players uncover ancient secrets tied to the Old and New Testaments.                                                      |
| **PlayStation 2**  | The Bible Game                | A trivia and mini-game collection based on stories and characters from the Bible, designed for family-friendly gameplay.                                                                      |
| **PlayStation 3**  | Dante's Inferno               | An action-adventure game inspired by Dante Alighieri's "Divine Comedy," featuring themes of sin, redemption, and divine judgment.                                                             |
| **PlayStation 4**  | El Shaddai: Ascension of the Metatron | A visually stunning action game inspired by the apocryphal Book of Enoch, where players battle fallen angels to prevent a great flood.                                                         |
| **Xbox**          | Black & White                 | A god simulation game where players take on the role of a deity, guiding their followers and battling other gods, with moral choices shaping the divine narrative.                             |
| **Nintendo 64**   | Noah's Ark                    | A platformer where players control Noah, collecting animals and supplies to prepare for the flood, loosely based on the biblical story.                                                       |
| **Game Boy**      | Joshua & the Battle of Jericho | A puzzle game where players guide Joshua in bringing down the walls of Jericho, inspired by the biblical story.                                                                               |
| **Game Boy Advance** | The Bible Game              | A portable version of the trivia and mini-game collection based on biblical stories, designed for younger audiences.                                                                          |
| **Nintendo DS**   | Glory of Heracles             | A JRPG loosely inspired by ancient myths, including divine intervention and the struggles of mortals against gods.                                                                            |
| **Xbox 360**  | Dante's Inferno (2010)    | An action-adventure game inspired by Dante Alighieri's epic. Although focused on a descent through hell, its journey through layered realms and fierce combat serves as a metaphor for the violent push toward redemption and divine order.  |

# FFV GBA Optional Boss Role Overlay (Symbolic Mapping - ASCII Only)

| Symbolic Role        | Job Synergy             | Encounter Type     | Strategic Burden | Affordance Tier | Symbolic Function        |
|----------------------|-------------------------|--------------------|------------------|------------------|--------------------------|
| Anti-Magic Sentinel  | Mystic Knight + White Mage | Scripted (Enuo)     | High             | Tier II          | Silence + Reflect loop   |
| Blue Mage Utility    | Blue Mage + Time Mage     | Random (Omega Mk. II) | Medium           | Tier III         | Buff + level exploit     |
| Physical Breaker     | Samurai + Ninja           | Random (Shinryu)     | High             | Tier I           | Defense bypass burst     |
| Elemental Sniper     | Ranger + Black Mage       | Scripted (Neo Shinryu) | Medium           | Tier II          | Elemental targeting      |
| Status Controller    | Chemist + Geomancer       | Random (Omega Mk. II) | High             | Tier III         | Status immunity + terrain |
| Tank Healer          | Knight + White Mage       | Universal            | Low              | Tier I           | Sustain + revive         |
| Speed Disruptor      | Thief + Time Mage         | Random (Omega Mk. II) | Medium           | Tier II          | Turn order control       |
| Summon Nuker         | Summoner + Black Mage     | Scripted (Enuo)       | High             | Tier I           | AoE + single-target burst |
| Berserk Baiter       | Beastmaster + Chemist     | Scripted (Enuo)       | Medium           | Tier III         | AI loop manipulation     |
| Reflect Chain Mage   | Red Mage + Time Mage      | Scripted (Neo Shinryu) | High             | Tier II          | Safe spellcasting loop   |


## ASIC Specifications
* https://www.copetti.org/writings/consoles/wiiu/
* https://gbatemp.net/threads/components-used-on-the-switch-mostly-the-motherboard-and-main-console.525026/
* https://www.techpowerup.com/284590/valve-steam-deck-soc-detailed-amd-brings-zen2-and-rdna2-to-the-table
* https://www.raspberrypi.com/news/how-raspberry-pi-built-a-silicon-design-team-magpimonday/
* https://forum.beyond3d.com/threads/3do-mx-successor-to-the-m2-cpu-and-128-bit-asic.45377/

## Linux
### Accessible
* NightJar
* A Blind Legend
* [Bury Me, My Love](https://burymemylove.arte.tv/)

### Steam

https://repo.steampowered.com/steam/

https://store.steampowered.com/developer/DigitalEclipse

### Games
https://www.thegamer.com/best-modern-ascii-games/
* Yar's Rising
* Stone Story RPG
* Dwarf Fortress
* Sunset
* Aurion: Legacy of the Kori-Odan
* Jitsu Squad
* Black Mesa
* Imperialism
* Clustertruck
* Crimson Fields
* Neocolonialism
* Reventure
* System Shock
* And Yet It Moves 
* Cave Story 
* Portal 
* Shogo: Mobile Armor Division 
* Sid Meier's Alpha Centauri 
* SimCity 3000
* X2: The Threat
* X3: Reunion
* Darwinia
* Civilization: Call to Power
* Freeciv
* Metro: Last Light
* Psychonauts
* Trauma
* Mega Man Zero/ZX Legacy Collection Review
* Theme Hospital: https://github.com/CorsixTH/CorsixTH
* Oolite

http://experimentalgameplay.com/blog/2009/10/best-of-the-net-numbers-2/
http://www.reddit.com/r/Games/comments/1asysg/the_100_best_free_pc_games

### 2D
# 2D PC Game of the Year Nominees (2000–2020) with Launch Prices, Dev Team Size & Game Engine

| Year | 2D PC Nominee | Notes | Launch Price (USD) | Dev Team Size | Game Engine |
|------|---------------|-------|--------------------|---------------|-------------|
| 2004 | Cave Story | Freeware 2D platformer; indie GOTY darling | Free | 1 (Daisuke “Pixel” Amaya, solo) | Custom (C++) |
| 2008 | World of Goo | 2D physics puzzle; indie GOTY nominee | $19.99 | 2 (Kyle Gabler & Ron Carmel, 2D Boy) | Custom (proprietary engine) |
| 2009 | Braid | Puzzle‑platformer; nominated in multiple GOTY lists | $19.99 | ~1 core dev (Jonathan Blow) + contractors | Custom (C++/XNA for Xbox, ported to PC) |
| 2010 | Limbo | Atmospheric 2D puzzle‑platformer; GOTY contender | $9.99 | ~8–16 at Playdead during dev | Custom (proprietary engine) |
| 2011 | Rayman Origins | 2D platformer; praised in GOTY lists | $29.99 | ~100+ at Ubisoft Montpellier | UbiArt Framework |
| 2011 | Terraria | 2D sandbox survival; GOTY discussions | $9.99 | Initially 3, later ~11 at Re‑Logic | XNA (Microsoft framework) |
| 2012 | FTL: Faster Than Light | 2D roguelike space sim; indie GOTY nominee | $9.99 | 2 core (Subset Games: Justin Ma & Matthew Davis) | Custom (C++/SDL) |
| 2012 | Retro City Rampage | 2D open‑world parody action game; indie GOTY mentions | $14.99 | 1 (Brian Provinciano, solo) | Custom (proprietary engine) |
| 2013 | Papers, Please | 2D puzzle/simulation; BAFTA nominee | $9.99 | 1 (Lucas Pope, solo) | Custom (C++/OpenGL) |
| 2014 | Shovel Knight | Retro 2D platformer; indie GOTY lists | $14.99 | ~6 at Yacht Club Games | Custom (C++/proprietary) |
| 2016 | Stardew Valley | 2D farming sim; BAFTA/PC Gamer GOTY nominee | $14.99 | 1 (Eric “ConcernedApe” Barone, solo) | XNA (later MonoGame) |
| 2017 | Cuphead | 2D run‑and‑gun; The Game Awards GOTY nominee | $19.99 | ~19 at Studio MDHR | Unity |
| 2017 | Enter the Gungeon | Bullet‑hell roguelike; indie GOTY lists | $14.99 | ~4 at Dodge Roll | Unity |
| 2018 | Celeste | 2D platformer; The Game Awards GOTY nominee | $19.99 | ~6–8 (Maddy Makes Games) | XNA (later MonoGame) |
| 2019 | Streets of Rogue | Roguelike action RPG; indie GOTY mentions | $19.99 | 1 (Matt Dabrowski, solo) | Unity |
| 2020 | Hades | Isometric 2D/2.5D roguelike; The Game Awards GOTY nominee | $24.99 | ~20 at Supergiant Games | MonoGame |
| 2020 | Ori and the Will of the Wisps | Gorgeous 2D metroidvania; GOTY lists | $29.99 | ~80 at Moon Studios | Unity |
| 2010 | Frobot | Indie 2D action/puzzle game; niche GOTY mentions | $14.99 | Small indie team (~3–5) | Unity |
| 2010 | LostWinds | Indie 2D action/puzzle game; niche GOTY mentions | $14.99 | Small indie team (~3–5) | Unity |

## Religious
* El Shaddai
* Darksiders Genesis
* That Dragon, Cancer

## Gamification
* https://techfinancials.co.za/2021/10/26/can-gaming-transform-the-way-we-learn/
* https://games.jmir.org/2020/1/e16254/
* https://www.aaihs.org/gamifying-historical-events/
* https://oaktrust.library.tamu.edu/bitstream/handle/1969.1/192306/HARRISON-KELLY-RECORDOFSTUDY-2020.pdf?sequence=1
* https://academic.oup.com/chicago-scholarship-online/book/37766?login=false
* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5120090/

## Clearance
* https://www.newegg.com/Open-Box-Clearance-Sale/EventSaleStore/ID-179
* https://www.walmart.com/shop/deals/clearance
* https://www.gamestop.com/video-games?pmax=10.00&pmin=0.00&prefn1=lifecycleStatus&prefv1=Shop%20Clearance&view=new&tileView=list&hybrid=true
* https://www.amazon.com/outlet/deals/?_encoding=UTF8&discounts-widget=
* https://www.newegg.com/p/pl?d=remastered&page=3&LeftPriceRange=1+19

## PC
* Saro
* The Precinct
* 1000 Deaths
* Spy Drops Gaiden
* Restory: Chill Electronics Repairs
* realMyst: Masterpiece Edition
* Deathloop Standard Edition - PC
* Saga Emerald Beyond
* Deus Ex: Mankind Divided
* Inside
* Typing of the dead
* The Witness
* While Waiting
* Super Robot Wars Y
* Persona 3 Portable
* Persona 4 Golden
* Pentiment
* West of Loathing
* Citizen Sleeper
* Bionic Bay
* Life after Gods
* The Forest
* Ion Fury
* Indiana Jones and the Great Circle
* It's Only Money
* Marvel vs Capcom Fighting Collection: Arcade Classics
* Gex Trilogy
* Jackbox Survey Scramble
* WWE 2K18
* Armored Core VI: Fires of Rubicon
* Sackboy: A Big Adventure
* Alien Hominid Invasion
* Journey (https://www.myabandonware.com/game/the-journey-of-iesir-clc)
* Viewfinder
* A Plague Tale: Requiem
* Sekiro: Shadows Die Twice
* Atomic Heart
* Path of Neo (https://www.ebay.com/sch/i.html?_nkw=path+of+neo&rt=nc&Platform=PC)
* Deus Ex: Human Revolution
* Detroit: Become Human
* Hotline Miami
* Steins;Gate
* Grim Fandango Remastered
* Fallout 4
* The Witness
* No Man's Sky

### PC Exclusive
```
AAA_non_console_PC_games_south_of_equator:
  - name: "Tropico 6"
    developer: "Limbic Entertainment"
    country: "Chile"
    description: "City-building game that allows players to create and manage their own tropical island paradise."
    url: https://www.limbic-entertainment.de/tropico-6

  - name: "The Universim"
    developer: "Future Games"
    country: "Argentina"
    description: "Sci-fi simulation game that lets players build and manage a space colony."
    url: https://crytivo.com/en/the-universim-news/the-universim-progress-update

  - name: "Shadow Warrior 2"
    developer: "Flying Wild Hog"
    country: "Argentina"
    description: "First-person shooter game featuring fast-paced action and a humorous storyline."
    url: https://flyingwildhog.com/shadow-warrior2/
```
### PC Ports

#### Wii-U Ports
```
(wii-u-pc-ports
  (shovel-knight
    (wii-u-release "2014-06-04")
    (pc-release   "2014-06-26"))
  (fez
    (wii-u-release "2013-04-18")
    (pc-release    "2012-04-13"))
  (rocket-league
    (wii-u-release "2015-11-25")
    (pc-release    "2015-07-07"))
  (stardew-valley
    (wii-u-release "2016-12-29")
    (pc-release    "2016-02-26"))
  (minecraft
    (wii-u-release "2015-12-17")
    (pc-release    "2009-05-17"))
  (overcooked
    (wii-u-release "2016-12-03")
    (pc-release    "2016-08-03"))
  (invisible-inc
    (wii-u-release "2016-10-07")
    (pc-release    "2015-05-12"))
  (lego-city-undercover
    (wii-u-release "2013-03-18")
    (pc-release    "2017-04-05")))
```
#### PS3 Ports
```
(ps3-greatest-hits-on-pc
  (available-on-both
    (assassin-s-creed
      (original-release 2007)
      (pc-port yes)
      (stores uplay steam)
      (engine anvil)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (assassin-s-creed-ii
      (original-release 2009)
      (pc-port yes)
      (stores uplay steam)
      (engine anil-next)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (assassin-s-creed-brotherhood
      (original-release 2010)
      (pc-port yes)
      (stores uplay steam)
      (engine anil-next)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (assassin-s-creed-revelations
      (original-release 2011)
      (pc-port yes)
      (stores uplay steam)
      (engine anil-next)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (assassin-s-creed-iii
      (original-release 2012)
      (pc-port yes)
      (stores uplay steam)
      (engine anil-next)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (bioshock
      (original-release 2007)
      (pc-port yes)
      (stores steam gog epic)
      (engine unreal-2-5)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (bioshock-2
      (original-release 2010)
      (pc-port yes)
      (stores steam gog epic)
      (engine unreal-2-5)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (bioshock-infinite
      (original-release 2013)
      (pc-port yes)
      (stores steam gog epic)
      (engine unreal-3)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (borderlands
      (original-release 2009)
      (pc-port yes)
      (stores steam gog epic)
      (engine unreal-3)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (borderlands-2
      (original-release 2012)
      (pc-port yes)
      (stores steam gog epic)
      (engine unreal-3)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (dead-space
      (original-release 2008)
      (pc-port yes)
      (stores steam origin)
      (engine proprietary-visceral)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (dead-space-2
      (original-release 2011)
      (pc-port yes)
      (stores steam origin)
      (engine proprietary-visceral)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (dead-space-3
      (original-release 2013)
      (pc-port yes)
      (stores steam origin)
      (engine proprietary-visceral)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (mass-effect
      (original-release 2007)
      (pc-port yes)
      (stores origin)
      (engine unreal-3)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (mass-effect-2
      (original-release 2010)
      (pc-port yes)
      (stores origin)
      (engine unreal-3)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (mass-effect-3
      (original-release 2012)
      (pc-port yes)
      (stores origin)
      (engine unreal-3)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (call-of-duty-4-modern-warfare
      (original-release 2007)
      (pc-port yes)
      (stores steam)
      (engine iw-3)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (call-of-duty-modern-warfare-2
      (original-release 2009)
      (pc-port yes)
      (stores steam)
      (engine iw-4)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (call-of-duty-modern-warfare-3
      (original-release 2011)
      (pc-port yes)
      (stores steam)
      (engine iw-5)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (call-of-duty-black-ops
      (original-release 2010)
      (pc-port yes)
      (stores steam)
      (engine ngl)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (far-cry-2
      (original-release 2008)
      (pc-port yes)
      (stores steam uplay)
      (engine dunia)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (far-cry-3
      (original-release 2012)
      (pc-port yes)
      (stores steam uplay)
      (engine dunia)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (dragon-age-origins
      (original-release 2009)
      (pc-port yes)
      (stores origin steam)
      (engine eclipse)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (dragon-age-ii
      (original-release 2011)
      (pc-port yes)
      (stores origin steam)
      (engine lyrium)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (fallout-3
      (original-release 2008)
      (pc-port yes)
      (stores steam gog)
      (engine gamebryo)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (fallout-new-vegas
      (original-release 2010)
      (pc-port yes)
      (stores steam gog)
      (engine gamebryo)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (la-noire
      (original-release 2011)
      (pc-port yes)
      (stores steam epic)
      (engine rockstar-lana)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (saints-row-the-third
      (original-release 2011)
      (pc-port yes)
      (stores steam gog)
      (engine rumble)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))))  
```
#### PS4 Ports
```
(ps4-greatest-hits-on-pc
  (available-on-both
    (god-of-war
      (original-release 2018)
      (pc-port yes)
      (stores steam epic)
      (engine proprietary-santa-monica)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (horizon-zero-dawn
      (original-release 2017)
      (pc-port yes)
      (stores steam epic gog)
      (engine decima)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (days-gone
      (original-release 2019)
      (pc-port yes)
      (stores steam epic)
      (engine freedom-engine)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (death-stranding
      (original-release 2019)
      (pc-port yes)
      (stores steam epic)
      (engine decima)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (marvels-spider-man
      (original-release 2018)
      (pc-port yes)
      (stores steam)
      (engine proprietary-insomniac)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (uncharted-legacy-of-thieves-collection
      (original-release 2022)
      (pc-port yes)
      (stores steam epic)
      (engine proprietary-naughty-dog)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (ghost-of-tsushima
      (original-release 2020)
      (pc-port yes)
      (stores steam epic)
      (engine proprietary-sucker-punch)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (the-last-of-us-part-i
      (original-release 2022)
      (pc-port yes)
      (stores steam epic)
      (engine proprietary-naughty-dog)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))))
```

#### Xbox1 Ports
```
(xbox-one-platinum-hits-on-pc
  (available-on-both
    (forza-horizon-4
      (original-release 2018)
      (pc-port yes)
      (stores steam windows-store)
      (engine forzatech)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (sea-of-thieves
      (original-release 2018)
      (pc-port yes)
      (stores windows-store)
      (engine bespoke)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (state-of-decay-2
      (original-release 2018)
      (pc-port yes)
      (stores windows-store)
      (engine unreal-4)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (ori-and-the-blind-forest-definitive-edition
      (original-release 2016)
      (pc-port yes)
      (stores steam windows-store)
      (engine unity)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (ori-and-the-wisps
      (original-release 2020)
      (pc-port yes)
      (stores steam windows-store)
      (engine unity)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (cuphead
      (original-release 2017)
      (pc-port yes)
      (stores steam windows-store)
      (engine unity)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (sunset-overdrive
      (original-release 2014)
      (pc-port yes)
      (stores windows-store)
      (engine proprietary-insomniac)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (quantum-break
      (original-release 2016)
      (pc-port yes)
      (stores windows-store)
      (engine proprietary-remedy)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (crackdown-3
      (original-release 2019)
      (pc-port yes)
      (stores windows-store)
      (engine proprietary-cloudgine)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))
    (rise-of-the-tomb-raider
      (original-release 2015)
      (pc-port yes)
      (stores steam windows-store)
      (engine proprietary-crystal-dynamics)
      (rx-460-720p-fps
        (ultra 122)
        (high 220)
        (medium 263)))))
```


## Computer Parts
* https://www.ebay.com/sch/i.html?_nkw=ds+lite+broken&_sacat=0
* https://liquidations.walmart.com/
* https://systemliquidation.com/
* https://www.directliquidation.com/liquidation-102/buy-pallets-liquidated-computers-need/
* https://www.liquidation.com/c/buyer/index.html
* https://www.pcliquidations.com/sell-computers
* https://www.instructables.com/Dumpster-Diving-The-Right-Way/

## Prices
* https://eshop-prices.com/games/1524-starlink-battle-for-atlas-deluxe-edition?currency=USD

## Exclusives
* https://www.gamestop.com/video-games/xbox-one/products/everspace-stellar-edition---xbox-one-gamestop-exclusive/205896.html
* https://www.gamestop.com/video-games/nintendo-switch/products/ghostbusters-the-video-game-remastered---nintendo-switch-gamestop-exclusive/11094964.html

## Stores
* [eStarland](https://www.estarland.com/preowned)  
* [DKOldies](https://www.dkoldies.com/)  
* [Lukie Games](https://www.lukiegames.com/)  
* [JJGames](https://www.jjgames.com/)  
* [Just Og Games](https://justoggames.com/)
* [GameTZ](https://gametz.com/)
* [Rakuten](https://www.rakuten.com/search/products?term=sega%20genesis)

## Hardware

### Troubleshooting Wifi Issues
* Find new DNS Servers: https://dnschecker.org/public-dns/us
* Use new DNS servers
* Restart the machine to restart downloads that stop every X minutes

### Collectibles
* https://www.thegamer.com/old-nintendo-accessories-fortune-worthless/
* https://www.lukiegames.com/used-nintendo-wii-fit-balance-board

### Case
* https://drive.google.com/drive/folders/1CHDcOzoQW003g04yGKZ6YiqtiDCa51A6
* https://www.microcenter.com/search/search_results.aspx?Ntk=all&sortby=pricelow&N=4294964318+36&myStore=true

### HDD
* https://www.windowscentral.com/xbox-one-external-hard-drive-guide
* https://www.gamestop.com/gaming-accessories/memory/xbox-one/products/seagate-2tb-game-drive-for-xbox/308764.html?bt=true

### CPU
* https://www.bestbuy.com/site/searchpage.jsp?id=pcat17071&qp=category_facet%3DCPUs%20%2F%20Processors~abcat0507010&st=ryzen

### GPU
* https://www.reddit.com/r/Amd/search/?q=sega

### Motherboard
* https://motherboarddb.com/motherboards/?year=2019,2020&chipset=2,64,77

### GPU
* https://www.newegg.com/p/pl?N=100007709%20601206353

### PSU
* https://www.microcenter.com/search/search_results.aspx?Ntt=evga

### Monitor
* https://www.pcliquidations.com/closeout-sale

### USB-C Chargers
* https://www.gamestop.com/electronics/tablets/accessories/car-accessories/products/fast-charge-usb-c-car-charger-18w/277447.html

### USB
* https://www.newegg.com/p/pl?d=usb&Order=1&N=8000

### Wholesalers
* https://www.lukiegames.com/sell-games.html
* https://www.overstock.com/Electronics/INSTEN-Retractable-Stylus-for-Nintendo-3DS-XL-Pack-of-5/7440896/product.html?refccid=PCIOSLC7A3V3F7SIFWVOQEG3PA&searchidx=1&kwds=3ds%20nintendo&rfmt=

### Collectibles
* https://www.barnesandnoble.com/s/zelda%20box
* https://www.gamestop.com/collectibles?pmax=10.00&pmin=1.00
* https://www.lukiegames.com/rare.html

### Case

* Raidmax P805 ATX

### Soundbar

* https://www.gamestop.com/electronics/audio/home-audio/soundbars/products/gamestop-gaming-soundbar-with-rgb-led-usb-powered-with-aux-and-bluetooth/332823.html

## NFT

https://www.wired.com/story/video-game-stocks-vintage-games-mario-pokemon/

https://www.gamasutra.com/view/news/380507/Sega_partners_with_Double_Jump_Tokyo_to_sell_NFTs_of_classic_game_assets.php

http://www.digra.org/wp-content/uploads/digital-library/DiGRA_2020_paper_438.pdf

### Auctions

https://www2.deloitte.com/content/dam/Deloitte/lu/Documents/financial-services/artandfinance/lu-art-and-finance-report-2019.pdf

https://fr.shopping.rakuten.com/offer/buy/1063513/Dreamcast-Console-Dreamcast.html

https://qisahn.com/products/playstation-vita-2000-console-pre-owned

https://techliquidators.com/tl/index.cfm?action=marketplace_main.search

https://wholesgame.com/catalog/consoles/nintendo-3ds-xl-console/

https://wholesgame.com/catalog/consoles/nintendo-3ds-xl-console-black-gold-limited-edition-zelda-link-worlds/

https://www.play-asia.com/dreamgear-rainbow-stylus-5-pack-for-3ds-xl/13/70cqkl

https://www.ebay.com/sch/139971/i.html?_from=R40&_nkw=dreamcast&_udhi=50&Region%2520Code=NTSC%252DU%252FC%2520%2528US%252FCanada%2529&_dcat=139971&LH_BIN=1&LH_ItemCondition=3000&_stpos=94555&_fspt=1&rt=nc&LH_PrefLoc=1

https://www.ebay.com/itm/USED-Sega-Dreamcast-Console-System-w-1-Controller-4-Games-3-Memory-cards/383163284846?hash=item59364fbd6e:g:53oAAOSw6uVdKSWP

https://www.ebay.com/itm/Super-Mario-World-Advance-2-Game-Only-Nintendo-Game-Boy-Advance/183966644913?hash=item2ad5443ab1%3Ag%3A7bUAAOSwzWldiD4H&LH_BIN=1

### Resellers

search: goodwill 3ds wii

http://www.racketboy.com/forum/viewtopic.php?t=25415

https://www.reddit.com/r/vita/comments/nzoajv/are_there_any_online_shops_that_havent_been/

https://www.reddit.com/r/vita/comments/az2a7a/what_are_the_good_websites_that_sell_vita_games/

### Museum

https://www.shacknews.com/article/95843/back-to-the-future-the-noble-quest-for-game-preservation

### Graphics Cards

Radeon RX 570 +upc +ebay

* UPCs: 0824142148068, 0840777077337, 0840777266045, 0824142154816, 0840777077979, 0804052091906

Radeon RX 5300 +upc +ebay: 

* UPCs: 

https://www.techpowerup.com/gpu-specs/radeon-rx-5300-oem.c3584

https://www.techpowerup.com/gpu-specs/radeon-pro-5300.c3665

https://technical.city/en/video/Radeon-RX-5300

gtx1650 upc ebay

* UPCs: 0192876295779

### Developer Docs

https://hwdocs.webs.com/ps2

https://www.eurogamer.net/articles/r_pathofneo_ps2

https://twvideo01.ubm-us.net/o1/vault/GD_Mag_Archives/GDM_October_2005.pdf

### Software Developer Design Documents

| Game/Series           | Publisher     | Design Doc Format             | UPC                  | URL                                                                 |
|-----------------------|---------------|-------------------------------|----------------------|----------------------------------------------------------------------|
| Grim Fandango         | LucasArts     | Printed puzzle design doc     | 811949034927         | https://mixnmojo.com/news/Grim-Fandango-Design-Document-Released    |
| Metal Gear Solid 2    | Konami        | Interactive design archive    | 083717200543         | https://www.mobygames.com/game/ps2/document-of-metal-gear-solid-2   |
| King's Quest VI       | Sierra        | Excerpts in collection        | 020626714763         | https://kingsquest.fandom.com/wiki/Behind_the_Developer%27s_Shield  |
| SCUMM Games Archive   | LucasArts     | Public archive (PDFs)         | N/A                  | http://wilmunder.com/Arics_World/Games.html                         |

## IR
www.hardwaresecrets.com/article/Building-an-Infrared-Transmitter-for-Your-PC/86/2

Console
- gba micro ( UPC: 045496717131 )
- ds lite ( UPC: 045496718350 )

XBox One Controller 
- PowerA Wired Controller ( UPC: 617885017926 )[tiny tina](https://www.gamestop.com/gaming-accessories/controllers/xbox-series-x%7Cs/products/powera-tiny-tinas-wonderlands-enhanced-wired-controller-for-xbox-series-x-and-s/341813.html)

Playstation 4 Controller
- Hori Mini Wired Gamepad ( UPC: 0711719516743 )

Wireless Sensor Bar
- mad catz wireless sensebar ( UPC: 728658013448 )
http://www.amazon.com/dp/B000V9GSEM
http://www.frys.com/product/5233247
http://www.bestbuy.com/site/olspage.jsp?type=product&amp;id=1195599475125
http://www.buy.com/prod/208713821.html

Wii Classic Controller ( UPC: 045496890322 MPN: RVLARW ) 
http://product.half.ebay.com/_/56832984

16GB Memory Stick Pro Duo Mark2 ( UPC: 027242713130 )
http://www.buy.com/retail/product.asp?sku=207534895
http://www.walmart.com/catalog/product.do?product_id=9854472

8GB SDHC Memory Card
http://www.walmart.com/catalog/product.do?product_id=10660682
http://www.meritline.com/kingston-8gb-sdhc2-class6-sd-card---p-18668.aspx
http://www.shop4tech.com/item7135.html
http://www.newegg.com/Product/Product.aspx?Item=N82E16820208293
http://www.buy.com/prod/204333365.html

## Accessories

### S-Video to HDMI Converter
http://www.monoprice.com/products/product.asp?c_id=101&cp_id=10114&cs_id=1011406&p_id=7111&seq=1&format=3#specification

### SCART Converter
https://www.newegg.com/p/pl?d=scart

### SD Card Reader
http://www.monoprice.com/products/product.asp?c_id=103&amp;cs_id=1030601&amp;p_id=5470

### Gamecube Memory Card
http://product.half.ebay.com/_W0QQtgZinfoQQprZ54816839 ( UPC: 045496950170 )
http://product.half.ebay.com/_W0QQprZ46856753QQtgZinfo ( UPC: 045496950583 )

### Gamecube Action Replay ( UPC: 850006000036 )

http://www.buy.com/prod/50014357.html 
http://www.amazon.com/dp/B00008DHLX

### Genesis Controller

http://www.sega-16.com/2004/08/genesis-accessory-peripheral-guide/

### PlayStation Controller
- Dualshock 3

https://www.gamestop.com/video-games/playstation-3/10069638.html

https://www.overstock.com/Electronics/28956920/product.html ( UPC: 711719174097, 711719990048, 707003242054, 79531840973, 71171999010, 711719805007, 711719236337, 707003240289, 711719990048)

https://www.psdevwiki.com/ps3/DualShock_3

### Gamecube Controller
#### WaveBird
http://product.half.ebay.com/_W0QQprZ46849929QQtgZinfo ( UPC: 045496950200 )
http://product.half.ebay.com/_W0QQtgZinfoQQprZ46842280 ( UPC: 045496950521 )

#### WaveBird Platinum ( UPC: 045496950538 )

#### Nyko Wand + ( UPC: 00743840871002 )
http://www.buy.com/prod/215794162.html

#### Nyko Kama Wireless Controller ( UPC: 743840870272 )
http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=68826
http://www.amazon.com/dp/B0012R58LG/
http://www.microcenter.com/single_product_results.phtml?product_id=0281841
http://www.newegg.com/Product/Product.aspx?Item=N82E16878112014
http://www.buy.com/prod/206895057.html

#### Nyko Kama Wired Controller ( UPC: 743840870753 )
http://www.amazon.com/dp/B001PAAE7I/
http://www.microcenter.com/single_product_results.phtml?product_id=0305675
http://www.newegg.com/Product/Product.aspx?Item=N82E16878112021
http://www.buy.com/prod/210633861.html

#### MadCatz MicroCon Wireless Controller ( UPC: 728658556860 )
http://www.frys.com/product/4795579
http://www.amazon.com/dp/B0006L7UWE
http://www.buy.com/prod/50026525.html
http://www.techforless.com/cgi-bin/tech4less/MOV-556860
http://www.microcenter.com/single_product_results.phtml?product_id=0307970
http://www.newegg.com/Product/Product.aspx?Item=N82E16878104035

#### Phantiq ShockWave Wireless Controller ( UPC: 892044001002 )
http://www.buy.com/prod/211532777.html
http://www.buy.com/prod/211144692.html
http://www.gameexpress.com/product_detail.cfm?UPC=892044001002&amp;Section=Controllers

#### Thrustmaster T-Wireless NW Gamepad ( UPC: 663296412447 )
http://www.amazon.com/dp/B000WRZTAC
http://www.buy.com/prod/205835396.html
http://www.techforless.com/cgi-bin/tech4less/663296412447
http://www.newegg.com/Product/Product.aspx?Item=N82E16878157008
http://www.microcenter.com/single_product_results.phtml?product_id=0292003
http://techliquidators.com/index.cfm/p/34/i/1205925

#### Intec GameCube Mini Wireless Controller ( UPC: 804926050855 )
http://www.amazon.com/dp/B00026RIYS
http://www.buy.com/prod/208181494.html
http://www.walmart.com/catalog/product.do?product_id=10984136
http://www.meijer.com/catalog/product.jsp?productId=131813
http://www.newegg.com/Product/Product.aspx?Item=N82E16878110108

### Sixaxis SCPH-98040 ( UPC: 711719804000)
http://www.amazon.com/dp/B000K1CS5Y/
http://www.play-asia.com/ps3-wireless-controller-sixaxis/13/702jk1
http://product.half.ebay.com/Sony-SIXAXIS-Game-pad-Sony-PlayStation-3_W0QQprZ63468797QQtgZinfo

### Component Cables
http://www.monoprice.com/products/product.asp?c_id=108&amp;cs_id=1083001&amp;p_id=3566

### Video Capture Cards
http://www.undefinedrange.com/posts/console-gaming-in-osx
https://sites.google.com/site/forwardvideoau/software/videoglide

### PS2 to XBox360 Controller Adapter
http://www.rakuten.com/prod/playstation-2-3-to-xbox360-controller-adapter/222576182.html?scid=pc_ci_adid25200

### PS3 to XBoxOne Controller Adapter

### Hori PlayStation Gem Pad Sapphire 3
http://www.amazon.com/HORI-PlayStation-Gem-Pad-Sapphire-3/B00EOI2MRS/

### Logitech-PlayStation-2-Cordless-Action-Controller
http://www.amazon.com/dp/B0001VNNE8/

### Playstation Now Streaming Console (UPC: 711719052418)

## Console Power Supply Connectors and AC/DC Type

| Console          | Female Connector on Console                          | AC/DC Type |
|------------------|------------------------------------------------------|------------|
| PS1              | IEC 60320 C8 (figure-8) on original; barrel DC jack on PSOne Slim | Original: AC (internal PSU); Slim: DC (external adapter) |
| PS2              | Fat: IEC 60320 C8 (figure-8); Slim: barrel DC jack   | Fat: AC (internal PSU); Slim: DC (external adapter) |
| PS3              | Fat: IEC 60320 C14 (3-pin PC style); Slim/Super Slim: IEC 60320 C8 | AC (internal PSU) |
| PS4              | PS4/Slim: IEC 60320 C7 (figure-8); Pro: IEC 60320 C13 | AC (internal PSU) |
| PS5              | IEC 60320 C7 (figure-8)                              | AC (internal PSU) |
| Xbox (Original)  | IEC 60320 C7 (figure-8)                              | AC (internal PSU) |
| Xbox 360         | Proprietary DC barrel connector from external brick  | DC (external adapter) |
| Xbox One         | Original: proprietary DC barrel from external brick; S/X: IEC 60320 C7 | Original: DC (external adapter); S/X: AC (internal PSU) |
| Nintendo Wii     | Proprietary rectangular DC plug from external adapter | DC (external adapter) |
| Nintendo Wii U   | Proprietary rectangular DC plug (WUP-002 adapter)    | DC (external adapter) |
| Sega Dreamcast   | IEC 60320 C7 (polarized figure-8)                    | AC (internal PSU) |

## Switch
### Physical
* Princess Peach: Showtime! 
* The Legend of Zelda: Echoes of Wisdom
* MLB The Show 23
* Neo: The World Ends with You
* Bakugan: Champions of Vestroia
* Xenoblade Chronicles X: Definitive Edition
* Lego Horizons
* Super Mario RPG
* Mario and Luigi Brothership
* DKC: Tropical Freeze
* Funko Fusion
* Persona 5 Tactica
* Disgaea 1 Complete
* Sonic X Shadow Generations
* Shiren the Wanderer
* Broforce
* Teenage Mutant Ninja Turtles: Splintered Fate
* World of Goo 2
* Shadow of the Ninja - Reborn
* Flashback 2
* Blazing Strike
* Fantasy Life i: The Girl Who Steals Time
* Ys X: Nordics
* Metal Gear Solid: Master Collection Vol.1
* Front Mission 1st: Limited Edition - Nintendo Switch
* disney illusion island
* blue fire
* the forgotten city 
* game builder garage
* boomerang x
* bayonetta 3
* Trine 5: A Clockwork Conspiracy
* Bayonetta Origins
* The Making of Karateka
* Super Mario Bros. Wonder
* Metroid Prime Remastered
* live a live 
* xenoblade chronicles 3
* Mario Strikers
* kirby's return to dream land deluxe
* Super Monkey Ball: Banana Mania
* Mighty Switch Force! Collection
* Azure Striker GUNVOLT: STRIKER PACK
* Disaster Report 4: Summer Memories
* Tokyo Mirage Sessions #FE Encore
* The Smurfs: Mission Vileaf Collector's Edition
* Dragonball FighterZ
* Mortal Kombat 11: Aftermath Kollection
* Resident Evil 6
* Baldur's Gate Enhanced Collection
* Mega Man Legacy Collection 1 + 2
* Capcom Fighting Collection
* Aladdin and The Lion King
* The Wonderful 101 Remastered
* Ghostbusters: The Video Game Remastered
* SpongeBob SquarePants: Battle for Bikini Bottom - Rehydrated
* Sonic Mania Plus Team Sonic Racing Double Pack
* Skullgirls 2nd Encore
* AeternoBlade II
* Pikmin 3
* Bowser's Fury
* Oddworld Collection
* Captain Toad
* Luigi's Mansion 3
* Kakarot
* Astral Chain
* Crash 4
* Ni No Kuni II: Revenant Kingdom
* Trials of Mana
* Sphinx and the Cursed Mummy
* Legend of Kay Anniversary
* NBA 2K Playgrounds 2
* Ys Origin 
* Rune Factory 5
* Fate Extella Link
* Rayman Legends Definitive Edition
* Hyrule Warriors Definitive Edition
* Hyrule Warriors Age of Calamity
* Animal Crossing: New Horizons
* Kirby and the Forgotten Land
* AVICII Invector
* Arms
* God Eater 3
* Game Builder Garage
* Disgaea 5 Complete

### E-Shop
* Tales of Kenzera: Zau
* Torched
* Eternal Palace Sakura
* The Angry Video Game Nerd
* Yars Recharged
* Billion Road
* Bomb Rush Cyberfunk
* The Church in the Darkness
* The Punchuin
* Yars Rising
* Carmen Sandiego
* Mighty Morphin Power Rangers: Rita's Rewind
* Tactics Ogre: Reborn
* [Tetris](https://www.nintendo.com/us/store/products/arcade-archives-tetris-the-absolute-the-grand-master-2-plus-switch/)
* Puyo Puyo Tetris 
* KORG Gadget
* while True: learn()
* MathLand
* Kirby's Dream Buffet
* Lost in Play
* S.U.M. - Slay Uncool Monsters
* Archery Legend
* Digitris
* Lovers in a Dangerous Spacetime
* Don't Starve Together
* Chinatown Detective Agency
* Animal Well
* Picklock
* Shadow of the Ninja – Reborn
* Wonder Boy: The Dragon's Trap
* Ys Origin
* Might & Magic - Clash of Heroes : Definitive Edition
* Music Box
* Retro Revengers
* 890b
* Zel
* Chrono Cross
* Last Day of June
* Lorelei and the Laser Eyes
* Star Wars: Dark Forces Remaster
* El Shaddai HD Remaster
* Puzzle Bobble Everybubble!
* Bo: Path of the Teal Lotus
* Neva
* Nintendo World Championships
* Astebreed
* world of goo
* human: fall flat
* n++ 
* keep talking 
* totally reliable
* tesla
* tunche
* vendetta
* crowsworn

* Samurai Showdown
* Treachery in Beatdown City
* Combat Core
* Untitled Goose Game
* The Touryst
* Ender Lilies
* Grim Fandango Remastered
* Sam & Max Save The World Remastered
* Sam & Max: Beyond Time and Space Remastered
* Batman - The Enemy Within Shadows Edition
* Tetris Effect: Connected
* Runbow
* Blue Fire
* Bastion
* Starlink Battle for Atlas
* Asphalt 9: Legends
* Fast RMX
* 99 Vidas Definitive Edition
* RWBY: Grimm Eclipse - Definitive Edition
* Hob: Definitive Edition
* CrossCode
* Spiritfarer
* Sakuna: Of Rice and Ruin
* Toree 3D
* Eastward
* Yooka-Laylee and the Impossible Lair
* Blazing Chrome
* Ion Fury
* EverSpace
* River City Girls
* Beat em up Bundle
* Earth Wars
* Freedom Planet
* Marvel Ultimate Alliance 3: The Black Order
* Yooka Laylee
* Ori and the Blind Forest: Definitive Edition
* Raji: An Ancient Epic
* Brothers: A Tale of Two Sons
* Kirby Fighters 2
* Moto Racer 4
* Street Soccer
* Gunman Clive HD Collection
* Dust: An Elysian Tail
* Levelhead
* Steamworld Dig
* Inked: A Tale of Love
* Drawn to Life: Two Realms
* Mighty Gunvolt Burst
* Sayonara Wild Hearts
* Kunai
* Unpacking
* Unmetal
* Angry Video Game Nerd I & II
* Pool: 8 Ball Billiards
* Golf Story
* Undertale
* Shovel Knight
* Never Stop Sneakin
* Mercenary Kings
* Retro City Rampage
* Steven Universe: Unleash the Light
* Knockout City
* Within the Blade
* Teenage Mutant Ninja Turtles: Shredder's Revenge
* Fantasy Strike
* Neon Abyss
* Bear With Me: The Lost Robots
* Implosion
* Thief Simulator
* Inside
* Mark of the Ninja Remastered
* Earth Defense Force: World Brothers
* A Hat in Time
* Samurai Jack: Battle Through Time
* Kaze and the Wild Masks
* Dragon Quest Builders
* The Turing Test
* The End is Nigh
* Pumpkin Jack
* SteamWorld Heist: Ultimate Edition
* Owlboy
* Wonder Boy
* Monster Boy and the Cursed Kingdom 
* Cave Story+
* Lord of the Rings: Gollum
* SparkLite
* Shovel Knight: Treasure Trove
* Mega Man Zero / ZX Legacy Collection
* Panzer Paladin
* Kirby Star Allies

## Dreamcast
* Twinkle Star Sprites
* Last Blade 2

## WII U
* Super Smash Bros Wii U
* Twilight Princess HD
* Skylanders Superchargers
* Tekken Tag Tournament 2
* Fast Racing Neo
* Pokken Tournament
* Mario Tennis
* Mario vs. Donkey Kong Tipping Stars
* Wii Fit U
* Wii Sports Club
* Yoshi's Woolly World
* Pac-Man and the Ghostly Adventures 2
* Rodea the Sky Soldier - $10 https://www.pricecharting.com/game/wii-u/rodea-the-sky-soldier
* Project Zero: Maiden of Black Water
* Tokyo Mirage Sessions #FE
* [Nintendoland](https://en.wikipedia.org/wiki/Nintendoland) — Wii U launch title built around GamePad asymmetry
* [ZombiU](https://en.wikipedia.org/wiki/ZombiU) — Wii U–specific survival horror (later ported as Zombi without GamePad features)
* [Star Fox Zero](https://en.wikipedia.org/wiki/Star_Fox_Zero) — motion- and GamePad-centric rail shooter by PlatinumGames
* [Paper Mario: Color Splash](https://en.wikipedia.org/wiki/Paper_Mario:_Color_Splash) — GamePad painting mechanics and card combat
* [Yoshi's Woolly World](https://en.wikipedia.org/wiki/Yoshi%27s_Woolly_World) — yarn-aesthetic co-op; no direct Switch port (Craft World is a distinct Wii U/3DS-era cousin)
* [Mario Party 10](https://en.wikipedia.org/wiki/Mario_Party_10) — Wii U version with GamePad features not replicated on Switch
* [The Wonderful 101 (Wii U original)](https://en.wikipedia.org/wiki/The_Wonderful_101) — original Wii U release not directly ported (later remaster is a separate project)
* [The Legend of Zelda: The Wind Waker HD](https://en.wikipedia.org/wiki/The_Legend_of_Zelda:_The_Wind_Waker_HD) — Wii U HD remaster of GameCube title; that HD build has not been reissued on Switch
* [The Legend of Zelda: Twilight Princess HD](https://en.wikipedia.org/wiki/The_Legend_of_Zelda:_Twilight_Princess_HD) — Wii U HD remaster of Wii title; not ported to Switch
* [Sonic Lost World (Wii U version)](https://en.wikipedia.org/wiki/Sonic_Lost_World) — Wii U version had exclusive content/features not present in other ports

### Co-Op
* Tank! Tank! Tank!
* [Kirby and the Rainbow Curse](https://en.wikipedia.org/wiki/Kirby_and_the_Rainbow_Curse) — touch/GamePad mechanics central to gameplay
* [Affordable Space Adventures](https://en.wikipedia.org/wiki/Affordable_Space_Adventures) — indie title designed around GamePad instrumentation

## WII
https://www.reddit.com/r/wii/comments/apbep0/best_wii_games_that_dont_require_a_nunchuk/
* Yoga Wii
* Sega Bass Fishing
* Bomberman Land
* Kirby's Return to Dream Land
* New Super Mario Bros - 0 ( UPC: 045496901738 )
* X-Men Destiny
* The Simpsons Game
* Conduit
* Conduit 2
* [Pandora's Tower](https://en.wikipedia.org/wiki/Pandora%27s_Tower)
* Rodea the Sky Soldier -  ( UPC: 813633015156) https://www.gamestop.com/PickUpAtStore/Request/143248/695
* Dragon Ball: Revenge of King Picollo - 0 ( UPC: 722674800235 ) http://www.ebgames.com/Catalog
* Bully - 0 ( UPC: 710425342998 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=15306
* Drawn to Life: The Next Chapter
* Scooby-Doo and the Spooky Swamp
* Bleach: Shattered Blade -  ( UPC: 010086650068 )
* Super Monkey Ball: Banana Blitz -  ( UPC: 010086650013 )
* Dragon Quest Swords: The Masked Queen and the Tower of Mirrors -  ( UPC: 4988601005142 )
* de Blob -  ( UPC: 785138301341 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=75698
* Final Fantasy Crystal Chronicles: The Crystal Bearers -  ( UPC: 4988601005258 )
* Final Fantasy Fables: Chocobo's Dungeon - 5 ( UPC: 662248908106 )
* Pinball Hall of Fame: The Williams Collection - 0 ( UPC: 650008400014 )
* Tomb Raider Anniversary - 0 ( UPC: 788687300087 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=14976
* Death Jr. -  ( UPC: 788687300124 )
* Deadly Creatures -  ( UPC: 785138301594 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=69538
* Ben 10: Protector of Earth -  ( UPC: 879278340008 )
* Order Up - 0 ( UPC: 802068101916 )
* Epic Mickey 2 ( https://www.ebay.com/itm/114023187364 )
* Tales Of Symphonia: Dawn of the New World
* Zack and Wiki: Quest for Barbados' Treasure - 0 ( UPC: 013388350018 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=12374
* Dawn of Discovery - 0 ( UPC: 008888174493 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=74423
* Sonic Unleashed -  ( UPC: 4974365142216 )
* Sega All-Stars Racing - 0 ( UPC: 010086650358 )
* Sega Superstars Tennis -  ( UPC: 010086650150 )
* Rayman TV Party -  ( UPC: 008888174950 )
* Rayman Origins: Episode 1 - 0 ( UPC:  008888176855 )
* Nights: Journey of Dreams -  ( UPC: 010086650075 )
* Samurai Warriors 3 - 5 ( UPC: 045496901936 )
* Smackdown 2010 -  ( UPC: 785138302669 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=74912
* Ben 10 Alien Force: Vilgax Attacks
* Real Heroes: Firefighter - 0 ( UPC: 815315001716 )
* Crash of the Titans - 0 ( UPC: 020626726511 )
* Crash: Mind Over Mutant - 0 ( UPC: 020626727563 )
* GT Pro Series - 0 ( UPC: 008888173236 )
* Ferrari Challenge - 0 ( UPC: 047875756694 )
* Spectrobes: Origins - 0 ( UPC: 712725005016 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=74629
* Klonoa - 0 ( UPC: 722674800181 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=74047
* Rockstar Table Tennis
* New Play Control! Mario Power Tennis
* Ghostbusters - 0 ( UPC: 742725277687 )
* Punch Out! - 0 ( UPC: 045496901493 )
* Ice Age: Dawn of the Dinosaurs - 0 ( UPC: 047875836235 )
* Super Paper Mario - 0 ( UPC: 045496900151 )
* Mario Galaxy - 0 ( UPC: 045496900434 )
* Mario Strikers - 0 ( UPC: 045496900212 )
* Mario Sluggers - 0 ( UPC: 045496901165 )
* Guilty Party ( UPC: 712725017521 )
* Kororinpa: Marble Mania - 0 ( UPC: 083717400523 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=64830
* The Simpsons Game - 0 ( UPC: 014633155280 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=1515
* Overlord: Dark Legend - 0 ( UPC: 767649402694 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=73409
* Drawn to Life: The Next Chapter - 0 ( UPC: 785138302270 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=75006
* Sin and Punishment: Star Successor - 0 ( UPC: 045496901820 )
* Shiren the Wanderer - 0 ( UPC: 730865700073 )
/ProductDetails.aspx?product_id=75475
* Rampage: Total Destruction
* Disaster: Day of Crisis ( UPC: 45496366445 )
* Tiger Woods 10 -  ( UPC: 014633190199 )
* Wii Play -  ( UPC: 045496900069 )
* Wii Music -  ( UPC: 045496901301 )
* Mini Ninjas - 0 ( UPC: 788687300148 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=74908
* Rabbids Go Home - 0 ( UPC: 008888175537 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=74523
* Tatsunoko vs. Capcom - 5 ( UPC: 013388350162 )
* Guilty Gear XX Accent Core Plus ( UPC: 893610001181 )
* Guilty Gear XX Accent Core ( UPC: 893610001068 ) http://www.amazon.com/dp/B000W12XPW/
* Need for Speed Nitro - 0 ( UPC: 014633158304 )
* MySims Agents - 0 ( UPC: 014633191486 )
* Sims 2: Castaway - 0 ( UPC: 014633158199 )
* Greg Hastings Paintball 2 - 0 ( UPC: 047875757356 )
* The Calling ( UPC : 083717400936 )
* Mushroom Men: The Spore Wars - 0 ( UPC: 899163001241 )
* Silent Hill: Shattered Memories - 0 ( UPC: 083717400851 )
* Trauma Team - 5 ( UPC: 730865700080 )
* Arc Rise Fantasia - 0 ( UPC: 853466001186 )
* Rogue Trooper: Quartz Zone Massacre - 0 ( UPC: 891563001487 ) http://www.ebgames.com/Catalog/ProductDetails.aspx?product_id=76244
* Sakura Wars ( UPC: 857823001499 ) 
* Red Steel 2 - 0 ( UPC: 008888174172 )
* Fragile: Farewell Ruins of the Moon - 0 ( UPC: 853466001285 )
* A Boy and his Blob - 0 ( UPC: 096427016120 )
* Gunblade NY: Special Air Assault Force and L.A Machineguns: Rage of the Machines - Arcade Hits Pack
* EA Sports Active ( UPC: 014633190458 )
* EA Sports Active NFL Training Camp ( UPC: 014633169157 )
* Endless Ocean: Blue World ( UPC: 045496901837 )
* GoldenEye 007 - 0 ( UPC: 047875837218 )
* Sonic Colors - 0 ( UPC: 10086650426 )
* Victorious Boxers: Revolution - 0 ( UPC: 853466001070 )
* Xenoblade Chronicles - 0 http://www.nintendo.com/games/detail/09LPao0thCWTobgndPH5UTuz4zsz63F4
* Ultimate Shooting Collection - 0 ( UPC: 695771900521 )
* TrackMania -  ( UPC: 897749002972 )
* LEGO Batman 2:DC Super Heroes -  ( UPC: 883929243372 )
* Lost in Shadow - 0 ( UPC: 083717401063 )
* Kirby's Epic Yarn - 0 ( UPC: 045496901998 )
* Kirby's Dream Collection ( UPC: 45496902933 )
* Kirby's Return to Dream Land
* PokePark Wii: Pikachu's Adventure ( UPC: 045496901950 )
* Family Feud 2010 ( UPC: 008888175698 )
* F1 2009 - 0 ( UPC: 767649403028 )
* Rune Factory Frontier - 0 ( UPC: 853466001155 )
* Go Vacation - 0 ( UPC: 722674800280 )
* Spongebob: Truth or Square -  ( UPC: 785138302652 )
* The Hip Hop Dance Experience ( UPC: 008888177456 )
* Thor: God of Thunder -  ( UPC: 010086650457 )
* Top Spin 4 -  ( UPC: 710425349416)
* Virtua Tennis 4 - 0 ( UPC: 10086650488 )
* ExerBeat - 0 ( UPC: 722674800273 )
* Rhythm Heaven Fever - 0 ( UPC:  045496902742 )
* The Kore Gang - 0 ( UPC:  742725282469 )
* Driver: San Francisco - 0 ( UPC:  ) 
* Wii Play: Motion -  0 ( UPC: 045496902476 )
* Back to the Future - The Game - 0 ( UPC: 812303010224 )
* Fortune Street - 0 ( UPC: 0045496902650)
* Donkey Kong Country Returns - 5 ( UPC: 045496902001 ) 
* Sid Meier's Pirates -  ( UPC: 710425348693 )
* Onechanbara -  ( UPC: 879278340053 )
* Prince of Persia: The Forgotten Sands -  ( UPC: 008888175827 )
* Deepak Chopra's Leela - 0 ( UPC: 785138305363 )
* Spider-Man: Web of Shadows -  ( UPC: 047875832930 )
* X-Men Origins: Wolverine -  ( UPC:  047875836099 )
* Batman: The Brave and the Bold -  ( UPC: 883929124428 )
* Pandora's Tower - 5 ( UPC: 853466001551 )
* Marvel Super Heroes Super Squad: The Infinity Gauntlets ( UPC: 785138303772 )
* Disney Universe
* The Sims 3
* EA Playground
* Octomania
* Potpourri
* Create
* You Don't Know Jack

### KIDS
https://www.taminggaming.com/

https://en.wikipedia.org/wiki/Category:Children%27s_educational_video_games

* Berenstain Bears and the Spooky Old Tree
* The Hardy Boys: Hidden Theft
* Wild Earth: African Safari
* JumpStart Get Moving
* Octomania
* How to Train Your Dragon 2
* Reader Rabbit: 1st Grade
* The Grim Adventures of Billy & Mandy
* Blast Works
* Chicken Little
* Power Rangers Samurai ( UPC: 722674800358 )
* Spy Fox in Dry Cereal
* Meet the Robinsons
* Looney Tunes Acme Arsenal 
* Nicktoons MLB
* Samba de Amigo
* Disney Planes
* Disney Planes: Fire & Rescue
* Toy Story 3
* Tangled
* Happy Feet 2
* Wreck-it-Ralph
* Rise of the Guardians
* Samurai Heroes
* Star Wars: The Clone Wars - Republic Heroes
* Alvin And The Chipmunks 
* Scooby Doo and the Spooky Swamp Wii
* Puss in Boots
* Ice Age: Continental Drift
* The Adventures Of Tintin
* Spray
* Birthday Party Bash
* Championship Foosball
* Shrek: Forever After
* Nerf n Strike
* Nicktoons: Attack of the Toybots 
* Teenage Mutant Ninja Turtles
* Ben 10 Omniverse 2
* SpongeBob SquarePants: Plankton's Robotic Revenge
* Angry Birds Star Wars
* Smurfs 2
* Wipeout
* Phineas and Ferb
* Turbo: Super Stunt Squad
* Rise of the Guardians
* Scooby-Doo! and the Spooky Swamp
* Kid Adventures: Sky Captain

WII REMOTE
===========
https://www.neogaf.com/threads/best-wii-games-with-minimal-no-motion-controls.439066/

https://www.reddit.com/r/patientgamers/comments/1ulnrg/wii_games_that_only_require_the_wiimote/


CLASSIC CONTROLLER
===================
* The Legend of Spyro: The Eternal Night
* MX vs. ATV: Untamed ( UPC: 785138301358 )
* MySims Racing ( UPC: 014633191318 )
* NASCAR Kart Racing ( UPC: 014633191813 )
* A Boy and His Blob
* Conduit 2 ( UPC: 010086650433 )
* Dragon Ball: Revenge of King Piccolo
* Klonoa
* The Last Story ( UPC: 4902370518665 ) https://www.ebay.com/itm/264589365130
* Dokapon Kingdom
* Monster Hunter Tri
* Pro Evolution Soccer 2013
* FIFA 2011
* NBA 2K12
* FIFA 15


WIIWARE (https://vgcollect.com/browse/wiishopna)
========
* LostWinds
* And Yet it Moves
* Fluidity
* ShadowPlay
* escapeVektor: Chapter 1
* Airport Mania: First Flight
* Liight
* Mix Superstar
* Art Style: light trax
* Water Warfare
* GhostSlayer
* Midnight Pool
* Tetris Party
* NyxQuest: Kindred Spirits
* Final Fantasy IV
* Pearl Harbor Trilogy
* Rage of the Gladiator
* Arkanoid Plus!
* Bit.Trip Void
* Bit.Trip Core
* Bit.Trip Runner
* Castlevania: The Adventure ReBirth
* Art of Balance
* Lead the Meerkats
* Pokémon Rumble
* http://wehackwii.pbworks.com/w/page/24811097/WiiWare%20NTSCU


Virtual Console
======
* Ninja Gaiden Arcade
* Ninja Spirit
* Ristar
* Vectorman
* Indiana Jones
* Ironclad
* Crash N the Boys
* River City Ransom
* Lords of Thunder
* Gate of Thunder
* Super Dodgeball
* The Legend of the Mystical Ninja
* Ogre Battle
* Ogre Battle 64
* Super Mario 64
* Sin and Punishment
* Kirby's Adventure
* Riot Zone
* Rygar
* Zoda's Revenge: StarTropics II
* Ufouria: The Saga
* Ys I and II
* Harvest Moon
* The Ninja Warriors
* Super Thunder Blade
* Star Parodier
* Comix Zone ( https://www.youtube.com/watch?v=IjgNdMfg2ow )

<a href="http://en.wikipedia.org/wiki/List_of_Wii_games_that_use_the_Nintendo_GameCube_controller">GCN Controller Compatible Games</a>

## NINTENDO DS
### Touch Screen Only
* Where in the World is Carmen Sandiego? Mystery at the End of the World ( UPC: 5390102496692 )
* Goosebumps
* Hotel Dusk: Room 215 
* 9 Hours, 9 Persons, 9 Doors
* Simcity
* Syberia
* Personal Trainer: Math
* Bust-a-Move DS 
* Disgaea DS
* Ghost Trick: Phantom Detective
* Metroid Prime Pinball
* Ninja Gaiden DS
* Sid Meier
* Summon Night
* Wheel of Fortune
* Mazes of Fate
* Kirby: Canvas Curse
* Secret Files: Tunguska
* Syberia
* Phoenix Wright
* Ace Attorney Investigations
* Apollo Justice: Ace Attorney
* Miles Edgeworth: Ace Attorney
* Professor Layton and the Diabolical Box
* Professor Layton and the Unwound Future
* Women's Murder Club Games of Passion
* Brain Age
* Looney Tunes: Duck Amuck
* Looney Tunes: Cartoon Conductor
* Super Scribblenauts
* Mario vs. Donkey Kong: Mini-Land Mayhem
* Theatrhythm Final Fantasy

### Strategy
* Age of Empires: Mythologies
* Sid Meier's Civilization Revolution
* Marvel Trading Card Game
* Bleach: The 3rd Phantom
* Stark Trek: Tactical Assault
* Final Fantasy Tactics A2: Grimoire of the Rift
* Valkyrie Profile: Covenant of the Plume
* Super Robot Taisen OG Saga: Endless Frontier
* Big Brain Academy
* Endwar
* Feel the Magic: XX/XY
* Super Robot Taisen: OG Saga
* Laevatein Tactics
* Front Mission
* Drone Tactics
* Advance Wars: Days of Ruin
* Final Fantasy XII: Revenant Wings
* Glory Days 2
* Pokémon Conquest

### FPS
* C.O.R.E.
* Mazes of Fate
* Goldeneye: Rogue Agent
* Call of Duty: Modern Warfare: Mobilized

### Action
* Aliens: Infestation
* Monster House
* Ghostbusters
* Green Lantern - Rise of the Manhunters
* Eragon
* Sonic Colors
* Pac-Man World 3
* Toy Story 3
* Fullmetal Alchemist
* Marvel: Ultimate Alliance 2
* Alex Rider: Stormbreaker
* Rango
* Alice in Wonderland
* Thor: God of Thunder
* Iron Man
* Lilo and Stitch
* Meet the Robinsons
* Ratatouille
* Bolt
* Spider-Man 3
* Aliens Infestation
* Contra 4
* Dragon Ball: Origins
* Dragon Ball: Origins 2
* Mega Man Zero Collection
* de Blob 2
* Retro Game Challenge
* Spider-Man: The Battle for New York
* Mini Ninjas
* Rondo of Swords
* Ultimate Spider-Man
* Tomb Raider Underworld
* Teenage Mutant Ninja Turtles: Arcade Attack
* C.O.P. The Recruit
* Konami Classics: Arcade Hits ( UPC: 083717241225 )
* Big Hero 6: Battle in the Bay ( UPC: 834656090319 )

### Shooter
* Bangai-O Spirits
* Nanostray 2
* Contra IV
* Disney Planes ( UPC: 712725023508 )

### Platform
* Wario: Master of Disguise
* Garfield's Nightmare
* Legend of Starfy
* Henry Hatsworth
* Wreck-it-Ralph
* Adventure Time: Hey Ice King! Why'd You Steal Our Garbage?!!
* Super Princess Peach
* Kirby: Canvas Course
* Yoshi's Island
* Castlevania
* New Super Mario Bros ( UPC: 045496737313 )
* Power Rangers Samurai

### Adventure
* Spiderman: Shattered Dimensions
* Spectrobes
* Spectrobes: Beyond the Portals
* Kingdom Hearts 358/2 Days
* Mario &amp; Luigi: Partners in Time
* Mario &amp; Luigi: Bowser's Inside Story
* Lego Marvel Super Heroes: Universe in Peril ( UPC: 883929319794 )
* Lego Indiana Jones: The Original Adventures
* Kirby: Mass Attack
* Solatorobo: Red the Hunter
* Bee Movie Game


### RPG
* Lufia: Curse of the Sinistrals
* Dawn of Discovery
* Black Sigil: Blade of the Exiled
* Nostalgia
* How to Train Your Dragon
* Mr. Driller: Drill Spirits
* Radiant Historia
* Final Fantasy III
* Chrono Trigger
* Rune Factory
* Rune Factory 3: A Fantasy Harvest Moon
* Little King's Story
* Dragon Quest IX: Protectors of the Starry Sky
* Drawn to Life: The Next Chapter
* Atelier Annie: Alchemists of Sera Island
* Summon Night: Twin Age
* Etrian Odyssey II: Heroes of Lagaard
* Final Fantasy Crystal Chronicles: Ring of Fates
* The World Ends With You
* Shin Megami Tensei: Devil Survivor
* Shin Megami Tensei: Devil Survivor 2
* Valkyrie Profile
* Golden Sun DS
* Dawn of Heroes
* Suikoden Tierkreis
* Spectral Force Genesis
* Might &amp; Magic Clash of Heroes
* Lufia
* Final Fantasy: The 4 Heroes of Light
* Infinite Space
* Golden Sun: Dark Dawn

### Simulation
* Disney Planes
* Top Gun DS
* MySims Skyheroes
* IL-2 Sturmovik: Birds of Prey
* SimCity DS
* Burger Island

### Racing
* Mario Kart 7
* Diddy Kong Racing
* Madagascar Kartz
* Ferrari Challenge
* Race Driver GRID
* Need for Speed: Nitro
* Trackmania
* MX vs. ATV Reflex
* Sonic &amp; Sega All-Stars Racing
* DIRT 2

### Sports
* Rafa Nadal Tennis
* Mario Hoops 3 On 3
* Sega Superstars Tennis
* Peggle
* Rhythm Heaven
* Tecmo Bowl: Kickoff
* Smackdown vs Raw 2010

### Music
* Korg DS-10 Plus
* Lego Rock Band
* Rhapsody: A Musical Adventure
* Electroplankton
* Flipnote Studio

### Puzzle
* Meteos
* Bomberman Blitz
* Rooms: The Main Building
* Pokémon Trozei!
* Word Puzzle DS
* Puzzler
* Crosswords DS
* MySims Agents
* Bust-A-Move DS
* Where's Waldo? The Fantastic Journey

### KIDS
* Disney's Party
* Disney The Princess and the Frog
* Where the Wild Things Are
* Ben 10 Omniverse
* Brain Age: Train Your Brain
* Big Brain Academy 
* Mario Party DS
* Personal Trainer: Math
* Math Blaster in the Prime Adventure
* Mister Slime
* Free Running
* The Amazing Race
* My Virtual Tutor: Reading Pre-K to Kindergarten
* My Virtual Tutor: Reading -- First to Second Grade
* Reader Rabbit Kindergarten
* Drivers' Ed Portable
* My Fun Facts Coach
* Sesame Street: Cookie's Counting Carnival - The Videogame
* Sesame Street: Elmo's A-to-Zoo Adventure 
* World Championship Spelling
* Master Jin Jin's IQ Challenge
* Disney Friends
* DreamWorks Madagascar 3 & The Croods: Combo Pack
* Ben 10 Triple Pack ( UPC: 879278320277 )


### DSiWARE
* Shantae: Risky's Revenge
* Spotto!
* Dark Void Zero
* X-Scape
* Starship Defense
* Pop Island - Paperfield
* Flight Control
* Cave Story
* Divergent Shift
* Phantasy Star Zero Mini
* Valet Parking 1989
* DodoGo!
* Mighty Flip Champs
* Escapee GO!
* Alpha Bounce
* Aura Aura Climber
* Surfacer+
* Art Style Intersection
* Art Style Digidrive

### DSiWare Demos
http://davr.org/ds2/demos2/
http://www.ehow.com/how_6520607_send-ds-demos-using-computer.html
http://library.dev-scene.com/index.php?dir=DS/PC/WMB/
http://wiki.akkit.org/Downloadable_DS_Demos
http://www.tobw.net/dswiki/index.php?title=How_to_run_code

## ANDROID
* Crash Bandicoot: On the Run!
* Canabault
* Fire Emblem Heroes
* Collection of SaGa: Final Fantasy Legend
* Dan the Man
* One Piece: Fighting Path
* Lost in Harmony
* Final Fantasy Brave Exvius: War Of The Visions'
* Sonic 4
* Mickey: Castle of Illusion
* Rayman Classic
* World of Goo
* Jetpack Joyride
* NBA Jam
* Injustice
* Lego Marvel Super Heroes
* Tomb Raider
* Gunman Clive
* Marvel Pinball
* Sonic and SEGA All-Stars Racing
* DuckTales: Remastered
* Scribblenauts Unlimited
* Lode Runner

## iOS
* Crash Nitro Kart
* Earthworm Jim
* de Blob
* Shantae: Risky's Revenge
* Cave Story
* Mirrors Edge 
* Dark Void Zero
* Spider-man: Total Mayhem
* ScribbleNauts
* Lode Runner

## CHROME OS
* Solitaire
* Word Search
* Web Quake
* Frozen Bubble
* Happy 8 Puzzle
* Robo-Ninjs
* Beambox

## GAMECUBE
* Alien Hominid
* WWE Wrestlemania XIX
* Naruto: Clash of Ninja
* One Piece: Grand Battle
* X-Men Legends
* [X-Men Legends 2](https://www.lukiegames.com/X-men-Legends-2-Gamecube-Game.html)
* Disney's The Haunted Mansion ( UPC: 0739069630155 )
* Carmen Sandiego: The Secret of the Stolen Drums ( UPC: 5060031061925 )
* Fight Night Round 2
* Rayman Arena
* TMNT
* Digimon World 4
* Monster House
* Spawn Armageddon
* Goin' Quackers
* Freedom Fighters 
* Peter Jackson's King Kong
* Mega Man X Collection
* Teen Titans
* The Incredibles: Rise of the Underminer
* Kirby's Air Ride
* Battalion Wars
* Naruto: Clash of Ninja ( UPC: 0053941702014 )
* Bomberman Generations  - $10 ( UPC: 096427012863 )
* Bomberman Jetters 
* Tales of Symphonia - $20 ( UPC: 722674300025 )
* Skies of Arcadia Legends - $30 ( UPC: 010086610185 )
* Paper Mario - $10 ( UPC: 045496962050 )
* Zelda: The Wind Waker - $20 ( UPC: 045496960469 )
* Zelda: Twilight Princess - $25 ( UPC: 045496963071 )
* Grand Slam Tennis - $5 ( UPC: 014633190045 )
* Mario Sunshine - $10 ( UPC: 045496960346 )
* Wario World - $10 ( UPC: 045496960407 )
* Animal Crossing - $10 ( UPC: 045496960322 )
* Harvest Moon - $10 ( UPC: 719593090052 )
* Eternal Darkness - $20 ( UPC: 045496960056 )
* Super Smash Bros - $10 ( UPC: 045496960070 )
* Sonic Heroes - $5 ( UPC: 010086610253 )
* Sonic Adventure 2 - $20 ( UPC: 010086610079 )
* Sonic Gems Collection - $20 ( UPC: 010086610444 )
* Sonic Mega Collection - $10 ( UPC: 010086610239 )
* Beach Spikers  - $5 ( UPC: 010086610116 )
* Chibi Robo - $20 ( UPC: 045496963408 )
* Tomb Raider Legend - $20 ( UPC: 788687400176 )
* Robotech: Battlecry - $5 ( UPC: 739069630032 )
* The Simpsons: Hit &amp; Run - $10 ( UPC: 020626721103 )
* I-Ninja - $5 ( UPC: 722674300001 )
* Star Fox Adventures - $5 ( UPC: 045496960063 )
* Star Fox Assault - $15 ( UPC: 045496962074 )
* WWE Day of Reckoning 2 - $10 ( UPC: 785138380452 )
* Star Wars Rogue Squadron II: Rogue Leader - $5 ( UPC: 023272652586 )
* Dr. Muto - $10 ( UPC: 031719198870 )
* Chronicles of Narnia - $5 ( UPC: 712725001711 )
* Lego Star Wars ( UPC: 788687400138 )
* Batman Vengeance ( UPC: 008888150039 )
* Sega Soccer Slam ( UPC: 010086610048 )
* Ice Age 2 ( UPC: 020626724470 )
* Billy Hatcher and the Giant Egg ( UPC: 010086610147 )
* Amazing Island - $5 ( UPC: 010086610321 )
* Ultimate Muscle: Legends vs New Generation ( UPC: 045557184018 )
* Pool Paradise ( UPC: 893384000069 )
* Smuggler's Run ( UPC: 710425241260 )
* Pikmin - $10 ( UPC: 045496960025 )
* Pinball Hall of Fame - $5
* Animaniacs: The Great Edgar Hunt - $5 ( UPC: 5060050940324 )
* Midway Arcade Treasures

## 3DS
* Centipede Infestation
* Firefighter 3D
* Adventure Time: Finn & Jake Investigations
* Kingdom Hearts 3D: Dream Drop Distance
* The Adventures of Tintin: The Game
* Legend of Legacy
* LEGO The Hobbit
* Lego City Undercover: The Chase Begins
* Bit Trip Saga
* Puzzler World 2012
* Puzzle & Dragons Super Mario Bros. Edition
* Kung Fu Panda: Showdown of Legendary Legends
* Dead or Alive Dimensions
* Zero Escape
* Jake Hunter
* Scribblenauts Unlimited
* Mario https://www.gamestop.com/search/?q=3ds+mario&lang=default&start=0&sz=20
* Michael Jackson The Experience
* Mutant Mudds
* Yoshi's New Island
* Stella Glow
* Paper Mario: Sticker Star
* Jett Rocket II: The Wrath of Taikai
* Pac-Man and the Ghostly Adventures 2
* One Piece: Unlimited World Red
* Jake Hunter Detective Story: Ghost of the Dusk 
* Scooby Doo! & Looney Tunes Cartoon Universe: Adventure
* Frogger 3D
* Adventure Time: The Secret of the Nameless Kingdom
* Shakedown: Hawaii
* Azure Striker Gunvolt
* Hey Pikmin
* Detective Pikachu
* The Legend of Korra
* The Peanuts Movie: Snoopy's Grand Adventure
* Ironfall Invasion
* Team Kirby Clash Deluxe
* Monster Hunter Stories
* Kirby Battle Royale
* Mighty Switch Force
* Stretchmo
* Phineas and Ferb: Quest for Cool Stuff
* Mario & Luigi: Dream Team
* FIFA 13
* Lego Jurassic World
* Lego Pirates of the Caribbean
* Lego Lord of the Rings
* Captain America
* Nintendogs + Cats: French Bulldog and New Friends
* Brain Age: Concentration Training
* Penguins of Madagascar
* Skylanders (https://www.ebay.com/sch/i.html?_nkw=skylanders%20adventure%20starter%20pack%20bulk%203ds)
* Skylanders SuperChargers Racing
* Disney Planes: Fire & Rescue
* Yo-kai Watch Blasters
* Fantasy Life
* Zero Escape: Virtue's Last Reward
* Rodea the Sky Soldier
* Spongebob Hero Pants
* Poochy & Yoshi's Woolly World
* Pilotwings Resort
* Kirby Planet Robobot
* WWE All Stars
* Heroes of Ruin
* Ridge Racer 3D
* Ever Oasis
* River City: Tokyo Rumble
* The Legend of Legacy
* The Alliance Alive
* Project X Zone
* Tom Clancy's Ghost Recon: Shadow Wars
* Code Name S.T.E.A.M
* Spider-Man: Edge of Time
* Sonic Lost World
* Deca Sports Extreme
* Kirby: Triple Deluxe
* Giana Sisters
* Legend of Spyro
* Bit.Trip Collection
* Ultimate NES Remix
* Disney Art Academy
* Disney Magical World
* Captain Toad: Treasure Tracker
* 80's Overdrive
* Miitopia
* Radiant Historia
* Ace Combat: Assault Horizon Legacy 
* Langrisser Re:Incarnation Tensei
* Shadows of Valentia
* Epic Mickey: Power of Illusion
* River City: Knights of Justice
* RPG Maker Fes
* Kirby's Blowout Blast

## Wii U eShop
* Affordable Space Adventures

## 3DS eShop
* escapeVektor
* Moon Chronicles
* Monster Shooter
* Starship Damry
* Code of Princess
* ExCave
* Iron Combat
* Liberation Maiden
* Nano Assault EX
* Amazing Spider-Man

## Xbox
* Sid Meier's Pirates!
* Sphinx and the Cursed Mummy
* Chicken Little

## XBox360
* Super Robot Wars XO
* Bully: Scholarship Edition
* BattleZone
* Raiden IV
* Ace Combat 6
* Alan Wake

## Wii
* Battalion Wars 2

## DS
* Jagged Alliance

## PS3
* Hyperdimension Neptunia Victory
* Disgaea D2: A Brighter Darkness
* Star Ocean: Last Hope International 

## PS4/Xbox1
* [Dragon Quest XI](https://www.gamestop.com/video-games/playstation-4/176510.html)
* SUPERHOT: MIND CONTROL DELETE
* Katana Kami: A Way of the Samurai
* Grim Guardians: Demon Purge
* Demon Tides
* Snoopy's Grand Adventure
* Kojima
* Children of Morta
* Banner Saga Trilogy Bonus Edition
* Super Bomberman R 2
* Nier Replicant ver.1.22474487139
* Metro Exodus
* Armored Core VI
* Sayonara Wild Hearts
* Psychonauts 2
* Elden Ring
* Hollow Knight
* Red Dead Redemption 2
* Guilty Gear Xrd Revelator
* Raidou Remastered
* Darksiders Genesis
* Guilty Gear Strive
* Strider
* Overcooked
* The Addams Family: Mansion Mayhem - PlayStation 
* wonderful 101
* totally reliable delivery service
* river city saga
* Teenage Mutant Ninja Turtles: The Cowabunga Collection
* Soulcalibur VI Deluxe
* Journey to the Savage Planet
* Mad Max
* Dragon's Dogma
* Chronos: Before The Ashes
* Plants vs. Zombies: Battle for Neighborville
* Marvel's Guardians of the Galaxy
* Creed Champions
* Injustice 2 - Legendary Edition
* The Forgotten City
* Hot Wheels Unleashed
* Prince of Persia Remastered
* Brawlout
* Rocket League
* Scott Pilgrim
* It Takes Two
* Mickey Storm and the Cursed Mask
* Monster Hunter: World
* Monster Boy and the Cursed Kingdom
* Nier Automata
* Ghostrunner
* Mark of the Ninja: Remastered
* Shadow of the Warrior 2
* Beyond Blue
* Cobra Kai
* Shantae: Risky's Revenge
* Huntdown
* Foregone
* Star Wars: Squadrons
* Jedi Fallen Order
* Final Fantasy Type-0 HD
* Trine: Ultimate Collection
* Mafia: Trilogy
* The Witness
* Shadow Tactics: Blades of the Shogun
* Transformers Devastation
* Shadow of the Tomb Raider
* Rise of the Tomb Raider
* One Punch Man: A Hero Nobody Knows
* Override 2 Super Mech League Ultraman Deluxe Edition
* Control
* RAD
* Tropico 6
* Deliver us the Moon
* Deus Ex: Mankind Divided
* GreedFall
* Vampyr
* A Plague Tale: Innocence
* A Hat in Time
* Sonic Mania Plus
* Sonic Forces
* Celeste
* Wasteland 2
* Broken Age
* XCOM 2 Collection
* Valkyria Chronicles 4
* Shantae: Half-Genie Hero - Ultimate Edition
* Shantae and the Seven Sirens
* Shenmue I and II
* Indivisible
* Deus Ex: Mankind Divided
* Project CARS
* Middle Earth
* Life is Strange
* Wasteland 2
* Styx: Shards of Darkness
* Gravel
* Zoo Tycoon
* Control
* Metro Exodus
* Sherlock Holmes: Crimes & Punishments
* System Shock
* Vampire: The Masquerade – Bloodlines 2
* Ace Combat 7: Skies Unknown
* Spyro Reignited Trilogy
* Saban's Mighty Morphin Power Rangers: Mega Battle
* Lara Croft and the Temple of Osiris
* Remnant: From the Ashes

### Free-to-Play
* Dauntless

### Under 9 bucks
* Ghostbusters Remastered
* Destroy All Humans!
* The Messenger
* Dead Cells
* Mirror's Edge Catalyst
* UFC
* NBA 2k Playgrounds 2
* Constructor
* Fallout 4
* Fear Effect Sedna

### Co-Op
* A Way Out
* Diablo IV
* Sonic Mania
* Portal Knights
* Lego Ninjago
* Lego Jurassic Park
* Lego Villians
* Lego the Incredibles
* Lego Worlds
* Never Alone
* Divinity: Original Sin
* Bomberman R
* WRC 7

## Xbox1
https://www.microsoft.com/en-us/store/top-paid/games/pc?gameCapabilities=XboxLive&numberOfPlayers=CoopSupportLocal&category=
* Battletoads
* The Artful Escape
* Sable
* Nier Automata Become as Gods Edition
* Age of Empires IV: Anniversary Edition
* Disneyland Adventures
* Ori and the Blind Forest
* Rush: A Pixar Adventure
* Romance of the Three Kingdoms XIII
* Mighty Switch Force! Collection
* Red Faction Guerrilla Re-Mars-tered
* Quantum Break
* Fernz Gate
* Just Cause 4
* Halo Wars 2
* Streets of Rage 4
* Cyberpunk 2077
* LEGO Star Wars: The Skywalker Saga
* The Outer Worlds
* The Outer Wilds
* Twelve Minutes
* Dying Light 2
* Elden Ring
* Ori and the Will of The Wisps
* Tales of Arise
* Wasteland 3
* Rare Replay
* Ace Combat 6

## PS4
* Puppeteer 
* Once upon a puppet
* Of Ash and Steel
* Gravity Rush 2
* Volume
* Dreams
* Knack II
* Arcade Archives
* Double Dragon: Revive
* Final Fantasy Tactics – The Ivalice Chronicles 
* Tales of Graces f Remastered
* Project Sakura Wars https://www.bestbuy.com/site/sakura-wars-launch-edition-playstation-4/6403610.p?skuId=6403610
* Valkyria Chronicles Remastered
* MediEvil
* Guilty Gear Xrd Revelator
* Sackboy
* Spider-Man
* Final Fantasy VII Remake
* Fist of the North Star
* Ghost of Tsushima
* Gundam Versus
* Infamous First Light
* Judgement
* Mobile Suit Gundam Extreme
* Neptunia
* The Order 1886
* Death Stranding
* Dreams
* The Nathan Drake Collection
* Persona 5 Strikers


## PSP
* Air Conflicts: Aces of World War II
* Def Jam Fight for NY: The Takeover 
* Persona 2
* Chinatown Wars
* YS I & II
* Persona 3 Portable
* Lord of Arcana
* Ace Combat X: Skies of Deception
* Ace Combat: Assault Horizon Legacy
* God Eater
* Wipeout Pure
* Wipeout Pulse
* Metal Gear
* Daxter
* Ratchet
* Virtua Tennis
* Mega Man Powered Up
* Crush
* Patapon
* N+
* echochrome
* flOw
* Wild ARMs XF
* Sid Meier's Pirates
* Mega Man Maverick Hunter X
* Valkyrie Profile
* Killzone
* Field Commander
* Gradius Collection
* Ace Combat
* Exit
* Pursuit Force
* Darkstalkers Chronicle
* Pinball Hall of Fame
* Bomberman
* TOCA Race Driver
* Gurumin
* Jeanne d'Arc
* Final Fantasy Tactics: The War of The Lions
* Final Fantasy Dissidia
* Disgaea: Afternoon of Darkness
* Castlevania: The Dracula X Chronicles
* Star Wars: The Force Unleashed
* God of War: Chains of Olympus
* Star Ocean: The First Departure
* Crisis Core: Final Fantasy VII
* Hot Shots Golf: Open Tee 2
* Sonic Rivals
* Virtua Tennis: World Tour
* Tomb Raider: Anniversary
* Metal Gear Solid
* Persona 3 Portable
* Dead or Alive Paradise
* Disgaea Infinite
* Hot Shots Tennis: Get a Grip
* Kingdom Hearts: Birth by Sleep
* Tom Clancy's Ghost Recon: Future Soldier
* Ace Combat: Joint Assault
* Ys: The Oath in Felghana
* Valkyria Chronicles II 
* Zettai Hero Project: Unlosing Ranger vs. Darkdeath Evilman Review
* Carnage Heart Portable ( UPC: 4994934800040 )

## PSP Mini
* Young Thor

## PS VITA
* LittleBigPlanet
* The Binding of Isaac: Rebirth
* Uncharted
* Persona 4 Golden
* Wipeout 2048
* Street Fighter X Tekken 
* New Little King's Story
* F1 2011
* Need for Speed Most Wanted
* Tearaway
* Lumines
* Ys: Memories of Celceta
* Ultimate Marvel vs. Capcom 3
* Disgaea 4: A Promise Revisited
* Uncharted: Golden Abyss
* Atelier Rorona Plus: The Alchemist of Arland
* Atelier Totori Plus: The Adventurer of Arland
* Disgaea 3: Absence of Detention
* Tales of Hearts R 
* Hustle Kings
* Sly Cooper: Thieves in Time
* Steins;Gate 
* Tokyo Xanadu
* World of Final Fantasy
* Oddworld: Stranger's Wrath HD
* Adventures of Mana
* XCOM Enemy Unknown Plus
* MURAMASA REBIRTH: A CAUSE TO DAIKON FOR
* SLY COOPER: THIEVES IN TIME
* ALONE WITH YOU
* SHIREN THE WANDERER: THE TOWER OF FORTUNE AND THE DICE OF FATE
* TERRARIA
* VIRTUA TENNIS 4: WORLD TOUR EDITION
* SID MEIER'S CIVILIZATION REVOLUTION 2+
* ROGUE LEGACY
* SHANTAE: HALF-GENIE HERO
* ULTIMATE MARVEL VS. CAPCOM 3 
* DISGAEA 4: A PROMISE REVISITED
* PERSONA 4: DANCING ALL NIGHT 
* Valhalla Knights 3
* Macross Delta Scramble
* Demon Gaze
* Soul Sacrifice
* Freedom Wars


## PS3
https://en.wikipedia.org/wiki/High-definition_remasters_for_PlayStation_consoles#endnote_a

https://www.engadget.com/2010-12-07-netflix-ported-webkit-to-the-ps3-to-enable-html5-goodies-a-dyna.html

###  Co-Op
* One Piece Pirate Warriors 3
* Uncharted 3
* Gundam 3
* Watchmen
* Rayman Legends
* The Legend of Spyro: Dawn of the Dragon
* LittleBigPlanet
* Dragon's Crown
* Smackdown 2011
* Marvel: Ultimate Alliance 2
* Green Lantern: Rise of the Manhunters
* Bionic Command Rearmed
* Star Trek
* Marvel Super Heroes Super Squad: The Infinity Gauntlets
* Portal 2
* Rayman Origins
* Brave: The Video Game
* G.I. Joe: The Rise of Cobra
* Phineas and Ferb: Across the Second Dimension
* Sacred 3
* Virtua Tennis 4
* LEGO Movie Videogame
* Cloudy With a Chance of Meatballs 
* Aliens: Colonial Marines
* Sacred 2: Fallen Angel
* Chronicles of Narnia: Prince Caspian 
* All-Pro Football 2K8

### Greatest Hits
* Dishonored Game of the Year Edition
* Watch Dogs
* Fight Night Round 3
* Fight Night Round 4
* Tomb Raider Greatest Hits
* Uncharted 1&2 Dual Pack
* The Elder Scrolls V: Skyrim & Bioshock Infinite Greatest Hits Bundle
* Remember Me

### Single-Player
* Homefront
* Front Mission Evolved
* Earth Defense Force 2025
* Persona 5
* Drakengard 3
* Valkyria Chronicles
* Star Ocean: The Last Hope
* Prototype 2
* Sonic Generations
* The Legend of Heroes: Trails of Cold Steel
* The Legend of Heroes: Trails of Cold Steel II 
* El Shaddai: Ascension of the Metatron
* Asura's Wrath
* Starkhawk
* Tom Clancy's H.A.W.X
* Test Drive Unlimited 2
* Metal Gear Solid Revengence
* Beyond: Two Souls
* Dynasty Warriors: Gundam 3
* Samurai Heroes
* Lord of the Rings: War in the North
* Middle-earth: Shadow of Mordor
* Ratchet and Clank: All 4 One
* Armored Core V
* Armored Core IV
* Dynasty Warriors 7
* The Witch and the Hundred Knight
* Inversion
* Tomb Raider Collection
* The Disgaea Triple Play Collection
* inFamous Collection
* Diablo III
* BioShock Infinite: The Complete Edition
* Grand Theft Auto IV Complete Edition
* EA Sports Active 2.0 Bundle
* Atelier Shallie: Alchemists of the Dusk Sea
* Under Night In-Birth Exe:Late
* MX GP 14 
* L.A. Noire
* Mortal Kombat vs. DC Universe
* Fallout New Vegas: Ultimate Edition
* White Knight Chronicles II
* The Legend of Heroes: Trails of Cold Steel
* Portal 2
* Grand Theft Auto: San Andreas
* Grand Theft Auto IV: The Complete Edition
* The Amazing Spider-Man
* Mafia II
* Just Cause 2
* Mass Effect 3
* Peace Walker HD
* Odin Sphere Leifthrasir
* Shovel Knight
* Dragon's Crown
* Rayman Legends & Rayman Origins
* Call of Duty: Black Ops Collection 1-3
* Tales of Zestiria
* Tales of Xillia
* Tales of Xillia 2
* Tales of Xillia 1 & 2 Collection
* Hitman HD Trilogy
* Hitman Absolution
* Time and Eternity
* Atelier Escha & Logy: Alchemists of the Dusk Sky
* Kingdom Hearts HD 2.5 ReMIX
* Final Fantasy X / X-2 HD Remaster
* Retro City Rampage DX 
* Metal Gear Solid V: The Phantom Pain
* Star Ocean: Second Evolution
* Metal Gear Solid: The Legacy Collection
* The ICO & Shadow of the Colossus Collection
* Zone of the Enders HD Collection
* Ultimate Action Triple Pack
* 2K Essentials Collection
* Disney DuckTales Remastered
* Tales of Symphonia Chronicles & Tales of Graces F Dual Pack
* Borderlands Triple Pack

### PSN (https://en.wikipedia.org/wiki/List_of_download-only_PlayStation_3_games) (https://delistedgames.com/fat-princess/)
* FIFA 19
* Fat Princess
* Beyond Good and Evil HD
* Bionic Commando Rearmed 2
* Final Fight: Double Impact
* Game Dev Story
* Portal: Still Alive
* Freedom Cry
* Abyss Odyssey
* Dead Nation
* Sacred Citadel
* Legend of Kay - Anniversary
* Teenage Mutant Ninja Turtles: Out of the Shadows 
* Chroma Squad
* Double Dragon Neon
* Trine
* Arslan: The Warriors of Legend
* Child of Light Ultimate Edition
* Chariot
* Yakuza 5
* King's Quest: The Complete Collection
* Bit.Trip Presents...Runner2: Future Legend of Rhythm Alien
* Lara Croft and the Guardian of Light

## PC
* Arkham Origins: Blackgate Deluxe Edition
* [Arkham Origins](https://www.fanatical.com/en/game/batman-arkham-origins?aff_track=CJ&CJEVENT=ae2033747aed11f081a300e40a1cb827&utm_source=CJ&cj_pid=100770780&cj_aid=13797872)
* Final Fantasy XII: The Zodiac Age
* Disaster Report 4 Plus
* Lumines Remastered
* Human Fall Flat
* Ratchet and Clank: Rift Apart 
* Snoopy and the Great Mystery Club
* Virtua Tennis 3 ( UPC: 5060138430792 )
* NBA 2K9 ( UPC: 710425315046 )
* The Force Unleashed: Ultimate Sith Edition ( UPC: 618870122410 )
* X-Men Origins: Wolverine
* Rainbow Six: Vegas ( UPC: 705381163602 ) 
* Half Life 2 ( UPC: 014633098501 )
* Call of Duty 4: GOYE ( UPC: 047875332492 )
* Call of Duty 4 ( UPC: 047875331792 )
* KOTOR 2 ( UPC: 023272326180 )
* The Ship ( UPC: 187124000854 )
* Jetfighter 2015 ( UPC: 710425312700 )
* Sid Meier's Pirates ( UPC: 710425313943 )
* Attack on Pearl Harbor ( UPC: 894388002011 )
* Steins;Gate Re:Boot
* Akatori
* Dog Man: Bark in Action
* Disgaea Mayhem
* Valheim
* Aero the Acro-Bat Legacy + Sunsoft Lost Gems
* Danger Mouse
* Cat Me If You Can
* Trine 6: Together in Time
* Final Fantasy Resonance

### Mods
* http://swfans.wikia.com/wiki/The_Sith_Lords_Restored_Content_Mod
* http://www.gamercize.net/
* https://sites.google.com/site/ashholt/ps2softmod
* https://www.moddb.com/mods/resident-evil-4-2d-edition-for-gzdoomlzdoomdelta-touch/downloads

### Indie
* Hyper Light Drifter
* Night in the Woods
* Pyre
* Return of the Obra Dinn
* Into the Breach
* Subnautica
* Disco Elysium
* Katana ZERO
* My Friend Pedro
* Chicory: A Colorful Tale
* 12 Minutes
* Neon White
* Still Wakes the Deep
* Balatro
* The Ninja Saviors: Return of the Warriors


### Indie PC‑first titles by year (2005–2015)

| Year | Notable indie PC‑first titles | Newgrounds‑origin examples |
|---|---|---|
| 2005 | Darwinia; DROD: Journey to Rooted Hold; Democracy |  |
| 2006 | Dwarf Fortress; Gish; RollerCoaster Tycoon Classic | Fancy Pants Adventures |
| 2007 | Crayon Physics Deluxe; World of Goo; Aquaria |  |
| 2008 | Braid; Osmos; Audiosurf | Meat Boy (original Flash prototype on Newgrounds -> led to Super Meat Boy) |
| 2009 | Torchlight; Flower; Eufloria | The Last Stand (series started on Newgrounds; later standalone PC releases) |
| 2010 | Limbo; Super Meat Boy; Amnesia: The Dark Descent | Super Meat Boy (commercial release followed Newgrounds/flash prototype) |
| 2011 | Bastion; Frozen Synapse; Terraria | The Binding of Isaac (early Flash/indie roots on Newgrounds/indie portals) |
| 2012 | Fez; Spelunky (HD); Don't Starve |  |
| 2013 | Gone Home; Kentucky Route Zero; Papers, Please; Gunpoint |  |
| 2014 | The Binding of Isaac: Rebirth; Shovel Knight; This War of Mine |  |
| 2015 | Undertale; Her Story; Axiom Verge | Alien Hominid (original Newgrounds hit; later HD/expanded releases) |

## GBAFlash Backup
* https://sites.google.com/site/completesg/how-to-use/triiforce
* http://www.sosuke.com/ezflash/wiki/index.php/EZFlash_4

## Gameboy Homebrew
* http://www.gunmanclive.com/gameboy/
* http://gbdk.sourceforge.net/

## Dreamcast Homebrew
* http://www.dreamcast-scene.com/
* http://mc.pp.se/dc/sw.html
* https://en.wikipedia.org/wiki/List_of_commercially_released_independently_developed_Dreamcast_games
* http://www.racketboy.com/retro/sega/dreamcast/2015-dreamcast-homebrew-indie-titles-the-dreamcast-keeps-on-living

## Wii Homebrew
* https://html.com/blog/best-wii-homebrew-games/
* https://wiibrew.org/wiki/List_of_all_homebrew
* https://wiibrew.org/wiki/Homebrew_setup#Part_1:_Preparing_the_SD_Card

## Colecovision
* Buck Rogers: Planet of Zoom
* Congo Bongo
* Turbo
* Donkey Kong Jr.
* Wargames
* Spy Hunnter
* Zaxxon
* River Raid
* Burger Time

## Sega CD
* Shadowrun
* Afterburner III
* Road Rash

## Saturn
* Super Puzzle Fighter II Turbo
* Virtua On: Cyber Troopers (https://www.myabandonware.com/game/cyber-troopers-virtual-on-baq)
* The Incredible Hulk
* Golden Axe: The Duel
* Die Hard Trilogy
* Batman Forever: The Arcade Game
* Star Fighter
* Grid Runner
* Sega Ages
* X-Men: Children of the Atom

## PSOne
* Descent II
* Star Trek Invasion
* Omega Boost
* The World Is Not Enough 
* Parasite Eve
* RollCage
* RollCage Stage II
* Pepsiman
* Romance of the Three Kingdoms IV
* Pac-Man World
* Strider 2
* Torneko: The Last Hope
* Disney Kitchen
* Silent Bomber
* Bomberman Land
* NASCAR 2000
* Breath of Fire IV
* Bomberman
* Tail Concerto
* Guilty Gear ( UPC: 730865520145 )
* Incredible Crisis ( UPC: 091493054281 )
* Carnage Heart ( UPC: 711719460428 )
* Tiny Toon Adventures: Plucky's Big Adventure ( UPC: 815315000078 )
* Legend of Mana 
* Chrono Cross

## N64
* Mystical Ninja Starring Goemon ( UPC: 083717180142 )
* Goemon's Great Adventure ( UPC: 083717180142 )
* Looney Toons: Duck Dodgers ( UPC: 020295120115 )
* Ogre Battle 64 ( UPC: 730865730032 )
* WWF Wrestlemania 2000
* Monopoly
* Lode Runner 3-D
* Mischief Makers
* Rocket: Robot on Wheels
* Wipeout 64

## PS2
* Transformers (2003 - Melbourne House)
* Bujingai: The Forsaken City
* Sky Odyssey
* Valkyrie Profile: Silmeria
* Dog's Life
* The Matrix: Path of Neo
* SNK Arcade Classics Vol. 1
* Get on da Mic
* MTV Music Generator 2
* Star Wars Jedi Starfighter
* Rogue Agent
* Ratchet Deadlocked
* Power Rangers: Super Legends
* Dawn of Mana
* Greg Hastings Tournament Paintball MAX'D
* Sega Sports Tennis
* Ice Age: Dawn of the Dinosaurs
* MLB Power Pros
* Quantum of Solace
* Up
* Melty Blood: Actress Again
* Atelier Iris 2
* Ar tonelico II: Melody of Metafalica
* Mana Khemia 2: Fall of Alchemy
* MotorStorm Arctic Edge
* Justice League Heroes ( UPC: 788687500432 )
* Persona 4 ( UPC: 730865530304 )
* Persona 3: FES ( UPC: 730865530267 )
* Persona 3 ( UPC: 730865530212 )
* Valkyrie Profile 2: Silmeria ( UPC: 662248906102 ) (https://www.play-asia.com/valkyrie-profile-2-silmeria/13/7019yt)
* Dokapon Kingdom ( UPC: 730865530281 )
* Mister Mosquito
* Warship Gunner 2
* Aliens vs Predator: Extinction
* Road Trip
* Gadget Racers
* Heavenly Guardian
* Haunting Ground
* Blood Will Tell
* WWE All Stars

### Rare
* https://www.gamestop.com/search/pre-owned/rpg+strategy/?pmid=30682&prefn1=bvConsolidatedRating&prefn2=platform&prefn3=esrbRating&prefv1=4%20and%20up&prefv2=Game%20Boy%20Advance%7CGame%20Cube%7CNintendo%203DS%7CNintendo%20DS%7CNintendo%20Wii%7CPlayStation%203%7CXbox%20One&prefv3=T&view=new&start=80&sz=20
### Rarest PS2 JRPGs in the U.S. (Sorted by Release Date, with Series Info)

| Title                          | Publisher         | Developer                        | Release Date | UPC              | PS2 Exclusive | Part of a Series | Latest Series Entry Release Date | Notes on Rarity                                                                 |
|-------------------------------|-------------------|-----------------------------------|--------------|------------------|---------------|------------------|-------------------------------|----------------------------------------------------------------------------------|
| Ephemeral Fantasia            | Konami            | Konami Computer Entertainment Japan | 2001-07-09   | 083717200123     | false         | false            | —                             | Early PS2 title with time-loop mechanics; quickly forgotten                     |
| Tsugunai: Atonement           | Atlus             | Cattle Call                       | 2001-11-29   | 730865530021     | true          | false            | —                             | Atmospheric RPG with spiritual themes; very limited release                     |
| Unlimited Saga                | Square Enix       | Square                            | 2003-06-17   | 662248903033     | true          | true             | 2024-04-25 (SaGa Emerald Beyond) | Experimental mechanics; ninth entry in the SaGa series                          |
| Kuon                          | Agetec            | FromSoftware                      | 2004-12-07   | 093992010703     | true          | false            | —                             | Survival horror JRPG hybrid; very few copies released in North America          |
| Growlanser Generations        | Working Designs   | Career Soft                       | 2004-12-07   | 735366207588     | true          | true             | 2011-08-18 (Growlanser: Wayfarer of Time) | Bundled release of Growlanser II & III; niche tactical RPG with limited run     |
| Shadow Hearts: From the New World | XSEED / Midway | Nautilus (formerly Sacnoth)       | 2006-03-07   | 853466001025     | true          | true             | 2005-07-28 (Shadow Hearts: From the New World) | Third entry in a cult series; released late in PS2 lifecycle                     |
| Steambot Chronicles           | Atlus / Irem      | Irem Software Engineering         | 2006-05-23   | 730865530175     | true          | true             | 2006 (Battle Tournament PSP)   | Sandbox JRPG with mech combat; minimal advertising and late release             |
| Rule of Rose                  | Atlus             | Punchline                         | 2006-09-12   | 730865530175     | true          | false            | —                             | Extremely low print run; controversial themes led to limited distribution       |
| Ar Tonelico II                | NIS America       | Gust                              | 2009-01-20   | 857823001437     | true          | true             | 2010-01-28 (Ar Tonelico Qoga)  | Cult following but low initial shipment; second entry even rarer than the first |
| Mana Khemia 2                 | NIS America       | Gust                              | 2009-08-25   | 857823001450     | true          | true             | 2026 (Mana Khemia 3: The Return of Alchemy) | Alchemy-based RPG; overshadowed by bigger franchises                            |

## SNES
* NCAA Basketball
* Strike Eagle
* Wings 2: Aces High
* Front Mission
* Super Bomberman 2
* Syndicate
* Kirby's Avalanche
* Ogre Battle March of the Black Queen
* The Simpsons: Bart's Nightmare
* Populus
* Shadowrun
* Last Action Hero
* Theme Park
* Populus 2
* Cool World
* Harvest Moon
* Kirby's Dream Land 3
* Illusion of Gaia
* Marvel Super Heroes in War of the Gems

## Genesis
* Liberty or Death
* General Chaos
* Syndicate
* Seaquest DSV
* Animaniacs
* Spot Goes to Hollywood
* Flicky
* Pac Attack
* Pac Mania
* Tecmo World Cup
* The Lost World Jurassic Park
* E-Swat
* WWF Wrestlemania: The Arcade Game
* Shadown Squadron
* Skeleton Krew
* Zaxxon's Motherbase 2000
* Theme Park
* MUSHA
* Herzog Zwei
* Ranger X
* Star Trek: The Next Generation: Echoes From the Past
* Light Crusader
* Aerobiz Supersonic
* Outrunners
* Zero Tolerance
* Virtual Pinball
* Tecmo Super Hockey
* Tiny Toon Adventures: Buster's Hidden Treasure
* Disney's Aladdin
* Prince of Persia
* Sylvester and Tweety in Cagey Capers
* Sparkster
* Greatest Heavyweights
* Ristar
* The Adventures of Batman & Robin
* Red Zone

## C64/128/Amiga
* [First Samurai](https://en.wikipedia/org/wiki/First_Samurai)
* [0verkill](https://www.linuxlinks.com/0verkill/)
* [Omega](https://www.mobygames.com/game/1634/omega/screenshots/) (aka  T.A.N.C.)
* Movie Maker
* Tau Omega
* F-16 Combat Pilot
* Creatures II: Torture Trouble
* navy seals 
* ghosts n goblins
* duck tales
* ivan stewart
* Maniac Mansion
* Trash Man
* Mayhem in Monsterland
* Karate Champ
* Turrican
* Marble Madness
* Hudson Hawk
* The Addams Family
* Cool Croc Twins
* Garfield
* Donkey Kong (Atarisoft)
* EPYX World Games
* EPYX Championship Wrestling
* Battleship
* World Karate Championship
* Spy vs. Spy
* PitStop II
* Pinball Spectacular
* Night Mission Pinball
* [The Simpsons: Bart vs. the Space Mutants](https://en.wikipedia.org/wiki/The_Simpsons:_Bart_vs._the_Space_Mutants)
* [Top Gun](https://en.wikipedia.org/wiki/Top_Gun_%281986_video_game%29)
* [Platoon](https://en.wikipedia.org/wiki/Platoon_%281987_video_game%29)
* [Rambo: First Blood Part II](https://en.wikipedia.org/wiki/Rambo_%281987_video_game%29)
* [Indiana Jones and the Temple of Doom](https://en.wikipedia.org/wiki/Indiana_Jones_and_the_Temple_of_Doom_%281988_video_game%29)
* [Ghostbusters](https://en.wikipedia.org/wiki/Ghostbusters_%281984_video_game%29)
* [Back to the Future](https://en.wikipedia.org/wiki/Back_to_the_Future_%281985_video_game%29)
* [Star Wars: The Empire Strikes Back](https://en.wikipedia.org/wiki/Star_Wars:_The_Empire_Strikes_Back_%281982_video_game%29)
* [Beverly Hills Cop](https://en.wikipedia.org/wiki/Beverly_Hills_Cop_%281990_video_game%29)
* [RoboCop](https://en.wikipedia.org/wiki/RoboCop_%281988_video_game%29)
* [Paperboy](https://en.wikipedia.org/wiki/Paperboy_(video_game))
* [Wiz 'n' Liz: The Frantic Wabbit Wescue](https://en.wikipedia.org/wiki/Wiz_%27n%27_Liz)
* [Who Framed Roger Rabbit](https://gamefaqs.gamespot.com/c64/564233-who-framed-roger-rabbit-1988)
* Hacker II: The Doomsday Papers
* Spy vs Spy
* Zool
* Dan Dare: Pilot of the Future
* Ant Attack
* Platoon
* Tetris
* Mario Bros
* Maniac Mansion
* Arctic Fox
* Marble Madness
* Tau Ceti
* Rocky Horror Show
* King of Chicago
* Lemmings
* Amaurote
* Moonfall
* Ghetto Blaster
* Street Beat
* Diplomacy
* Defender of the Crown
* Project Stealth Fighter
* Red Storm Rising
* Gunship
* M.U.L.E.
* The Hunt for Red October
* Test Drive II (https://www.amazon.com/s?k=test+drive+ii+commodore)
* Jeopardy
* Monopoly
* Wheel of Fortune
* The Last Ninja
* Shuttle: The Space Flight Simulator
* B-17 Flying Fortress
* Carrier Command
* Killing Cloud

### C64 Homebrew
* https://www.lemon64.com/forum/viewtopic.php?t=71196
* https://github.com/spiroharvey/c64/blob/main/asm/C64%20Assembly%20Coding%20Guide.md
* https://github.com/wiebow/tetris.c64

### C64 Community
* https://buymeacoffee.com/kimlemon
* https://www.patreon.com/Bastichb64k

### C64 Family Games
| Category     | Game Title           | Release Date | Developer             | Publisher            | HTML5 Canvas Difficulty | MIT Scratch Difficulty | MIT Scratch Jr Difficulty | Roku BrightScript Difficulty | SVG + RoyaleJS Difficulty |
|--------------|----------------------|--------------|------------------------|-----------------------|--------------------------|------------------------|-----------------------------|-------------------------------|----------------------------|
| TV Game Show | Wheel of Fortune     | 1987         | ShareData Inc.         | ShareData Inc.        | Easy                     | Easy                   | Medium                      | Medium                        | Medium                     |
| TV Game Show | Jeopardy!            | 1987         | ShareData Inc.         | ShareData Inc.        | Easy                     | Easy                   | Medium                      | Medium                        | Medium                     |
| TV Game Show | Family Feud          | 1987         | ShareData Inc.         | ShareData Inc.        | Easy                     | Easy                   | Medium                      | Medium                        | Medium                     |
| TV Game Show | Blockbusters         | 1984         | Macsen Software        | Macsen Software       | Easy                     | Easy                   | Medium                      | Medium                        | Medium                     |
| TV Game Show | Catchphrase          | 1985         | Red Rat Software       | Red Rat Software      | Medium                   | Medium                 | Hard                        | Hard                          | Hard                       |
| TV Game Show | Countdown            | 1986         | TV Games Ltd.          | TV Games Ltd.         | Medium                   | Medium                 | Hard                        | Hard                          | Medium                     |
| TV Game Show | The Price Is Right   | 1987         | ShareData Inc.         | ShareData Inc.        | Medium                   | Medium                 | Hard                        | Hard                          | Medium                     |
| Board Game   | Monopoly             | 1985         | Leisure Genius         | Leisure Genius        | Medium                   | Medium                 | Hard                        | Hard                          | Medium                     |
| Board Game   | Clue (Cluedo)        | 1985         | Leisure Genius         | Leisure Genius        | Medium                   | Medium                 | Hard                        | Hard                          | Medium                     |
| Board Game   | Scrabble             | 1984         | Leisure Genius         | Leisure Genius        | Medium                   | Medium                 | Hard                        | Hard                          | Medium                     |
| Board Game   | Risk                 | 1985         | Leisure Genius         | Leisure Genius        | Hard                     | Hard                   | Very Hard                   | Very Hard                     | Hard                       |
| Board Game   | Battleship           | 1985         | Leisure Genius         | Leisure Genius        | Easy                     | Easy                   | Medium                      | Medium                        | Easy                       |
| Board Game   | Chessmaster 2000     | 1986         | The Software Toolworks | Mindscape             | Hard                     | Medium                 | Very Hard                   | Very Hard                     | Hard                       |
| Card Game    | Bridge 4             | 1984         | Artworx                | Artworx               | Hard                     | Hard                   | Very Hard                   | Very Hard                     | Hard                       |
| Card Game    | Gin Rummy            | 1984         | Artworx                | Artworx               | Medium                   | Medium                 | Hard                        | Hard                          | Medium                     |
| Card Game    | Poker                | 1984         | Artworx                | Artworx               | Medium                   | Medium                 | Hard                        | Hard                          | Medium                     |
| Card Game    | Blackjack            | 1984         | Artworx                | Artworx               | Easy                     | Easy                   | Medium                      | Medium                        | Easy                       |
| Card Game    | Solitaire            | 1984         | Artworx                | Artworx               | Medium                   | Medium                 | Hard                        | Hard                          | Medium                     |
| Puzzle       | Cross-Snake          | 2020s        | Indie / educational    | Open source / indie   | Easy                     | Easy                   | Medium                      | Medium                        | Easy                       |
| Puzzle       | Tetris               | 1988         | Mirrorsoft             | Mirrorsoft             | Easy                     | Easy                   | Medium                      | Medium                        | Easy                       |
| Puzzle       | Puyo Puyo            | 1991         | Compile                | Sega / Compile         | Medium                   | Hard                   | Very Hard                   | Hard                          | Medium                     |


## Backwards Compatible Hardware
```
+-------------------------------+--------------------------------------+---------------------------------------------+
| Console/System                | Compatible Systems                   | Converter Hardware / Model Notes           |
+-------------------------------+--------------------------------------+---------------------------------------------+
| Sega Genesis + 32X + CD       | Genesis, Sega CD, 32X, Master System | Power Base Converter (for Master System)   |
| PlayStation 3 (early models)  | PS3, PS2, PS1                         | CECHCxx, CECHAxx (with Emotion Engine)     |
| PlayStation 2                 | PS2, PS1                              | All models (PS1 via hardware)              |
| Nintendo 3DS (early models)   | 3DS, DS, GBA                          | GBA via Slot-2 (not on 2DS or later)       |
| Nintendo DS                   | DS, GBA                               | GBA via Slot-2 (not on DSi)                |
| Game Boy Advance              | GBA, Game Boy Color, Game Boy         | All models (native hardware support)       |
| Commodore Amiga 1200          | Amiga 500, 600, 1000                  | Kickstart ROMs, chipset-level compatibility|
| Commodore 128                 | C128, C64, CP/M                       | Native modes (C64 mode, Z80 processor)     |
| Atari 7800                    | Atari 7800, Atari 2600                | All models (native cartridge support)      |
| Neo Geo AES + MVS             | AES, MVS                              | Shared format (via pin adapter/mod)        |
+-------------------------------+--------------------------------------+---------------------------------------------+
```

## Neo Geo
* 3 Count Bout
* Burning Fight
* Waku Waku 7 - Rai Bakuoh
* ZinTrick
* ADK World
* Samurai Showdown RPG
* Crossed Swords II
* Riding Hero
* NeoGeo Cup '98: The Road To The Victory
* Tecmo World Soccer '96

## NGPC
* Ogre Battle Gaiden: Prince of Zenobia
* Neo Turf Masters
* Cool Boarders Pocket 

## GBA
* zero one
* Superman: Countdown to Apokolips
* Animaniacs: Lights, Camera, Action!
* Shining Soul II
* Chessmaster
* I Spy Challenger
* Ultimate Card Games
* Spy Hunter / Super Sprint 2-in-1
* Fire Emblem: The Binding Blade
* Kirby and the Amazing Mirror
* Hey Arnold: The Movie
* Pinball of the Dead
* Wing Commander Prophecy
* Max Payne
* Urbz: Sims in the City ( UPC: 0014633148565 )
* Desert Strike ( UPC: 0014633145403 )
* X-Men: The Official Game ( UPC: 047875814431 )
* Top Gun: Firestorm Advance ( UPC: 0091493543778 )
* Disney's Treasure Planet
* Worms World Party
* Final Fantasy IV
* Justice League Heroes: The Flash ( UPC: 788687400237 )
* Bruce Lee: Return of the Legend
* Jackie Chan Adventures ( UPC: 047875802773 )
* Super Dodge Ball Advance
* FirePro Wrestling
* The Spongebob Squarepants Movie ( UPC: 785138321639 )
* American Dragon: Jake Long ( UPC: 712725002558 )
* VeggieTales: LarryBoy and the Bad Apple
* Mortal Komat: Deadly Alliance
* Madagascar: Operation Penguin (https://www.gamefly.com/game/madagascar-operation-penguin/117335)
* Nicktoons: Battle for Volcano Island 
* TMNT
* Fantastic Four
* Mario Pinball Land
* Hudson Best Collection
* The Legend of Spyro: The Eternal Night
* Sega Arcade Gallery ( UPC: 785138321219 )
* Sonic Advance + Sonic Pinball Party Combo Pack ( UPC: 010086600339 )
* Capcom Classics Mini Mix ( UPC: 013388280308 )
* Spider-Man: Mysterio's Menace
* Spider-Man 3
* Zelda: A Link to the Past
* Scurge: Hive
* Juka and the Monophonic Menace

## GBC
* Wario Land 3
* Kirby's Pinball Land
* The Final Fantasy Legend
* Ninja Gaiden Shadow
* Zen: Intergalactic Ninja
* Joe and Mac
* Hyper Lode Runner
* Harry Potter and the Chamber of Secrets
* Star Trek: 25th Anniversary
* Cannon Fodder
* Woody Woodpecker
* Mega Man
* Lufia
* Donkey Kong Country
* Wolverine's Rage
* The Legend of Zelda: Link's Awakening DX
* Shantae

## NES
* Puyo Puyo
* Gun-Nac
* The Guardian Legend
* Prince of Persia
* Championship Rally
* Egypt
* Golgo 13: top secret episode
* Crystalis
* Astyanax
* Wario's Woods
* Wall Street Kid
* Itadaki Street
* Shadowgate
* The Mafat Conspiracy 
* Earthbound
* Snake Rattle and Roll
* Romance of the Three Kingdoms
* Spiritual Warfare
* Star Trek: 25th Anniversary
* Krusty's Fun House
* Bomberman II
* Adventures of Bayou Billy
* Little Nemo: The Dream Master
* Vice: Project Doom
* Adventures of Lolo
* Ducktales
* Darkwing Duck
* Chip and Dale Rescue Rangers
* Tecmo NBA Basketball
* Tecmo Super Bowl
* Tetris: The Soviet Mind Game

### Unlicensed
| Title             | Original Platform     | NES Demake Year | Developer / Region     | Notes |
|------------------|-----------------------|------------------|------------------------|-------|
| Aladdin           | SNES / Genesis        | ~1995            | Hummer Team (Taiwan)   | Simplified platformer; distributed via multicarts. |
| The Lion King     | SNES / Genesis        | ~1995            | Super Game (Russia)    | Unlicensed port with downgraded visuals and gameplay. |
| Mortal Kombat     | Arcade / Genesis      | ~1995            | Cony Soft (Taiwan)     | Bootleg fighter; crude animation and controls. |
| Street Fighter II | Arcade / SNES         | ~1995            | Yoko Soft (Taiwan)     | Unlicensed 1v1 fighter; heavily simplified. |
| Sonic the Hedgehog| Genesis               | ~1996            | Tengen / Unknown       | Pirate platformer; often mislabeled or bundled. |
| Jurassic Park     | SNES / Genesis        | ~1996            | Unknown (Russia/Taiwan)| Bootleg action game; minimal resemblance to original. |
| Toy Story         | SNES / Genesis        | ~1996            | Unknown (Russia)       | Unlicensed demake; rare multicart inclusion. |
| Pocahontas        | Genesis               | ~1996            | Unknown (Russia)       | Extremely rare; limited distribution. |


## Procedural Generation
* https://en.wikipedia.org/wiki/Little_Noah:_Scion_of_Paradise
* https://en.wikipedia.org/wiki/Pajama_Sam:_No_Need_to_Hide_When_It%27s_Dark_Outside
* https://en.wikipedia.org/wiki/The_Guided_Fate_Paradox
* https://en.wikipedia.org/wiki/Chronicles_of_Elyria
* https://en.wikipedia.org/wiki/Stranded_Deep
* https://en.wikipedia.org/wiki/Reassembly_(video_game)
* https://en.wikipedia.org/wiki/Scarab_of_Ra
* https://en.wikipedia.org/wiki/Stellaris_(video_game)
* https://en.wikipedia.org/wiki/Sir,_You_Are_Being_Hunted
* https://en.wikipedia.org/wiki/Virtual_Hydlide
* https://en.wikipedia.org/wiki/Wild_Bastards
* https://en.wikipedia.org/wiki/Where%27s_Waldo%3F_(video_game)
* Crystal Project
* Elona+
* Tales of Maj'Eyal
* Terranigma
## CONSOLES
PSP 1000: ( UPC: 711719850700 )
PSP 2000: ( UPC: 711719851004 )
PS3 12GB Super Slim: ( UPC: 711719992424 )
DS Phat: (UPC: 045496716141 )
DS Lite Onyx: ( UPC: 045496717742 )
DS Lite White: ( UPC: 045496717544 )
DS Lite Silver: ( UPC: 045496718466 )
DS Lite Cobalt: ( UPC: 045496718350 )
DS Lite Crimson: ( UPC: 045496718077 )
GBA Micro Silver: ( UPC: 045496716820 )
GBA Micro Onyx: ( UPC: 045496716790 )

## UK GAMES (check gamestation.co.uk)
http://www.datablitz.com.ph/catalog1/product_info.php?products_id=103205
http://www.gamerwiki.com/index.php/Virtua_Tennis_3_(PC)
http://www.mobygames.com/game/windows/virtua-tennis-3
http://www.amazon.co.uk/Virtua-Tennis-3-PC-DVD/dp/B0014FUJPQ/

## Homebrew Hardware

| Rank | Console        | Homebrew Hardware Highlights                                                                 | Popular Merchants of Custom Hardware |
|------|----------------|-----------------------------------------------------------------------------------------------|--------------------------------------|
| 1    | Sega Dreamcast | Optical drive emulators (GDEMU, USB-GDROM), SD card mods, VGA adapters, custom controllers.   | [GDEMU official](http://gdemu.net), [Terraonion](https://terraonion.com), [DreamMods](https://dreammods.net) |
| 2    | Nintendo Wii   | USB loaders, custom sensor bars, GameCube controller adapters, HDMI mods, portable Wii builds. | [RetroRGB](https://www.retrorgb.com), [Console5](https://console5.com), [ZedLabz](https://www.zedlabz.com) |
| 3    | PSP            | Custom batteries, Memory Stick adapters, replacement motherboards, portable mod kits.         | [Handheld Legend](https://handheldlegend.com), [Retro Modding](https://www.retromodding.com), [ZedLabz](https://www.zedlabz.com) |
| 4    | Nintendo DS    | Flash carts (R4, DSTwo), Wi-Fi adapters, custom shells, modded charging docks.                | [NDS-Card](https://www.nds-card.com), [Stone Age Gamer](https://stoneagegamer.com), [ZedLabz](https://www.zedlabz.com) |
| 5    | Original Xbox  | Modchips, upgraded hard drives, custom cooling, controller adapters, HDMI mods.               | [Chimeric Systems](https://chimericsystems.com), [Console5](https://console5.com), [ZedLabz](https://www.zedlabz.com) |
| 6    | PlayStation 2  | Network adapters, HDD mods, Free McBoot memory cards, controller converters.                  | [Modchip Central](https://www.modchipcentral.com), [Console5](https://console5.com), [Retro Modding](https://www.retromodding.com) |
| 7    | Game Boy Advance | Flash carts (EZ-Flash, EverDrive), backlight mods, rechargeable battery packs.               | [Krikzz](https://krikzz.com), [Stone Age Gamer](https://stoneagegamer.com), [Handheld Legend](https://handheldlegend.com) |

## Emulators
| Game Emulator Community Group     | Description                                                                                  | Activities                                               |
|-----------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------------|
| RetroArch Community (Australia)   | A community-driven initiative supporting the RetroArch multi-system emulator.                | Providing support, sharing resources, and developing emulator cores for RetroArch. |
| Emulation Development Group (Japan) | A grassroots group focused on developing and preserving game emulators for various systems.  | Developing emulators, sharing knowledge, and collaborating on emulation projects. |
| PCSX2 Enthusiasts (India)         | A community-based organization dedicated to supporting the PCSX2 PlayStation 2 emulator.     | Providing support, sharing resources, and collaborating on PCSX2 development. |
| Dolphin Emulator Community (Singapore) | A volunteer group that supports the Dolphin emulator for GameCube and Wii games.            | Providing support, sharing resources, and collaborating on Dolphin emulator development. |
| MAME Dev Community (South Africa) | A grassroots group focused on developing and preserving the MAME arcade emulator.            | Developing emulator cores, sharing knowledge, and collaborating on MAME projects. |
| Cemu Emulator Network (Malaysia)  | A community-driven project supporting the Cemu Wii U emulator.                              | Providing support, sharing resources, and collaborating on Cemu development. |
| DeSmuME Fans (New Zealand)        | A community-based group dedicated to supporting the DeSmuME Nintendo DS emulator.            | Providing support, sharing resources, and collaborating on DeSmuME development. |
| EmuDev Community (Indonesia)      | A grassroots initiative aimed at supporting and developing various game emulators.          | Providing support, sharing resources, and collaborating on emulator development projects. |

## MANUALS
* https://en-americas-support.nintendo.com/app/answers/detail/a_id/16881/~/downloadable-manuals
* https://www.playstation.com/en-us/support/hardware/play-video-music-discs-usb-drives/
* https://www.playstation.com/en-us/support/error-codes/ps4/
* https://www.playstation.com/en-us/support/hardware/update-playstation-system-software-safe-mode/
* https://www.amazon.com/gp/help/customer/display.html?nodeId=201357520
* http://www.replacementdocs.com
* http://gamescanner.org/

## Retro Sites
* https://segaretro.org/Main_Page
* https://www.racketboy.com


## KINDLE
Go to Wireless network page (where you tell it to connect and give a password). 
Scroll all the way down to the bottom of your surrounding wireless networks. 
At the bottom of the list option for "Advanced Settings". 
After entering the name of the network you want to join you can scroll down to make other settings 
by touching the box and sliding your finger up the screen. To enter a static IP address tap the 
"Static" button instead of the pre-selected "DHCP".

## FOOTBALL
http://www.footballdb.com/stats/index.html
http://www.pro32.ap.org

## MAME
https://wiki.gnome.org/Apps/GnomeVideoArcade


## RASPBERRY PI
http://www.raspberrypi.org/phpBB3/viewtopic.php?f=78&t=54357

## STORES
http://www.ebgames.com/Browse/search.aspx?Ns=p_Price%7c0&amp;N=138+211&amp;No=1116
http://www.dealdealdeal.com
http://www.gamerscartel.com/forums/index.php?t=i&amp;cat=3
http://www.dealmein.net/indexfull.cfm
http://www.dealrush.com/
http://underbid.com
http://store.purplus.net/
http://www.techforless.com
http://www.techbargains.com
http://www.computersystems2go.com/
http://www.softwareattic.com
http://www.gameattic.com
http://www.plug-n-play.net/
http://www.a2zdiscountsoftware.com
http://www.meijer.com
http://www.meritline.com
http://www.newegg.com
http://www.microcenter.com
http://www.monoprice.com
http://www.overstock.com
http://www.gamequestdirect.com
http://www.gameexpress.com
http://www.gamepawn.com
http://www.gametab.com
http://www.consolecity.com
http://www.toysrus.com
http://www.half.com
http://www.play-asia.com
https://www.gamestation.co.uk
http://www.pricescan.com
http://www.nulime.com
http://www.nextag.com

River City Ransom
squid 
donut
eel 
prawn 
cocoa
bagel
honey bun
rock candy
fudge bar

## Terms and Conditions
* https://www.gamestop.com/warranty-terms-of-condition.html
* https://www.gamestop.com/TermsConditions.html

## DBs
* https://toptierlist.net
* https://thegamesdb.net/

## Lists
* https://www.androidpolice.com/best-beat-em-up-games-android/
* https://en.softonic.com/top/beatem-up-games-for-android
* https://www.gaming.net/best-platforming-games-on-ios-android/

## Game Engine Docs
* https://defold.github.io
* https://github.com/id-Software/DOOM
* https://blog.robertelder.org/building-video-games-for-linux-terminal/
* https://en.wikipedia.org/wiki/Game_creation_system
* https://docs.unrealengine.com/4.27/en-US/AnimatingObjects/Paper2D/Sprites/Collision/
* https://tutorialedge.net/gamedev/aabb-collision-detection-tutorial/
* https://github.com/zfoley/AABB-Collision-Detection/tree/master/src
* https://github.com/snowkit/differ
* https://stackoverflow.com/questions/5550620/the-purpose-of-model-view-projection-matrix
* [OpenGL Programming Guide: The Official Guide to Learning OpenGL, Version 4.5 with SPIR-V: 978-0134495491](https://archive.org/details/openglprogrammin0000kess)

## Console SDK Docs

| Console              | Text Rendering Support | Character Placement      | Memory Access         | Dev Tooling            | Complexity Level | HDMI-Compatible SoC Exists? | Notable Emulators         | SDK Documentation Availability | Best SDK / Dev Docs Link |
|----------------------|------------------------|--------------------------|------------------------|------------------------|------------------|------------------------------|----------------------------|-------------------------------|---------------------------|
| C64                  | Full PETSCII support   | Direct screen RAM        | Easy (poke/peek)      | BASIC, 6502 ASM        | Low              | Yes (THEC64, MiSTer, FPGA)   | VICE, Hoxs64, Frodo        | High                          | [C64Studio](https://github.com/GeorgRottensteiner/C64Studio) |
| Apple II             | Full ASCII support     | Direct text screen       | Easy (screen memory)  | BASIC, 6502 ASM        | Low              | Yes (Apple II FPGA, MiSTer)  | AppleWin, LinApple         | High                          | [Apple II Docs Archive](https://8bitnews.io/article/apple-ii-documentation-project) |
| Apple Lisa           | Full bitmap/text modes | High-level APIs          | Easy (Lisa OS)        | Pascal, Lisa Toolkit   | Low              | Partial (LisaEm + HDMI SBC) | LisaEm                     | Medium                        | [Lisa 2.x Docs PDF](https://mirrors.apple2.org.za/ftp.apple.asimov.net/documentation/programming/6502assembly/LISA%202.x%20docs.pdf) |
| Atari 800            | Full ATASCII support   | Direct screen memory     | Easy (memory-mapped)  | BASIC, 6502 ASM        | Low              | Yes (MiSTer, Atari FPGA)     | Altirra, Atari800Win       | High                          | [Atari Dev Docs](https://docs.dev-docs.org/) |
| Commodore Amiga      | Full text/bitmap modes | Flexible placement       | Medium (bitplanes)    | C, AmigaBASIC, ASM     | Low–Medium       | Yes (MiSTer, A500 Mini)      | WinUAE, FS-UAE, Amiberry   | High                          | [AmigaOS SDK](https://www.amigaos.net/content/81/sdk) |
| Sega Saturn          | Full bitmap/text modes | Flexible placement       | Complex (dual CPU)    | C, assembly            | Low–Medium       | Yes (Fenrir, MODE, MiSTer)   | Mednafen, Yabause, Kronos  | Medium                        | [Saturn Dev Docs](https://segaretro.org/Saturn_official_documentation) |
| Sega Dreamcast       | Full text/bitmap modes | High-level APIs          | Easy (Windows CE, KOS)| C/C++                  | Low              | Yes (GDEMU + HDMI adapters)  | Redream, Flycast, Demul    | High                          | [DreamSDK](https://www.dreamsdk.org/) |
| Game Boy Advance     | Full bitmap/text modes | Manual font rendering    | Medium (VRAM mapped)  | C, devkitARM           | Medium           | Yes (MiSTer, FPGA cores)     | mGBA, VBA-M, NO$GBA        | High                          | [Butano + devkitARM](https://github.com/GValiente/butano) |
| Nintendo DS          | Full bitmap/text modes | Manual font rendering    | Medium (VRAM mapped)  | C/C++, devkitPro       | Medium           | Yes (MiSTer, FPGA cores)     | DeSmuME, melonDS           | High                          | [libnds Docs](https://libnds.devkitpro.org/) |
| Nintendo 3DS         | Full text APIs         | High-level APIs          | Easy (CTR SDK, C++)   | C/C++, devkitPro       | Low              | Yes (HDMI via modded units)  | Citra                      | High                          | [libctru Docs](https://github.com/devkitPro/libctru) |
| Sony PSP             | Full text APIs         | High-level APIs          | Easy (SDK, C++)       | C/C++, PSPSDK          | Low              | Yes (HDMI via PSP Go, emu)   | PPSSPP                     | High                          | [PSPSDK](https://github.com/pspdev/pspsdk) |
| Sony PS Vita         | Full text APIs         | High-level APIs          | Easy (SDK, C++)       | C/C++, VitaSDK         | Low              | Yes (HDMI via PSTV, emu)     | Vita3K                     | Medium–High                   | [VitaSDK Docs](https://docs.vitasdk.org/) |
| NeoGeo               | Full ASCII via tiles   | VRAM tilemap             | Medium (VRAM mapped)  | 68000 ASM              | Medium           | Yes (MiSTer, FPGA cores)     | MAME, FinalBurn Neo        | Medium                        | [NeoGeo DevKit](https://github.com/dciabrin/ngdevkit) |

## Open Source Desktop Games
| Platform          | Game                               | Description                                                                 | GitHub URL                                            |
|-------------------|------------------------------------|-----------------------------------------------------------------------------|-------------------------------------------------------|
| **ActionScript**  | Tetris                             | A classic Tetris clone made using ActionScript.                             | [Tetris](https://github.com/kimvogee/actionscript-tetris) |
| **ActionScript**  | Sudoku                             | A Sudoku puzzle game developed using ActionScript.                          | [Sudoku](https://github.com/seanedery/sudoku)       |
| **MIT Scratch**   | Pinball                            | Various pinball games created and remixed by the Scratch community.         | [Pinball](https://scratch.mit.edu/projects/269021239/)         |
| **MIT Scratch**   | Chess                              | A simple chess game created using Scratch.                                  | [Chess](https://scratch.mit.edu/projects/276466487/)             |
| **Roku Scene Graph** | Bingo                       | A Bingo game with some animation, developed using Roku Scene Graph.         | [Bingo](https://github.com/JMishou/bingo-roku) |
| **Roku BrightScript** | Tic-Tac-Toe                    | A classic Tic-Tac-Toe game developed using BrightScript.                    | [Tic-Tac-Toe](https://github.com/llamasoft/brs-tic-tac-toe) |
| **Roku BrightScript** | Checkers                      | A simple Checkers game created using BrightScript.                          | [Checkers](https://github.com/breezekeith/checkers-roku)       |
| **Roblox**        | Roblox Uno                         | A Roblox version of the classic card game Uno.                              | [Roblox Uno](https://www.roblox.com/games/6499653080/Uno)      |
| **Roblox**        | Board Game Simulator               | A Roblox game that simulates various popular board games.                   | [Board Game Simulator](https://www.roblox.com/games/2958714935/Board-Game-Simulator)   |

## Barter
* https://barter.vg/
* https://www.nintendolife.com/news/2022/01/video-game-swap-shop-thats-saving-people-thousands-reaches-business-award-finals
* https://archive.nytimes.com/www.nytimes.com/library/tech/00/03/circuits/articles/02swap.html

## Github Projects
```
  - title: Simple Equation Solver
    description: >
      A project demonstrating how to create a program that solves simple algebraic equations.
      Teaches basic algebra principles such as solving for x in equations like ax + b = 0.
    url: https://makecode.com/Simple-Equation-Solver

  - title: Graphing Linear Equations
    description: >
      An example involving plotting linear equations on a coordinate grid.
      Helps students understand the relationship between algebraic equations and their graphical representations.
    url: https://makecode.com/Graphing-Linear-Equations

  - title: Quadratic Equation Solver
    description: >
      A project showing how to create a program that solves quadratic equations using the quadratic formula (ax^2 + bx + c = 0).
      Helps students practice solving and understanding quadratic equations.
    url: https://makecode.com/Quadratic-Equation-Solver

  - title: Algebraic Expressions
    description: >
      An activity covering the basics of algebraic expressions, including how to evaluate expressions with multiple variables and operations.
    url: https://makecode.com/Algebraic-Expressions

  - title: Order of Operations (PEMDAS)
    description: >
      An example explaining the order of operations in algebra, ensuring students understand the importance of parentheses, exponents, multiplication, division, addition, and subtraction.
    url: https://makecode.com/Order-of-Operations-PEMDAS
```

## Discord
```
platforms:
  XboxOne:
    - functionality: Native Voice Chat Integration
      description: Use Discord voice chat directly from the Xbox console.
    - functionality: Game Activity Sharing
      description: Display current game activity on your Discord profile.
    - functionality: Joining Voice Channels
      description: Join Discord voice channels directly from your Xbox console.
    - functionality: Profile Sharing
      description: Share your Xbox profile on Discord to connect with friends and communities.
  PS4:
    - functionality: Third-Party Apps (e.g., Discord-R, PS4 Discord.app)
      description: Use third-party apps to connect PS4 to Discord.
    - functionality: Game Activity Display
      description: Show current game activity on your Discord profile.
    - functionality: Voice Chat through Third-Party Apps
      description: Utilize Discord voice chat through third-party apps.
    - functionality: Profile Sharing
      description: Share your PlayStation Network Online ID on Discord.
  SteamDeck:
    - functionality: Desktop Mode Installation via Software Center
      description: Install Discord in Desktop Mode via the Software Center.
    - functionality: Game Mode Integration (add Discord as a non-Steam game)
      description: Add Discord as a non-Steam game for access in Game Mode.
    - functionality: Voice and Text Chat
      description: Use Discord for voice and text chat while gaming.
    - functionality: Customizable Controls
      description: Customize controller settings for Discord within Steam Deck.
```

### ASCII Games
| **Title**                         | **Release Year** | **Description**                                                                                                                                                                                         | **Reference URL**                                                                                                                                           |
|-----------------------------------|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Rogue**                         | 1980           | The seminal dungeon-crawling game that popularized using ASCII characters as interactive sprites. Its design laid the groundwork for the roguelike genre.                                             | [Rogue (video game)](https://en.wikipedia.org/wiki/Rogue_(video_game))                                                                                      |
| **NetHack**                       | 1987           | An evolution of Rogue, NetHack features a detailed dungeon world rendered entirely in ASCII, with interactive elements shaping its rich, emergent gameplay.                                             | [NetHack](https://en.wikipedia.org/wiki/NetHack)                                                                                                             |
| **Angband**                       | 1990           | A classic roguelike that builds on its predecessors, Angband uses ASCII art for dungeon exploration and character representation, offering a deep interactive experience.                          | [Angband](https://en.wikipedia.org/wiki/Angband)                                                                                                             |
| **ADOM (Ancient Domains of Mystery)** | 1994        | A narrative-rich roguelike RPG, ADOM combines story-driven gameplay with classic ASCII visuals to create immersive, interactive sprite representations of characters and environments.          | [Ancient Domains of Mystery](https://en.wikipedia.org/wiki/Ancient_Domains_of_Mystery)                                                                       |
| **Dungeon Crawl Stone Soup**      | 2006           | A modern roguelike celebrated for its procedural dungeon generation and balanced gameplay, rendered through a refined use of interactive ASCII art sprites.                                            | [Dungeon Crawl Stone Soup](https://en.wikipedia.org/wiki/Dungeon_Crawl_Stone_Soup)                                                                           |
| **Dwarf Fortress (Classic Mode)** | 2006           | Though primarily a simulation/management game, Dwarf Fortress’s classic mode employs interactive ASCII art to represent its expansive, dynamically evolving world.                                  | [Dwarf Fortress](https://en.wikipedia.org/wiki/Dwarf_Fortress)                                                                                               |
| **Brogue**                        | 2009           | Known for its fluid animation and enhanced aesthetics, Brogue refines traditional ASCII visuals into an engaging and visually striking roguelike experience.                                       | [Brogue](http://www.handdrawngames.com/brogue/)                                                                                                              |
| **Cataclysm: Dark Days Ahead**    | 2013           | A post-apocalyptic roguelike survival game that utilizes interactive ASCII art to depict a gritty, dynamically changing world, blending strategic gameplay with retro visuals.                     | [Cataclysm: Dark Days Ahead](https://cataclysmdda.org/)                                                                                                      |
| **Cogmind**                       | 2017           | A modern sci-fi roguelike that leverages interactive ASCII sprites alongside layered gameplay mechanics, offering players a unique blend of nostalgia and innovation.                           | [Cogmind](https://www.cogmind.com/)                                                                                                                          |

## MineCraft
| Platform         | Edition Used           | Language(s) Used             | Notes                                                                 |
|------------------|------------------------|-------------------------------|-----------------------------------------------------------------------|
| Windows          | Java & Bedrock         | Java (Java Edition), C++ (Bedrock) | Dual support; Java for modding, Bedrock for cross-play               |
| Linux            | Java Edition           | Java                          | Bedrock unofficial via sandbox; Java runs natively                   |
| macOS            | Java Edition           | Java                          | Full Java support; modding and server-friendly                       |
| iOS              | Bedrock Edition        | C++ with Objective-C bridge   | Native integration via platform-specific code                        |
| Android          | Bedrock Edition        | C++ with Java bridge          | Uses C++ core with Android-specific Java wrappers                    |
| PlayStation 3    | Legacy Console Edition | C++                           | No longer updated; predates Bedrock unification                      |
| PlayStation 4    | Bedrock Edition        | C++                           | Migrated from Legacy to Bedrock; supports cross-play                 |
| PlayStation 5    | Bedrock Edition        | C++                           | Runs PS4 Bedrock version via compatibility layer                     |
| Xbox 360         | Legacy Console Edition | C++                           | No longer updated; predates Bedrock unification                      |
| Xbox One         | Bedrock Edition        | C++                           | Migrated from Legacy to Bedrock; supports cross-play                 |
| Nintendo Switch  | Bedrock Edition        | C++                           | Legacy Switch Edition discontinued; Bedrock is current               |
| **Steam Deck**   | Java & Bedrock (via Linux) | Java (Java Edition), C++ (Bedrock) | Runs Linux; supports both editions depending on install method       |


## Gamification
| Company         | Referral Reward        | Trigger Action                          | Launch Year | Link                                      |
|----------------|------------------------|------------------------------------------|-------------|-------------------------------------------|
| [Shopkick](https://www.shopkick.com)     | $2–$5 per referral     | Friend scans or buys a physical product     | 2009        | https://www.shopkick.com                  |
| [Drop](https://www.joindrop.com)         | $5–$10 per referral    | Friend links card and makes a retail purchase | 2015        | https://www.joindrop.com                  |
| [Receipt Hog](https://www.receipthog.com)| ~$1–$3 per referral    | Friend uploads receipt from physical purchase | 2011        | https://www.receipthog.com                |

## Split-Screen Co-operative
| Year | Title | Platform(s) | Notes |
|------|-------|-------------|-------|
| 1984 | Pitstop II | Commodore 64 | Split-screen racing with cooperative pit/strategy elements |
| 1984 | Spy vs. Spy | Commodore 64 | Split-screen competitive with hybrid cooperative puzzle modes |
| 1986 | Spy vs. Spy | NES | Port retaining split-screen format and hybrid co-op possibilities |
| 1986 | Spy vs. Spy | Sega Master System | Port matching split-screen mechanics of other 8-bit systems |
| 1989 | Moto Roader | TurboGrafx-16 | Split-screen futuristic racing with simultaneous play |
| 1991 | ToeJam & Earl | Sega Genesis / Mega Drive | True split-screen cooperative exploration in two-player mode |
| 1991 | Commander Keen mods / community tools | MS-DOS | Community mods/hacks enabled dual-instance or split approaches; verify per build |
| 1993 | General Chaos | Sega Genesis / Mega Drive | Tactical split-screen combat offering cooperative modes |
| 1994 | Super Bomberman 2 (Battle Mode) | SNES | Split-screen battle arenas; limited cooperative scenarios |
| 1996 | Moto Racer (PC ports) | Windows 95 / 98 | Some PC ports include split-screen racing modes; verify exact build |
| 1997 | Quake II (mods) | Windows 95 / 98 / XP | Split-screen/local dual-instance possible via community mods; not universal in retail builds |
| 1997 | Moto Racer series (PC) | Windows 95 / 98 | PC ports and spiritual successors with split modes; build-dependent |
| 1999 | Power Stone 2 | Sega Dreamcast | Arena action with team-based split-screen cooperative modes |
| 1999 | Carmageddon TDR 2000 variants | Windows 98 / XP | Some builds/mods enabled split/multi-view; verify per build |
| 2000 | Gauntlet Legends | Dreamcast / arcade ports | Split-screen dungeon crawl co-op where supported |
| 2001 | Serious Sam: The First Encounter (certain ports) | Windows 98 / XP | Local multi-view implementations in specific releases or patches |
| 2004 | LEGO Star Wars: The Video Game | Windows XP | Native split-screen co-op campaign support on PC build |
| 2005 | Battlefield 2 (community tools) | Windows XP | Primarily online; community tools enabled local split setups in some cases |
| 2007 | Rock Band / Guitar Hero (PC ports) | Windows XP / 7 | Split-screen band play in PC ports; instrument-based cooperative gameplay |
| 2009 | Borderlands (wrappers/mods) | Windows XP / 7 | Console-style split enabled via wrappers/community methods; verify per release |
| 2011 | Trine 2 | Windows 7 / 8 / 10 | Local co-op with configurable split options on some builds/resolutions |
| 2013 | TowerFall Ascension | Windows 7 / 8 / 10 | Local competitive/co-op with split options in some builds |
| 2015 | Lovers in a Dangerous Spacetime | Windows 7 / 8 / 10 | Native local split-screen two-player co-op on PC |
| 2015 | Broforce | Windows 7 / 8 / 10 | Local co-op; split/shared behavior can depend on resolution/settings |
| 2016 | Overcooked (series) | Windows 7 / 8 / 10 | Local co-op party play; split/shared view varies by build |
| 2016 | Enter the Gungeon | Windows 7 / 8 / 10 | Shared-screen by default; split-screen possible via community tools or specific builds |
| 2017 | A Hat in Time | Windows 7 / 8 / 10 | Local co-op modes with split options in specific releases or community builds |
| 2018 | Selected itch.io split-screen indie titles | Windows 7 / 8 / 10 | Dozens of small indie projects explicitly tagged split-screen; verify per project |


## Movie-Based Games Catalog

### Commodore 64
| Title | Film |
|---|---|
| Ghostbusters | Ghostbusters |
| Dick Tracy | Dick Tracy |
| Alien 3 / Alien (various C64 releases) | Alien / Alien 3 |
| Robocop | Robocop |
| Rambo: First Blood Part II | Rambo: First Blood Part II |
| The Untouchables | The Untouchables |
| Jaws | Jaws |
| The Goonies | The Goonies |
| Batman | Batman |
| Gremlins: The Adventure Game / Gremlins | Gremlins |
| Licence to Kill | James Bond: Licence to Kill |
| Hunt for Red October | The Hunt for Red October

### Apple II
| Title | Film |
|---|---|
| Raiders of the Lost Ark (text/adventure / early adaptations) | Raiders of the Lost Ark |
| The Untouchables (computer tie‑ins) | The Untouchables |
| King Kong (early adaptations) | King Kong |

### Amiga
| Title | Film |
|---|---|
| Alien³ / Alien (Amiga ports) | Alien / Alien 3 |
| Robocop (Amiga port) | Robocop |
| Batman: The Movie / Batman (Amiga ports) | Batman |
| Jurassic Park (Amiga ports / tie‑ins) | Jurassic Park |
| The Addams Family (Amiga / Ocean versions) | The Addams Family |
| Gremlins (Amiga versions) | Gremlins |
| The Untouchables (Amiga port) | The Untouchables |
| Total Recall (Amiga ports) | Total Recall |
| Cliffhanger (Amiga port) | Cliffhanger |

### Final Fantasy titles featuring the Chemist job — comprehensive curated table

| Title | Initial operating system released on | Release date(s) | MB/GB | Soundtrack (primary composer) | Other systems released for | Other games using the same main characters | Secret boss |
|---|---|---:|---:|---|---|---|---|
| Final Fantasy V | Super Famicom (SNES) | 1992 (JP); 1993 (NA as part of later ports) | varies by release (original SNES cartridge; later GBA/PSP/PC ports sizes differ) | Nobuo Uematsu | PlayStation, Game Boy Advance, PlayStation Portable, PC, mobile | Characters largely unique to FFV; some characters appear in crossovers (Dissidia series cameo appearances) | Exdeath (final boss); optional superbosses in certain ports (e.g., Omega/Famfrit variants) |
| Final Fantasy Tactics | PlayStation (PS1) | 1997 (JP); 1998 (NA/EU) | varies by release (PS1 disc; later PSP re-release sizes differ) | Hitoshi Sakimoto (score commonly credited to him and collaborators for soundtrack arrangement) | PlayStation Portable (as War of the Lions), iOS/Android (fan/ported versions) | Shares some character name reuses across FFT-related titles; main cast unique to FFT | Zalera / Zodiana (superbosses vary by version); various hidden bosses in War of the Lions |
| Final Fantasy: The 4 Heroes of Light | Nintendo DS | 2009 (JP); 2010 (NA/EU) | ~64 MB (DS cartridge size varies by region/edition) | Naoshi Mizuta | Nintendo DS only (original release) | Characters are mostly original to this title; connections to later job-based titles are thematic rather than character-shared | Optional superbosses (Dragon / postgame bosses specific to the DS release) |
| Dissidia Final Fantasy | PlayStation Portable | 2008 (JP); 2009 (NA/EU) | PSP UMD/ ~1.5–2 GB depending on install (PSP UMD physical size; full installs vary) | Takeharu Ishimoto (primary composer for Dissidia series arrangements) | Arcade/PSP (Dissidia NT on PS4 is separate) | Brings together protagonists/antagonists from many FF games (e.g., Bartz, Cloud, Terra) | Secret/hidden battles vary by game mode; Chaos/ExDeath/ultimate bosses as event-based encounters |
| Dissidia 012 Final Fantasy | PlayStation Portable | 2011 (JP); 2011 (NA/EU) | PSP UMD / install sizes vary by region | Takeharu Ishimoto | PSP; related arcade concepts later influenced Dissidia NT (PS4) | Extensive crossover cast from multiple numbered FF titles (shared main characters across series entries via cameo/fighting roster) | Secret bosses and EX stages with enhanced enemy encounters; specific secret boss entries differ by release |
| Pictlogica Final Fantasy | iOS / Android (mobile) | 2012 (JP); international rollouts varied | MB varies by mobile platform and assets | Various (arranged versions of FF themes; production by Square Enix music teams) | Mobile (iOS/Android), some regional releases | Uses main characters and heroes from multiple Final Fantasy entries as playable units | Mobile game event bosses and rare summons acted as secret/limited bosses |
| Final Fantasy Artniks | iOS / Android (mobile; Japan) | 2012 (JP; social/mobile card game) | MB varies by mobile platform and assets | Arranged FF themes (various composers credited per assets) | Mobile (Japanese market; limited availability) | Cross-franchise characters (cards featuring FF protagonists across numbered titles) | Event/secret bosses depended on limited-time events |
| (Various spin-offs / mobile titles where "Chemist" or Salve-maker mechanics appear) | Varies (mobile, handheld, console) | Varies by title and region | Varies | Varies | Varies | Often reuse main characters from numbered entries in gacha/crossover roles | Varies by title; typically event or postgame superbosses |

## Game Evolution
### Parallels: Final Fantasy V + Morrowind  vs  Final Fantasy VI + Skyrim

| Pair | **Shared strengths** | **Shared weaknesses** | **Quality‑of‑life additions** | **Obscure features lost ** |
|---|---|---|---|---|
| FFV (1992) + Morrowind (2002) | - Deep, highly moddable/customizable core systems (job system in FFV; open skill/attribute build freedom in Morrowind). - Strong systems-driven play that rewards experimentation and emergent combos. - High replay value through build variety and non‑linear options. | - Sparse handholding; steep learning curves for newcomers. - Rough UI and inventory management by modern standards. - Balance quirks that allow game‑breaking builds or trivialization. | - Autosave/checkpoint systems and more forgiving save ergonomics. - In‑game quest markers/minimaps and journal searchability. - Streamlined inventory stack/weight indicators and clearer tooltips. - Built‑in accessibility options (adjustable FOV, key remapping, UI scaling). | - Granular, rulesy JRPG mechanics exposed to the player (explicit job ability fusion and minute job‑slot tinkering) that encouraged manual optimization. - Turn‑based menu micro‑management rituals (e.g., explicit ability slot juggling between fights) preserved as visible player actions. - Certain hidden deterministic RNG exploits and sequence hacks relied on strict old timing/step mechanics. |
| FFVI (1994) + Skyrim (2011) | - Strong narrative and memorable set‑piece characters (FFVI’s ensemble cast; Skyrim’s emergent NPC stories via radiant system). - Balanced mix of scripted storytelling with open exploration and memorable set pieces. - High production values for their release eras (music, art direction, memorable villains/antagonists). | - Some pacing and structural incoherence when blending large casts / open systems with plot beats. - Occasional mechanical bloat: many subsystems with shallow marginal returns. - Postgame/endgame content sometimes underdeveloped or tacked on. | - Contextual HUD, quest tracking, and waypoint navigation integrated into the world UI. - Smooth transition from exploration to combat with dynamic camera and input mapping. - Patchable, iterative post‑release fixes and official DLC pipeline improving UX over time. - Robust mod support ecosystems and easy user installers (especially for Skyrim). | - Old‑school scripted, deterministic puzzles and setpiece constraints that forced specific party/AI configurations (e.g., certain FFVI optional encounters requiring precise party setups). - Explicit job/class restrictions and precise menu‑timing tricks that mattered to skilled players but were invisible to casuals. - Some small, quirky battle/TB mechanics (e.g., precise espers/skill inheritance interactions or sequence‑dependent event flags) that were preserved in original cartridges but lost in later open‑world parity. |

## Best Ending
### SPORTS
Tecmo Super Bowl

### RPG
Crystalis

FFVI

FFX

### RACING
Test Drive 2

### OTHER

Metal Gear Solid 3: Snake Eater

## Minimalist Spam Tactics
### Minimalist Sifu Strategy

A stripped-down martial approach to *Sifu* using only **dodge**, **light attack**, and **focus attack**.  
This guide emphasizes rhythm, precision, and simplicity — turning combat into a three-move kata.

---

### Core Loop

1. **Dodge** incoming strike or projectile.  
2. **Light attack** immediately to punish recovery frames.  
3. **Focus attack** to disable or knock down priority targets.  
4. Repeat until stamina breaks or health drops.

---

### General Strategy

- **Dodge rhythm**: Constantly reposition, treat dodging as your block.  
- **Light attack chains**: Fast flurries to chip away and maintain pressure.  
- **Focus attack precision**: Save for disruption or finishing moves.

---

### Boss Playbook

#### Fajar (The Botanist)
- Dodge diagonally to avoid lunges.  
- Light attack after heavy swings.  
- Focus sweep to break rhythm.

#### Sean (The Fighter)
- Dodge laterally to avoid staff arcs.  
- Light attack after overhead strikes.  
- Focus eye poke to disrupt stance.

#### Kuroki (The Artist)
- Dodge forward through projectiles.  
- Light attack after missed spins.  
- Focus sweep to force melee.

#### Jinfeng (The CEO)
- Dodge inward against whip arcs.  
- Light attack during recovery.  
- Focus eye poke to disable ranged control.

#### Yang (The Leader)
- Dodge his counters, bait overcommitment.  
- Light attack in short bursts.  
- Focus sweep to reset tempo.

---

#### Ranged Bosses

- **Close the gap** with diagonal dodges.  
- **Punish reload/recovery** with light attacks.  
- **Disrupt stance** with focus attacks.  
- **Stay close** — proximity neutralizes ranged advantage.

---

### Key Insight

This strategy reduces *Sifu* to a **three-move kata**:  
**Dodge → Light Attack → Focus Attack → Repeat**.  
Distance is danger, proximity is safety.

### Sifu vs Path of Neo
| Button        | Sifu                                | The Matrix: Path of Neo             | Differences (Acronyms) |
|---------------|-------------------------------------|-------------------------------------|------------------------|
| Square        | Light Attack                        | Punch / Light Strike                | SCC (Same Core Combat) |
| Triangle      | Heavy Attack                        | Kick / Heavy Strike                 | DUS (Different Use of Strength) |
| Circle        | Pick Up Weapon / Attack Downed Opponent | Grab / Context Action           | WVC (Weapon vs Context) |
| Cross (X)     | Interact / Vault / Climb            | Jump / Interact                     | TVJ (Traversal vs Jump) |
| L1            | Deflect / Parry (timed)             | Block / Guard                       | PBG (Precise vs Broad Guard) |
| L2            | Focus (hold)                        | Bullet‑Time / Focus                 | PBC (Precision vs Bullet‑Time Cinematic) |
| R1            | (varies, often unused in default)   | Special Move Trigger                | UST (Unused vs Special Trigger) |
| R2            | Dodge / Dash                        | Run / Dodge                         | DDS (Dodge vs Dodge+Sprint) |
| D‑Pad         | Dialogue Options / Photomode        | Weapon Select / Camera Control      | UWC (Utility vs Weapon/Camera) |
| Left Stick    | Movement                            | Movement                            | NCD (No Core Difference) |
| Right Stick   | Camera                              | Camera / Lock‑On                    | FCL (Free vs Cinematic Lock‑On) |
| Options       | Pause / Menu                        | Pause / Menu                        | NCD (No Core Difference) |

## N-Puzzle/Sliding Puzzle
https://www.pinterest.com/search/pins/?q=15puzzle

This is the family of puzzles where:

* You cut a single image into N tiles.

* Remove one tile to create an empty space.

* Slide tiles around until the image is restored.

* This is the canonical strict‑grid sliding image reconstruction game.

* Each tile is a literal piece of the picture.

* Tiles can be drawn as background blocks or playfield graphics.

* Sliding can be instantaneous tile‑swaps in memory.

* Even a 40×40 image cut into 16 tiles still works.

* The logic is the same whether it’s plastic tiles or pixels.

* Only one tile moves at a time, and only into the empty space.

### Others
* Maze Craze (Atari)
* Slot Machine (Atari)
* Video Checkers (Atari)
* Sonar Search (Fairchild Channel F)
* Hangman (Fairchild Channel F)
* Casino Poker (Fairchild Channel F)
* Alien Invasion (Fairchild Channel F)
* Cars - Spot the Difference (Adobe Flash)
* Escape from the Mindmaster (Colecovision)
* The Impossible Quiz (Splapp‑Me‑Do)
* Baseball (Tiger Electronics)

## Tiger Electronics
```
          +-----------------------------+
          |       GAME LOOP START       |
          +-----------------------------+
                       |
                       v
        [01] READ BUTTON (≈ 4 ops)
        ; reads the single input and normalizes it
        ; cost reflects debounce + state latch
                       |
                       v
        [02] UPDATE PLAYER LANE (≈ 6 ops)
        ; cycles L→M→R→L with a delayed hop animation
        ; includes lane index increment + wraparound
                       |
                       v
        [03] MOVE HAZARD ONE STEP (≈ 5 ops)
        ; shifts the active hazard one row closer
        ; constant-speed slide, no acceleration logic
                       |
                       v
        [04] DRAW LCD SEGMENTS (≈ 7 ops)
        ; updates player + hazard segments
        ; includes clearing previous frame + lighting new ones
                       |
                       v
        [05] CHECK COLLISION (≈ 3 ops)
        ; compares player lane vs hazard lane at final row
        ; late hops fail because hop delay > hazard arrival window
                       |
                       v
        [06] BRANCH: COLLISION? (≈ 2 ops)
        ; simple conditional jump based on comparison flag
                 /             \
                v               v
        +---------------+   +----------------+
        |  GAME OVER    |   |   LOOP AGAIN   |
        |  (≈ 10 ops)   |   |   (≈ 1 op)     |
        ; plays beep    |   ; unconditional jump to start
        ; flashes LCD   |   ; Tiger loops are tight
        ; resets state  |
        +---------------+   +----------------+
```

## Orphan Voyagers
### Premise
A drifting vessel lands on a Torres Strait island in the year 1400.  
You control a single child (1×1 pixel) in 1K who must explore all screens before sunset.

#### Screens
* Beach
* Forest
* Village
* Reef
* Vessel
* Hilltop
* Final Screen

##### Player
* 1×1 pixel square
* Move with joystick
* Button interacts with characters or the vessel

###### NPCs
* Elder (triangle)
* Islanders (simple geometric shapes)

###### Dialogue
* Elder: "Child of the drifting wood, the sea carried you here for a reason."
* Islander: "Your vessel sleeps on our sand, but its story is not finished."
* Elder: "Walk the island before the sun leaves the sky. Only then will the path open."
* Islander: "You move like one who has crossed many waters, though you remember none."
* Elder: "If the day closes on you, the tide will return what it brought."
* Vessel (memory flash): "The waves remember your name even when you do not."

###### Timer
* Four-step sunset bar at top of screen

###### Rules
* Explore all screens before sunset
* Touching the Vessel triggers a memory flash

####### Endings
* If all screens are explored before sunset → you depart in the vessel
* If sunset arrives first → the day resets and you begin again

## Work Game
* Don't forget to press the mute button
* Don't forget to rename things you copy and paste
* Don't forget to cite URLs for best practices
* Don't forget to describe the why's and why not's
* Don't forget to give examples
* Don't forget to have a sense of humor
* Don't forget to have fun

## Orphans and Widows Game

### What kind of Roku game can this become
* A turn-based strategy and resource management game.
* A text-driven community simulation using region and category structures.

### Why is this archive a good fit for Roku
* Roku supports menu-driven, low-animation games.
* The archive is deterministic and category-based.

### What would the core gameplay loop look like
* Choose a region.
* Allocate resources to vulnerable groups.
* Resolve seasonal events and maintain stability.

### How would the Roku remote be used
* Up and Down navigate categories.
* Left and Right adjust allocations.
* OK confirms actions.
* Back cancels or undoes.

### What would the graphics look like
* Static backgrounds.
* Simple icons.
* Text overlays.
* Minimal animation.

### Do I need complex art
* No.
* Text and icons are sufficient.

### How would regions differ in gameplay
* Different starting resources.
* Different environmental constraints.
* Different seasonal risks.

### What engine or framework would be used
* BrightScript.
* SceneGraph.

### How would the archive map to code
* Region definitions become data tables.
* Categories become behavior modules.
* Similarity labels become difficulty modifiers.

### Could this be expanded into a larger game
* Yes.
* Random events, technology trees, rituals, and trade routes can be added.

### Is this feasible for a one-person studio
* Yes.
* Low art requirements.
* Deterministic systems.
* Simple UI.

### Core Actions

#### Directional Input as Strategic Choice
* Up and Down select a vulnerable group.
* Left and Right adjust resource allocations.
* OK confirms the decision.

#### OK Button as Commitment
* Confirms seasonal actions.
* Resolves crises.
* Advances the cycle.

#### Back Button as Undo or Retreat
* Undoes the last allocation.
* Exits a menu.
* Cancels an action.

#### Play/Pause as Time Control
* Pause reviews the region’s status.
* Play advances time.

### Winnable Conditions
* Keep all vulnerable groups above a survival threshold.
* Maintain social harmony for a set number of seasons.
* Keep regional stability above zero.
* Unlock all regions.
* Survive a sequence of extreme events.

## .plan
```
.plan

SECTION: OVERVIEW
----------------------------------------------------------------------

This .plan lists games with full developer‑diary‑style documentation.

----------------------------------------------------------------------

SECTION: CONTENTS
----------------------------------------------------------------------

[DOOM](ca://s?q=Tell_me_more_about_Doom_dev_diaries)
[Gamebook](ca://s?q=Tell_me_more_about_Gamebook)
[MirrorCore](ca://s?q=Explain_MirrorCore_devlog)
[Project Plateau](ca://s?q=Explain_Project_Plateau_devlog)
[Aftertrace](ca://s?q=Explain_Aftertrace_design_docs)
[Why Developer Diaries Matter](ca://s?q=Explain_why_dev_diaries_matter)
[Contributing](ca://s?q=How_can_I_contribute_to_this_list)

----------------------------------------------------------------------

SECTION: DOOM
----------------------------------------------------------------------

Doom maintains one of the most complete historical developer diaries.
It includes daily notes, engine design logs, level journals, toolchain
evolution, planning artifacts, and post‑release maintenance records.
This documentation culture set the precedent for transparent game
development.

----------------------------------------------------------------------

SECTION: GAMEBOOK
----------------------------------------------------------------------

Gamebook is a unified game design document convention used across
multiple GitHub projects. It provides developer‑view and player‑view
documentation, chronological design logs, planning artifacts, and
versioned design decisions. It is a framework for developer diaries.

----------------------------------------------------------------------

SECTION: MIRRORCORE
----------------------------------------------------------------------

MirrorCore is a game engine project with a complete chronological
devlog. It documents architecture decisions, UI evolution, module
creation, bug‑fix journals, and version‑to‑version reasoning. It is a
modern equivalent to Doom‑style documentation.

----------------------------------------------------------------------

SECTION: PROJECT PLATEAU
----------------------------------------------------------------------

Project Plateau is a 3D exploration game adaptation of The Lost World.
It maintains planning ownership logs, adaptation constraints, runtime
selection reasoning, provenance documentation, release evidence, and a
full devlog directory from concept to release.

----------------------------------------------------------------------

SECTION: AFTERTRACE
----------------------------------------------------------------------

Aftertrace is a 2D puzzle‑platformer with a complete design document,
weekly development schedule, version history, session‑based devlogs,
architecture notes, and gameplay evolution logs. It is one of the most
thorough modern GitHub game devlogs.

----------------------------------------------------------------------

SECTION: WHY DEVELOPER DIARIES MATTER
----------------------------------------------------------------------

Developer diaries provide transparency, historical context, design
reasoning, architecture evolution, long‑term maintainability, and a
record of decisions, cuts, and changes. They are essential for
preservation, education, and future developers.

----------------------------------------------------------------------

SECTION: CONTRIBUTING
----------------------------------------------------------------------

Games may be added if they include chronological devlogs, design
documents tied to shipped builds, planning artifacts, commit‑based
journals, and architecture notes.

----------------------------------------------------------------------

SECTION: LICENSE
----------------------------------------------------------------------

Public domain. Use freely.

----------------------------------------------------------------------

.end
```

## FFBall Leagues

```
.plan
version: 1.0
title: Free Best-Ball Platforms and MFL Offseason Capabilities
author: ettaews
updated: 2026-09-09

section: platforms.free_best_ball
  item: sleeper
    max_teams: 32
    max_roster_size: 40
    max_bench_size: 28
    best_ball_modes: 1
    custom_scoring_fields: 35
    custom_roster_positions: 14
    flex_types: 3
    player_pools: 1
    draft_formats: 2
    lineup_slots: 10
    scoring_weeks: 17
    cost: 0

  item: fantrax
    max_teams: 96
    max_roster_size: 100
    max_bench_size: 60
    best_ball_modes: 1
    custom_scoring_fields: 200
    custom_roster_positions: 30
    flex_types: 8
    player_pools: 3
    draft_formats: 4
    lineup_slots: 20
    scoring_weeks: 17-21
    cost: 0

  item: mfl
    max_teams: 32
    max_roster_size: 90
    max_bench_size: 70
    best_ball_modes: 2
    custom_scoring_fields: 300
    custom_roster_positions: 40
    flex_types: 10
    player_pools: 2
    draft_formats: 6
    lineup_slots: 30
    scoring_weeks: 17-21
    cost: 0_offseason

section: glossary
  term: offseason
    definition:
      cost_window: 0
      start: week17_scoring_finalized
      end: july_1_rollover
      duration_months: 6
      features_available: all_configuration_and_management

  term: mfl_best_ball_optimal_lineup
    definition:
      scoring_method: highest_scoring_eligible_players
      evaluation_frequency: weekly
      evaluation_cycles: 17-21
      bench_evaluation: unlimited
      replacement_rule: score_based
      lineup_slots_supported: 30
      roster_size_supported: 90

  term: mfl_best_ball_weighted
    definition:
      scoring_method: weighted_score_aggregation
      weight_types: topN_weighted,tiered_weights
      weighted_slots: 0-30
      bench_evaluation: unlimited
      evaluation_frequency: weekly
      roster_size_supported: 90
      scoring_periods: 17-21

section: mfl_offseason_activity
  category: configuration
    editable_settings: 450
    scoring_fields: 300
    roster_positions: 40
    flex_types: 10
    lineup_slots: 30
    draft_formats: 6
    player_pools: 2

  category: roster_management
    roster_moves: unlimited
    commissioner_edits: unlimited
    player_adds_drops: unlimited
    trades: unlimited
    contract_assignments: unlimited
    franchise_renames: 1_per_team
    franchise_transfers: 1_per_team

  category: draft_preparation
    draft_room_access: full
    pre_draft_ranking_fields: 200
    pre_draft_queue_size: unlimited
    pre_draft_pick_trading: enabled
    draft_timer_fields: 20

  category: best_ball_configuration
    modes_available: 2
    evaluation_cycles: 17-21
    weighted_slot_range: 0-30
    bench_evaluation: unlimited
    replacement_rules: 2

  category: data_import_export
    import_types: players,rosters,scoring_rules,league_settings
    export_types: csv,html,xml
    report_types: 50
    historical_seasons: 30

  category: automation
    scheduled_jobs: lineup_validation,scoring_checks,roster_audits
    commissioner_automation_fields: 40
    email_templates: 20
    custom_rule_triggers: unlimited

  category: access
    pages: all
    reports: all
    league_chat: full
    mobile_access: full
    api_access: full_optional

  category: cost
    offseason_cost: 0
    in_season_cost_range: 69.95-89.95
    offseason_duration_months: 6
    rollover_date: july_1

.end
```

## Demake
```
PS2 PLATFORM REFERENCE
----------------------

The project shall treat the PlayStation 2 as a design target rather than a hardware limitation.

The PlayStation 2 combined the Emotion Engine processor, vector units, DVD-ROM storage, DualShock 2 controller, and memory card system into one coherent design platform. 【1-7a2158】【2-c5aca0】

Because the platform encouraged close cooperation between hardware and software, many successful PlayStation 2 games exposed technical strengths through gameplay systems instead of hiding them. 【1-7a2158】

The project shall recreate that same design philosophy through modern implementation.

PS2 SYSTEM STRENGTHS
--------------------

The PlayStation 2 provided a custom Emotion Engine processor with dedicated vector processing units for graphics and simulation work. 【1-7a2158】

Because the hardware emphasized specialized processing paths, developers often built gameplay systems around motion, animation, particle effects, and world streaming. 【1-7a2158】

The PlayStation 2 also provided DVD-ROM storage and memory card support within the standard platform package. 【1-7a2158】【2-c5aca0】

Because those storage systems offered clear physical boundaries and strengths, developers frequently designed save systems, loading systems, and world structures around them. 【1-7a2158】【2-c5aca0】

The project shall treat hardware characteristics as gameplay opportunities rather than hidden implementation details.

DUALSHOCK 2 REFERENCE
---------------------

The DualShock 2 controller provided dual analog sticks, force feedback support, and analog face, shoulder, and directional buttons. 【1-7a2158】【3-9e8811】

Because the controller exposed many simultaneous inputs, players could perform movement, combat, camera control, and mode switching without changing control contexts. 【1-7a2158】【3-9e8811】

The project shall use that design lesson by assigning meaningful functions to every major input group.

Because the controller supported fine analog control, the combat system shall reward gradual mastery rather than simple button repetition. 【1-7a2158】【3-9e8811】

Because the controller supported force feedback, important gameplay events shall provide immediate sensory confirmation. 【1-7a2158】【3-9e8811】

The mask system, combat system, map system, and archive system shall all remain accessible through direct controller actions instead of deep menu navigation.

DVD REFERENCE
-------------

The PlayStation 2 distributed software through CD-ROM and DVD-ROM media and also played DVD video content. 【1-7a2158】【4-9d63ed】

Because DVD media provided substantially larger storage capacity than earlier cartridge-based systems, developers could build larger worlds, richer audio assets, and longer experiences. 【2-c5aca0】【4-9d63ed】

Because optical media required seek operations and streaming strategies, developers often organized data physically to support smooth world traversal. 【1-7a2158】

The project shall elevate that physical organization into a gameplay feature.

Because streamed worlds depend on storage layout, the Atlas shall eventually reveal parts of the Grid.

As the Grid reveals more world structure, the Seeker shall discover how geography and storage relate.

Because geography and storage gradually converge, the Vault shall become a core gameplay system rather than a hidden technical system.

MEMORY CARD REFERENCE
---------------------

The standard PlayStation 2 memory card provided 8 MB of storage and used MagicGate security technology. 【1-7a2158】

Because memory card space remained visibly limited, players often formed a strong mental connection between progress and storage. 【1-7a2158】

The project shall recreate that connection through visible knowledge storage systems.

Because the Atlas records exploration progress, the Atlas shall function as a living memory card for the world.

As the Atlas records routes, landmarks, and sector links, the Book shall preserve a growing body of world knowledge.

Because accumulated world knowledge acts as stored progress, exploration data shall become as valuable as combat rewards.

As exploration data becomes more valuable, the player shall increasingly protect and expand informational assets.

Because informational assets mirror memory card saves, the Atlas and Book shall serve as diegetic persistence systems.

TECHNICAL ACHIEVEMENT GOALS
---------------------------

The project shall expose world structure without breaking immersion.

Because exposed world structure could overwhelm new players, the Atlas shall reveal technical details in carefully staged layers.

The project shall expose streaming behavior without revealing implementation noise.

Because streaming behavior underpins exploration, the Grid shall transform loading knowledge into gameplay knowledge.

The project shall expose archive topology without requiring engineering expertise.

Because archive topology supports world mastery, the Vault shall translate technical relationships into understandable player actions.

The project shall eventually unite combat mastery, exploration mastery, map mastery, streaming mastery, and archive mastery within one progression framework.

Because all major systems share one progression framework, the final design shall demonstrate the same hardware-software unity that distinguished many ambitious PlayStation 2 projects. 【1-7a2158】【2-c5aca0】
```

## Generational Feature Parity
```
====================================================================================================
     ARCHITECTURAL HOMOGENEITY & CROSS-GENERATIONAL PARITY: NEO GEO (1990) vs. XBOX (2013-2026)
====================================================================================================

  [ PARADIGM 1: STATIC PARITY ]                           [ PARADIGM 2: ELASTIC PARITY ]
  SNK NEO GEO (MVS ARCADE <-> AES HOME)                   MICROSOFT XBOX (ONE <-> SERIES X|S)
 ---------------------------------------                 --------------------------------------

          +-------------------+                                   +-------------------+

          |  SINGLE ROM CODE  |                                   | UNIFIED GAME CODE |
          | (Up to 716 Megs)  |                                   |  (C++ / DirectX)  |
          +---------+---------+                                   +---------+---------+

                    |                                                       |
         [ Bit-for-Bit Identical ]                               [ Smart Delivery & GDK ]

                    |                                                       |
         +----------+----------+                                 +----------+----------+

         |                     |                                 |                     |
         v                     v                                 v                     v
 +---------------+     +---------------+                 +---------------+     +---------------+

 |  NEO GEO MVS  |     |  NEO GEO AES  |                 |   XBOX ONE    |     | XBOX SERIES X |
 |   (Arcade)    |     |    (Home)     |                 |  (8th Gen)    |     |   (9th Gen)   |
 +---------------+     +---------------+                 +---------------+     +---------------+

 | CPU: M68000   |     | CPU: M68000   |                 | CPU: Jaguar   |     | CPU: Zen 2    |
 | GPU: Custom   |     | GPU: Custom   |                 | GPU: GCN      |     | GPU: RDNA 2   |
 | RAM: Identical|     | RAM: Identical|                 | I/O: 5400 HDD |     | I/O: NVMe SSD |
 +-------+-------+     +-------+-------+                 +-------+-------+     +-------+-------+

         |                     |                                 |                     |
         +----------+----------+                                 |                     |
                    |                                            v                     v
                    v                                    +---------------+     +---------------+
       +-------------------------+                       | LOW SCALING   |     | ULTRA SCALING |

       |   1:1 HARDWARE OUTPUT   |                       | - 720p-1080p  |     | - Native 4K   |
       | - Identical Sprites     |                       | - TAAU / FSR  |     | - Ray Tracing |
       | - Identical Frame Rate  |                       | - Lower LODs  |     | - 60-120 FPS  |
       | - Zero Porting Loss     |                       | - Base Assets |     | - 4K Textures |
       +-------------------------+                       +-------+-------+     +-------+-------+

                                                                 |                     |
                                                                 +----------+----------+
                                                                            |
                                                                            v
                                                              +---------------------------+

                                                              |  1:1 MECHANIC & CONTENT   |
                                                              |  PARITY ACROSS TIERS      |
                                                              +---------------------------+

====================================================================================================
  KEY BOTTLENECKS & INDUSTRY CONTRAST
====================================================================================================
  * Neo Geo Limit  : Physical cartridge manufacturing costs as ROM sizes scaled up.
  * Xbox One Limit : Jaguar CPU single-thread ceiling & mechanical HDD streaming speeds.
  * Sony Contrast  : Third-party publishers treat PS5 as the lead current-gen SKU due to rapid
                     user-base migration and high software attach rates, shifting third-party
                     mindshare toward current-gen baselines faster than Xbox's tiered model.
  * Nintendo Limit : Switch's strict handheld thermal envelope (~7W-15W TDP) and passive/low-
                     profile cooling cap clock speeds and memory bandwidth, preventing direct
                     cross-gen scaling from home console engines without bespoke down-porting.
====================================================================================================
```

## Collectibles
* Video games
* Handheld game consoles
* Tablet games
* Books
* Comic books
* Board games
* LEGO sets
* Building blocks
* Stuffed animals
* Dolls
* Action figures
* Toy vehicles
* Playset toys
* Portable media players
* Walkie-talkies
* Flashlights
* Headphones
* Portable speakers
* Graphing calculators
* Calculators
* Electronic learning toys
* Children's bicycles
* Scooters
* Sports equipment
* Beginner musical instruments
* Cameras
* E-readers
* DVDs
* Blu-rays
