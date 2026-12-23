FINNDROID TECHNOLOGIES - README FOR EVERYTHING
Made by Finn
Your phone. Your system. Your rules.

Everything below was built actual: real binary formats,
real signed APKs, real games. No fake buttons, no mockups,
no zip renamed to look like a file type. If something has
a limit, it says so plainly.

====================================================
THE FILE FORMATS
====================================================

.forge - FORGE, a portable app factory
  The blueprint. One file with the whole project inside:
  app name and description, UI layout, JavaScript logic,
  assets and icons, installation metadata, build
  instructions. Build it into a finished app.
  Magic bytes spell FORGE. First one ever: project.forge
  (Rook Clicker). Sell the blueprint for a dollar.

.pocket - PocketOS mini-apps
  The finished app. A real binary container with magic
  bytes spelling POCKET, header, entry table, CRC
  checksums. A zip renamed .pocket gets rejected.
  Examples: Snake.pocket, Notes.pocket, Hello.pocket,
  StudioBlox.pocket, Rook-Clicker.pocket.

.dpk - Developer Package Kit
  Signed binary packages that install like an APK.
  Not zip based, it's like an APK: magic bytes, signature
  block, tampered files rejected. First one: Snake.dpk.

====================================================
THE APPS (Android APKs)
====================================================

PocketOS 1.1
  A miniature desktop OS inside an APK. Draggable icons,
  taskbar, start menu, window manager, file manager,
  Pocket Terminal, Pocket Store for .pocket apps,
  settings, LAN Connect. 5 mini-apps built in.

FORGE
  Opens .forge projects, edits UI (HTML) and logic (JS),
  makes new projects from a template, BUILDs them into
  .pocket apps. Rook Clicker sample inside.

Pocket Forge
  Turns a .pocket mini-app into a standalone signed APK
  on your phone.

Pocket Unforge
  Reverse: turns an APK into a .pocket. Web-app APKs
  become real runnable pockets; native APKs become an
  honest APK-Info pocket (native code can't run in
  PocketOS, and it says so).

DPK Reader
  Tap a .dpk, get an APK-style installer sheet after
  signature verification. Library, shortcuts, Snake.dpk
  bundled.

FinnBlox v2
  A full Voidstrap-style Roblox bootstrapper alternative.
  FastFlag presets, game-link join, favorites, mod pack,
  backup. Flat only, no VR. (v1 was just a FastFlag
  finder - you had to find a FastFlag yourself.)

Finn Hub
  Everyday app: Quest countdown, subscriber tracker
  (69 to 100), chess puzzle of the day, coffee/tea
  timer, daily checklist, FastFlag quick-copy.

Iggy Mini
  A mini AI chat app Finn would release. Offline brain
  is rules (honest about it). Online mode uses an actual
  open-source model: NVIDIA Nemotron, with fallbacks.

====================================================
THE FACTORY LINE
====================================================

.forge (blueprint)
  -> BUILD in FORGE
  -> .pocket (finished mini-app)
  -> Pocket Forge
  -> .apk (standalone Android app)
  -> Pocket Unforge
  -> back to .pocket

.dpk installs on its own, APK-style, through DPK Reader.

To make a .forge you need JSON (the ID card), HTML
(what it looks like), and JS (the background stuff).
Complicated, but nice: full games come out of it.
Somebody might make an actual indie game when this
all releases.

====================================================
THE GAMES (Roblox / Rustudio place files)
====================================================

Finn-RPG - village, Elder Finn, quests, shop, dungeon,
  skeletons, boss, AT-4 shop weapon. Mobile + VR.
LAST LIGHT - 1 Killer vs 4 Survivors horror, 3 maps,
  3 killers, 4 survivors, AI bots fill empty slots.
ROOK'S NIGHT - Forsaken-style horror chase, fix 5
  generators, escape The Rook.
Ragdoll Playground - Stairs of Doom, mega slide,
  trampolines, cannon, sweeper, ball pit. R to ragdoll.
FINN DEFENSE - tower defense, 15 waves, boss every 5,
  Blaster / Frost / Sniper / AT-4 towers.
FINNLEY ADMIN SYSTEM - !help !speed !jump !heal !bring
  !goto !ban and more.

Open the .rbxl in Rustudio/Studio. .rbxlx is the
fallback copy of the same game.

====================================================
OTHER STUFF
====================================================

Snake v2 - Finn Technologies (HTML game)
Patched Roblox VR - Finn patched it himself on his
  phone, no PC. Works on Quest and mobile.
Hamburger space - build-a-burger game, Order Up mode.
Finn's Tiny Cam - gallery for tiny camera photos.
1vqueen - chess mode Finn invented: kings, queens,
  pawn children. Capture the queen to win. Hire him
  for modes.

====================================================
HONEST STUFF
====================================================

- Builds are verified before shipping: signatures,
  checksums, decoded files, round-trip tests.
- "Verified" is not "phone-tested." Finn's S22 is the
  first real run for most APKs, and bugs get fixed
  plainly when they show up.
- Only the pocket build target in FORGE works today.
  dpk/apk targets are spec'd and labeled, not faked.
- Corrupted or fake files get rejected by every format.
  Checksums don't lie.

====================================================
THE MAKER
====================================================

Finn. 9 years old. VR channel after Christmas
(@finn_19_66), finnlings clan,
chess rook, coffee and tea kid, glasses that fit
inside a Quest.

Finndroid Technologies. Finn Technologies.
Your phone. Your system. Your rules.
