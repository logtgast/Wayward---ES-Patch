Wayward - v2026-11-09

How to install:

  1. Extract this zip into a folder.
  2. Extract the image pack(s) you downloaded into the SAME folder:

       wayward-elena-1.zip   wayward-elena-2.zip
       wayward-mara-1.zip    ...
       wayward-pippa-1.zip   ...

     Each wife's pictures come in numbered parts (a download site caps
     how big one file can be). Part 1 holds the pictures the game asks
     for most; each later part adds rarer ones. Get only the wives and
     parts you want - the game merges whatever it finds, and you can
     add a wife or a part later by extracting its zip into this folder.
  3. Double-click index.html (or wayward-2026-11-09.html - same game).
     It opens in your browser. No installer, no server.

  Without any image pack the game still runs and the title screen
  names exactly which files it is missing.

Making your own pictures (optional):

  wayward-imagegen/ draws new images on your own machine, using your
  own ComfyUI, for moments the shipped art does not cover. It needs
  bun (https://bun.sh) and a working ComfyUI. Start it with:

      bun wayward-imagegen/src/cli.ts

  then set Settings -> Image generation to Automatic in the game.
  Full instructions are in wayward-imagegen/README.md. Ignore this
  entirely if you just want to play.

Custom characters:

  New Game -> Build a character: pick her looks, her story and, if
  you like, a set personality. She stays on the character picker for
  every new game.

  Her pictures are drawn by wayward-imagegen (above). Without it she
  plays fine but has no pictures. With it, Pictures next to her on the
  character picker draws the pictures the other wives have, and Share
  downloads her and her pictures as one zip to give to another player.

  To add a character someone gave you: make a folder named packs next
  to index.html and extract her zip into it, so you have
  packs/<her folder>/pack.json. Then title screen -> Image packs ->
  Add a pack, and pick that pack.json. She is then on the New Game list.
  A pack someone has put online is added by its address, on the same
  screen.

Updating:

  A new build is a ~2 MB game zip - extract it over this folder and
  keep your image packs. You only need new image packs when new art
  is announced. Your saves live in the browser, not in this folder,
  so updating does not touch them. Use Settings -> export for a copy.

The game asks whether you are 18+ (or the legal age in your country)
on first run. The content is adult and explores NTR / cuckold themes.
