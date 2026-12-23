# Strike Ops AR

Real-life AR laser tag on your phone, by **RTS Invention**.
Web app (PWA): opens in Chrome on any Android / iPhone, no install needed.

- 5 guns (P9, KR-47, VX-16, SG-12, ARC-338) with iron sights, recoil, mag reloads
- Gyro aiming, weapon sway, hold-breath sniper scope (4x / 8x)
- Night vision (Gen-3) and thermal sight (white-hot / black-hot)
- Multiplayer rooms with a 5-letter code (phone-to-phone), team or free-for-all
- AI body detection (MediaPipe Pose, on-device, `ai/` folder, Apache-2.0) with head / body / limb damage
- Modes: Free for all, Team battle, Battle royale, Bomb defuse, Capture points, VIP escort
- GPS play zone + minimap, coins, armoury shop, vests, airdrops
- Squad radio (hold to talk) and quick callouts, killcam, ranks and XP
- Demo arena (no camera) with enemy soldiers

## Network (TURN)
Copy `ice.json.example` to `ice.json` and add your TURN account so players on mobile data connect reliably.

## Play Store
See `PLAYSTORE-GUIDE.md`. Privacy policy: `privacy.html`.

## Run it
Any static https hosting works. Camera only works on **https**.

- **Netlify:** drag this folder onto https://app.netlify.com/drop (or connect this repo; `netlify.toml` is included).
- **GitHub Pages:** Settings → Pages → Branch `main` / root → Save.

## Folders
- `index.html` – the whole game
- `guns/` – 3D guns, soldier and arena (GLB)
- `three.min.js`, `GLTFLoader.js`, `peerjs.min.js` – bundled libraries (no CDN needed)
- `blender-source/` – Blender/Python scripts that build the 3D assets

See `ASSET-LICENCE-CHECK.txt` before selling.
