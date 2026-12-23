# Strike Ops AR → Google Play (Trusted Web Activity)

The game is already a PWA (manifest.json, sw.js, icons, landscape, fullscreen). Google Play can wrap it with a Trusted Web Activity (TWA), so the same Netlify site becomes the Android app and every Netlify update reaches players without a new Play release.

## You need
1. A Google Play Console developer account in your (RTS Invention) name.
2. The final site address (e.g. https://strike-ops-ar.netlify.app or your own domain).
3. `privacy.html` (included) – give its URL in Play Console.

## Steps
1. Open https://www.pwabuilder.com → paste the site URL → Package for stores → Android → Generate.
   (Or with Node + JDK: `npx @bubblewrap/cli init --manifest=https://YOUR-SITE/manifest.json` then `npx @bubblewrap/cli build`.)
2. Keep the signing key file and its passwords safe. Losing it means you can never update the app.
3. The download contains `assetlinks.json`. Put it in this folder as `.well-known/assetlinks.json`, redeploy to Netlify, and check https://YOUR-SITE/.well-known/assetlinks.json opens.
   (If you let Play sign the app, copy the SHA-256 from Play Console → Setup → App signing into that file.)
4. Play Console → Create app → upload the `.aab` → fill content rating (shooter, realistic violence, no gore), Data safety (camera, mic, location: used on-device / shared in room, not collected), privacy policy URL → internal testing with your students first → production.

## Before selling
- Gun names in the game are fictional (P9, KR-47, VX-16, SG-12, ARC-338). Keep it that way.
- Read ASSET-LICENCE-CHECK.txt for the 3D weapons pack licence.
- Add a TURN server (ice.json) so mobile-data players connect reliably.
- For many players, move map tiles to a paid provider (OpenStreetMap's free tile server forbids heavy app use).
