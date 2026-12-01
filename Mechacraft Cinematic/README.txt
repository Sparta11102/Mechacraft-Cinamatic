MECHACRAFT - desktop build
==========================

This is the whole Mechacraft game as a stand-alone Windows program. Every part
model, texture, sound, font and map is packed inside MechacraftGame.exe, so the
game loads from your own disk instead of from the internet.

RUN IT
  Cinematic mode is not automatic: open Settings > Graphics and switch on
  "Cinematic mode".
  Double-click MechacraftGame.exe. The game opens on the home screen (PLAY /
  MULTIPLAYER) after its loading pass; it no longer drops you into the tutorial
  world. The first load takes a few seconds while the world is prepared.

WHAT YOU NEED
  Windows 10 or 11 with the Microsoft Edge WebView2 runtime. It is already
  installed on current Windows systems; if the window stays blank, install
  "Microsoft Edge WebView2 Runtime" from Microsoft and start the game again.

ON SCREEN STATS
  Top right you get a small live frame-rate readout with a graph of the last
  few seconds. Click the little arrow to drop down the rest: frame time and
  p95, fps range, memory, render size and graphics card.
  Press F2 to hide or show the readout. Your choice is remembered.

CINEMATIC MODE AND RECORDING
  One mode, one switch: Settings > Graphics > "Cinematic mode" (or F3).
  It is off until you turn it on.

  Camera: the clock is locked to 0.05x and the game draws ten frames a
  second, so each frame advances exactly 0.005 s of game time. You are
  still playing: the mouse still locks to the game, WASD still moves you
  and every key works, just twenty times slower. Captured at ten frames a
  second and played back ten times faster, the result is smooth 100 fps
  slow motion.

  Look: a war-film grade, kept readable rather than gloomy. Park green
  is pulled down to muted olive-ash, shadows lean steel blue, bright metal
  rolls off into bronze-gold, and a filmic curve, a gentle gamma lift,
  soft vignette, fine 35 mm grain and 2.39:1 bars finish it. Warm halation
  and a wide anamorphic flare sit on the brightest lights; nothing neon,
  nothing crushed to black.

  Sky: the mode rolls a heavy storm deck over the blue of the upper frame
  -- broad slow-drifting masses with a torn lower edge, darker toward the
  horizon and lit ember down where they meet it -- so even a clear daytime
  map turns overcast while the mode is on. The deck only takes over open
  sky: a tank, a tower or a jet standing in front of it keeps its own
  surface, and a sun or a lava lake keeps its own colour. It is screen
  space only, so the compass and the game's own clouds are never touched.

  Recording starts by itself the moment the mode is on and stops when you
  turn it off. The clip is the finished picture, bars and grade included,
  saved as a webm file in

      Videos\Mechacraft\Mechacraft <date> <time>.webm

  A short message confirms the save. The file plays in VLC, Edge, Chrome or
  Firefox; some players only show the length once it starts playing.
  Recording stops on its own after ten minutes. Video only: game sound is
  not in the file, so add music in the editor.

  The crosshair and hotbar stay on screen so you can keep playing; they are
  drawn above the film layer and never appear in the recording. The FPS
  counter hides itself while a shot is on. The game draws at 80%
  of its screen size (about 64% of the pixels) and is stretched back, which
  pays for most of the film pass; the preview looks choppy because ten
  frames a second is exactly what is being captured.

SIGNING IN
  Click Login and the Discord sign-in opens in its own window inside the
  game, not in your browser. Finish it there and the window closes by
  itself; your name appears in place of Login. The sign-in is kept between
  launches, so you only do it once.

PLAYING
  Single player, building, worlds and the tutorial work without an internet
  connection. Multiplayer, the community blueprint list and account features
  need internet: the game talks to mechacraft.io through a small built-in
  bridge. Community blueprints you have already opened are cached, so the
  list still appears (from the last copy) when you are offline.

  The game aims at 60 fps. If a heavy world drags it under about 50, it lowers
  its own render resolution once instead of stuttering, and keeps that for the
  rest of the session. The window is already limited to 1.25x pixels so large
  screens stay smooth.

  Everything is served from this computer and the browser cache keeps the
  code and models between launches, so the second start skips most of the
  loading work the website has to do.

MOUSE
  Click in the world to look around; the pointer is captured. Esc always frees
  it. If a game screen ever keeps it captured, press F10: that releases the
  mouse and blocks the capture for a few seconds so you can alt-tab or close
  the window.

  Your worlds, blueprints and settings are kept in
  %APPDATA%\MechacraftDesktop - copy that folder to move your progress.
  Last known online answers live in %APPDATA%\MechacraftDesktop\cache so the
  game can still boot when the network is down; the sign-in cookie is kept in
  auth-cookies.json in the same folder. Delete it to sign out completely.

TROUBLESHOOTING
  Nothing appears          Install the WebView2 runtime (see above).
  Graphics look wrong      Update your graphics driver; the game uses hardware
                           WebGL inside WebView2.
  Window frozen            Close the game and start it again. A log from the
                           last self test is written next to the game if you ran
                           MechacraftGame.exe --selftest.
  Offline                  The first request while the network is down can take
                           a few seconds; after that the game uses its cache.
  Want the console         Run the game from a terminal; startup errors print
                           there when the window cannot be created.

FILES
  MechacraftGame.exe       the game (single file, nothing to install)
  README.txt               this file
