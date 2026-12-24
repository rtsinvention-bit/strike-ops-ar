# Strike Ops AR · feature status (22 Dec 2026)

## Done and working in the app
| Area | What works |
|---|---|
| Login / welcome | Player name, Guest play, settings, Terms + Privacy links (no fake Google login: it needs a real account server) |
| Home dashboard | Avatar, name, player ID, level + rank, XP, notifications, settings, AR Battle, Training, Demo Arena, Create Room, Join Room |
| Profile | 4 avatars, rename, lifetime stats (matches, wins, K/D, headshots, accuracy), last 15 matches |
| Armoury | 5 real 3D weapons with live 3D preview, damage / fire rate / magazine / range / reload, 7 weapon skins unlocked by rank (applied to the in-game 3D gun) |
| Missions | 4 daily missions, progress, claim for XP |
| Ranking | 10 military ranks from Recruit to General |
| Achievements | 10 badges from real stats |
| Lobby | Room code, copy, share invite (WhatsApp / share sheet, ?room= link), Blue vs Red teams, avatars, host crown, ready status, game mode, duration, max players, detection mode (AI + colour or colour only), hit sensitivity, GPS zone |
| AR gameplay HUD | Real camera background, pause, network ping, team score + timer, minimap (GPS / demo), NV, thermal, radio, big FIRE, reload, aim, grenade, weapon switch, weapon card + ammo, health, armour, coins, crosshair, AI target box, hit marker |
| Demo arena only | Joystick, run, jump, crouch (in camera mode your real body does these) |
| Settings | Graphics, frame rate, auto graphics, battery saver, gyro sensitivity, volume, camera quality, AI on/off, vibration, left fire button, customise HUD layout |
| Phones | Device check (camera, gyro, GPS, WebGL, AI support, mic, RAM/CPU, internet) with one-tap recommended settings; adaptive graphics; portrait + landscape menus |
| Network | Ping, auto reconnect (4 tries) during a match, room-full / match-running rejection, offline warning |
| Fair play | Host decides all hits, damage cap per gun, fire-rate check per gun, message flood limit |
| Safety | Safe-play rules on first launch, Terms page, tutorial |

## Needs a backend or outside service (not built yet)
| Feature | Why |
|---|---|
| Google / phone login, cloud save across phones | Needs an account server (e.g. Supabase or Firebase) |
| Global and friends leaderboard, clans, friends list | Needs a server to store and verify scores |
| Events and seasons, shop with real money | Needs a server and a payment provider |
| Reliable play on mobile data for everyone | Needs a TURN server account (see ice.json.example) |
| Character skins | Players are real people on camera, so only weapon skins make sense in AR |

## Tested here (automated, headless Chrome)
Login, dashboard, all panels, armoury 3D preview, lobby view, demo HUD, run / jump / crouch / swap, camera mode with AI body detection on a test video (hit landed), all 6 game modes' win logic, radio record + playback, single-file build. Real-phone and 2-phone multiplayer testing still has to be done on your devices.

## Update (sounds, player link, team voice)
- Real recorded CC0 gunshot per gun + distant shots + reload (mag out / mag in / rack) + dry fire. Synth stays as fallback.
- Player link (lobby option, ON by default): host accepts a hit only when the target's phone GPS position is in the direction the shooter's camera points (compass) and within range. Strangers on the road get a grey "NOT IN GAME" box and never count. HUD chip LINK ✓ / LINK …
- Team voice chat (lobby option + Settings): live WebRTC audio only between teammates. Hold RADIO to talk, or Open mic (tap RADIO = mute). Mic device select + mic test meter. Speaking name shows on HUD. On mobile data a TURN server (ice.json) may be needed.

## Phone link detection (default)
- Phone link is the ONLY detection mode. Shirt / dress scanning has been removed completely (lobby options, scan button, tutorial). Training mode uses the camera AI body, no scan.
- A hit counts only when: the camera AI sees a human body under the crosshair (so walls / cover block shots) AND a phone in this room is in that direction at a matching distance (GPS + compass) AND the host confirms it. People without a phone in the room show "NOT IN GAME" and can never be hit.
- Labels: red "ENEMY · name · m", green "TEAM · name", "LINKING GPS…" while GPS / compass is not ready.
- Match will not start in phone mode unless Location is on.
- If the AI is turned off in Settings, it falls back to GPS + compass only (cover cannot be detected then).
- Limits: GPS is 3-10 m accurate, so a stranger standing right beside a player (within a few metres) can still be confused with that player. Best on open ground with players 8 m+ apart.

