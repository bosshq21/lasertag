# REAL LIFE LASER TAG — setup guide

A multiplayer AR laser-tag game that runs in the phone's web browser (iPhone Safari and Android Chrome). Nothing to install from an app store.

Files:
- `index.html` — the whole game
- `manifest.webmanifest`, `icon.svg` — lets players "Add to Home Screen" for full-screen play
- `database.rules.json` — security rules, only needed for Firebase

## 1. Put it online (5 minutes, free)

Phones only allow the camera on **https** pages, so the game has to be hosted. Easiest options:

**Netlify Drop (no account needed to try it)**
1. On a computer, go to https://app.netlify.com/drop
2. Drag the whole `laser-tag` folder onto the page.
3. You get a link like `https://something.netlify.app`. That's your game.

**GitHub Pages**
1. Make a new public repository and upload the files.
2. Settings › Pages › Deploy from branch › `main` / root.
3. Open `https://yourname.github.io/repo-name/`.

On each phone: open the link, then Share › **Add to Home Screen** (iPhone) or ⋮ › **Install app** (Android) so it runs full-screen.

## 2. Connect several phones

Everyone opens the same link and picks the same **Network settings**:

| Option | Setup | Best for |
|---|---|---|
| **Quick play** (default) | None | Phones on the same Wi-Fi. Uses a free public WebRTC matchmaker (PeerJS). Can fail on some mobile networks. |
| **Firebase** | 3 minutes, free | Most reliable. Works on mobile data too. |
| **Local test** | None | Several browser tabs on one computer (for testing). |

### Firebase setup
1. https://console.firebase.google.com › **Add project** (Analytics not needed).
2. Build › **Realtime Database** › Create database › any location › **Start in locked mode**.
3. In the database's **Rules** tab, paste the contents of `database.rules.json` and press Publish.
4. Project settings (⚙) › **Your apps** › Web `</>` › register an app. Copy the `firebaseConfig = { ... }` block.
5. In the game: **Network settings › Firebase**, paste the block, Save. Do this on every phone. You can also share the config by sending it in a group chat.

The config must contain `databaseURL`. If it's missing, open the Realtime Database page once, then copy the config again.

## 3. Play

1. Player 1: enter a name › **Create game** › read out the 5-letter room code.
2. Everyone else: **Join with code**.
3. Host picks mode (Free-for-all / Team deathmatch), hit detection, match length, max range and friendly fire.
4. Everyone taps **Enable** next to Camera, and opens **My badge**.
5. Host ticks the safety check and taps **Start match**. 3-2-1-GO.

Controls: FIRE button (or tap anywhere on the view; hold for the Arc Rifle's full-auto), **R** to reload. Tap the K/D box for the full leaderboard.

### Hit detection modes
- **Badge lock (recommended).** Each player wears their own QR badge: print it (the code prints 15 cm wide) or show it on a spare phone clipped to the chest. When an opponent's badge is inside your crosshair, the reticle turns red and shows their name and distance. Only badges from players in *this* room work. People who are just in the camera view are never targetable, and there's no face recognition.
- **Field GPS (experimental).** No badges. The host compares GPS positions with the compass direction of each shooter's camera. GPS is only accurate to about 3–10 m, so use it in big open outdoor spaces with long range settings. Everyone needs Compass and Location enabled. The play area is a circle around the host's position when the match starts. Players outside it get a warning and can't shoot or be shot.
- **Test.** Tap an opponent's name to target them. Use it to check everyone's connected before printing badges.

## 4. Testing multiplayer without friends

1. On a computer, run a local server in the folder: `python3 -m http.server 8000`
2. Open `http://localhost:8000` in **two tabs** of the same browser. Camera works on `localhost` without https.
3. In both tabs: Network settings › **Local test** › Save. Use different names.
4. Tab 1: Create game. Tab 2: Join with the code. Host: Hit detection › **Test** › Start.
5. In tab 2, tap the opponent's name and fire. Tab 1 shows the hit flash, "YOU'VE BEEN HIT!", HP drop, and "ELIMINATED!" after 4 hits.

Space bar fires and R reloads on a computer.

## How it works

- **Host-authoritative.** The phone that created the room runs the match. Other phones only send "I fired" plus what was in their crosshair. The host decides if it counts and tells everyone.
- **Hit checks on the host:** match is live, shooter is alive and inside the play area, ammo isn't empty, not mid-reload, fire rate isn't faster than the weapon allows, the badge's secret token matches a registered player in this room, the distance is within max range, team and friendly-fire rules, spawn shield.
- **Private data stays private.** Badge tokens and GPS positions are kept by the host and are never broadcast to other players. Camera frames are analysed on-device and never sent anywhere.
- **Clocks:** the host sends remaining times (match, respawn, reload), so phones with wrong clocks still stay in sync.

## Honest limits of this prototype

- **Anti-cheat:** a determined player who edits the web page could fake "I saw this badge" if they've scanned it before. For tamper-proof play you'd move the host logic into a server (for example Firebase Cloud Functions). The `Host` class is self-contained, so you can move it without changing anything else.
- **Vibration:** iPhone Safari doesn't allow web pages to vibrate. Android does. iPhones still get the red flash, shake, sound and messages.
- **If the host leaves, the match ends.** There's no host migration yet.
- **Distance** in badge mode is estimated from how large the badge looks to the camera. It's accurate to about ±30%.
- **Sound** turns on after the first tap (a browser rule). Turn off silent mode on iPhone to hear it.
- Up to 16 players per room.

## Safety

Play only with people who've agreed to play, in a private space you have permission to use. Never play near roads, stairs, water or strangers. Pointing a phone like a gun in public can frighten people. Walk, don't run, while you're looking at a screen.
