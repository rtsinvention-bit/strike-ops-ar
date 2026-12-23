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