## Install as app (PWA)
- "📲 Install app" on the login card and the home footer (hidden when already installed or in the Claude demo).
- Android / desktop Chrome & Edge: one tap opens the browser's install dialog. iPhone: panel shows Share → Add to Home Screen steps.
- "🔗 Share game link" sends https://<site>/?install=1 by WhatsApp etc.; that link opens the install panel straight away (after the safety screen).
- Installed app opens full-screen in landscape with its own icon (maskable icon for Android, 180 px icon for iPhone).

## Network: works on any mobile network
- Direct phone-to-phone (WebRTC) is tried first. If it does not open in 7 s (different mobile networks / strict NAT), the game switches automatically to a message relay over free public MQTT brokers (EMQX, HiveMQ) - no account, no TURN needed. Lobby shows "Joined room XXXXX ✓ · relay".
- Host listens on both brokers. Recorded radio clips also go through the relay; live team voice needs a direct path or a TURN server in ice.json.
- Room messages on public brokers are not private; room codes are random. For a sold version, use your own broker or TURN.
- Settings → Connection: Auto (default: direct, relay if blocked) · Relay only (test different networks on one WiFi) · Direct only. Also ?net=relay in the link. Hide this in the admin / release build.
- Settings segment buttons styling restored (was lost in the UI redesign).

## Phone link v2 (lenient) + debug
- GPS (3-30 m error) and compass (±20-90°) are now hints, not a judge. When the camera AI sees a body, the best-matching room enemy is chosen. A room phone is rejected only when BOTH GPS fixes are good (≤12 m) and it is clearly in another direction / far away, or a much nearer person is in view.
- Host check follows the same rule: weak or missing GPS / compass never blocks a hit.
- Tap the LINK chip (top-left) in a match: debug panel with my GPS accuracy, compass, and for every player the distance, direction error, their GPS accuracy and the decision.

## Hotspot room (no internet)
- Join → "Host hotspot room" / "Join hotspot room". Friends connect to the host's phone hotspot. Each friend shows a QR, host scans it (Add player), host shows an answer QR, friend scans it. Then the game runs phone-to-phone over the hotspot - no internet, no server.
- QR scanning: Android Chrome built-in detector; iPhone falls back to jsQR (vendor/jsqr.min.js, Apache-2.0). QR generator: qrcode-generator (MIT).
- The installed app caches everything (AI model, textures, sounds) so it opens without internet. GPS still works offline (first fix can take longer).
- Not yet tested on real phones: some hotspots isolate devices; then pairing shows "Not linked yet".

## Player detection v3 (phone in hands + mutual facing) and incoming fire
- Phone-in-hands gate: from the pose, a player has both hands up in front of chest/face holding the phone level. Hands down by the hips = passer-by → "NOT IN GAME · NO PHONE". Revive / body loot are not gated.
- Mutual facing: every phone sends its compass heading ~3x/s (only when it changes). Two players aiming at each other point ~180° apart, so the enemy whose phone faces mine is picked - works even when GPS is ±25 m.
- Incoming fire: each shot is announced to the room. If the shooter's phone points at you (by heading or GPS), you hear their shot at their distance plus a bullet whiz past you, panned to the side it comes from, with the red direction arc and a short buzz. A hit adds the impact sound, red flash and shake as before.
- LINK debug shows target pose and "facing me ✓" per player.

- Flashlight button (top bar): phone torch for dark rooms, like Light Wars. Android Chrome only; other phones get a message to use NV.

## TEST BUILD
- TEST_UNLOCK=true (index.html): every gun owned from the start with 6 spare magazines, every weapon skin unlocked. Set it to false for the release rules.
- Matches start without GPS (Location off, indoors or slow fix). Phone link then uses phone-in-hands + facing; the host keeps trying for GPS in the background and everyone starts using it once found. Only "Play zone" still needs GPS before the start.
