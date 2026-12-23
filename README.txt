STRIKE OPS AR  —  Real-life AR laser tag (by RTS Invention)
=============================================================

FILES
  index.html      -> full game (HTML + CSS + JS, single file)
  peerjs.min.js   -> phone-to-phone multiplayer library (bundled, no CDN)
  manifest.json   -> "Add to Home screen" app info
  sw.js           -> offline cache (game opens fast, even on weak network)
  icon-192/512    -> app icons

1. HOSTING (one time, ~2 mins)
   Camera only works on an https link. Double-clicking index.html will NOT work.
   Easiest way:
     a) Open  https://app.netlify.com/drop  on a laptop
     b) Drag this whole folder onto the page
     c) You get an https link -> send it to friends on WhatsApp
   (GitHub Pages / any https hosting also works.)

2. INSTALL ON PHONE
   Open the link in Chrome -> menu (3 dots) -> "Add to Home screen".
   It then opens fullscreen like an app.

3. HOW TO PLAY
   - Enter your soldier name. Turn ON Location (GPS) on every phone.
   - Create room -> share the 5-letter code. Friends: type the code -> Join. No scanning.
   - Host picks the mode and the time -> Start. Move your phone in a figure 8 once to set the compass.
   - Point the camera at an enemy and press FIRE.
     Red box + name = ENEMY (room phone). Green = TEAM. Grey NOT IN GAME = a stranger, can never be hit.
   - Solo training: point the camera at any person (the training dummy) and practise.

   Guns:  P9 pistol | KR-47 / VX-16 auto rifles | SG-12 shotgun (close range) | ARC-338 sniper (zoom)
   NV    = night vision.  TH = thermal scope (battery drains and recharges).
   RADIO = team voice chat (hold to talk, or open mic in Settings).

4. HOW HITS ARE CHECKED (PHONE LINK)
   - A hit counts only when the camera AI sees a body under the crosshair (walls / cover block it)
     AND a phone in this room is in that direction at that distance (GPS + compass)
     AND the host phone confirms it.
   - Best on open ground with players 8 m or more apart. GPS is 3-10 m accurate, so a stranger
     standing right next to a player can sometimes be confused with that player.
   - Inside buildings GPS is weak: play outdoors.

5. NETWORK
   Mobile data or WiFi is needed only to connect the room. Game data then goes directly phone-to-phone
   (very small packets), so it stays fast. Hit detection runs fully on each phone.

6. WHY IT RUNS SMOOTH ON LOW PHONES
   - Camera at 640x480, drawn with one GPU shader (normal / night / thermal).
   - No AI model running every frame. Only a tiny 40x40 colour sample when you aim or fire.
   - Graphics quality Low / Mid / High in the pause menu (II).

7. MAKE A PLAY STORE APK (later)
   After hosting, put your https link into  https://www.pwabuilder.com  -> Package for Android.
   It gives an APK / Play Store bundle of this same game.

Licence note: peerjs.min.js is MIT licensed (see peerjs-LICENSE.txt).
