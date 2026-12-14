# Family Alert! Adventure Game

This is a family version of the 1992 *Uncanny X-Men Alert!* adventure game. It plays in a web browser and keeps the original rules: the 24-space Experience track, three battle zones, Alert and Training & Luck decks, recruiting, and Fight/Durability/Heart dice. Only the names and pictures are changed.

The game works like a party game:

- **The big screen** (a TV, laptop or tablet) shows the board.
- **Each player uses their own phone** as a controller. They scan a QR code to join.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The host page. Open it on the big screen. |
| `play.html` | The phone controller. Players reach it by scanning the QR code. |
| `vendor/peerjs.min.js` | PeerJS 1.5.5 (MIT), which connects phones to the host. |
| `vendor/qrcode.js` | qrcode-generator 2.0.4 (MIT), which draws the join QR code. |
| `vendor/LICENSE-peerjs.txt` | The PeerJS licence. |

There is no build step and no server code: these are plain static files.

## Put it on GitHub Pages (about 5 minutes)

1. Sign in at github.com and click **New repository**.
   - Name it something like `family-alert`.
   - Make it **Public**. Free accounts can only use Pages with public repos.
2. On the new repo page, click **uploading an existing file**.
   - Drag in everything from this folder, including the `vendor` folder.
   - Click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*:
   - Choose **Deploy from a branch**.
   - Pick branch **main** and folder **/ (root)**.
   - Click **Save**.
4. Wait a minute or two, then refresh the Pages settings. It will show your site address, for example `https://YOUR-NAME.github.io/family-alert/`.

Open that address on the big screen.

## How to play with phones

1. **Open the site on the big screen.** The New game window shows a room code (like `KAPM`) and a QR code.
2. **Choose a seat type for each player:**
   - **Their phone**: the player uses their phone.
   - **This screen**: the player taps or clicks on the big screen. Good for a toddler on someone's lap.
   - **Computer**: the game plays that seat.
3. **Have everyone join.** Each phone player scans the QR code, or goes to `…/play.html` and types the room code, then enters their name.
   - Each seat shows "Phone connected" as people join.
   - Players' names fill in automatically.
4. **Press Start game.**

When it's a player's turn, their phone buzzes and shows their options:

- Deploy heroes to a zone.
- Battle or Retreat.
- Use abilities: Nana's nickname, Brody's peek, Reese's Pieces.
- Play Training & Luck cards.
- End battles (tap twice, so it isn't pressed by accident).
- Pass the turn to the next player.

The dice, animations and story all play out on the big screen. When it's not your turn, your phone shows the zones, your team, the scores and the log.

**Handy extras**

- **Room button** (top of the big screen): shows the QR code again. You can also switch any player between phone, this screen and computer in the middle of a game.
- **Play this turn on this screen**: if someone's phone dies, use this button on the big screen to finish their turn there.
- **Rejoining**: a player who reloads, locks their phone or loses signal can open the same link again. They get their own seat back automatically.
- **Saving**: the game saves itself on the big screen's browser. Closing the tab and coming back resumes the game with the same room code.
- **Only one phone per seat**: extra phones are told the seats are taken.
- **Changed your mind?** Refreshing does *not* reset anything. That's on purpose, so a dead phone or a closed tab never loses the game.
  - To take back a hero pick, a deploy or Nana's nickname, tap **Undo my last move** on your phone, or **Undo** at the top of the big screen. Undo works until dice are rolled or the next player acts.
  - To start over completely, press **New game** on the big screen.
  - To join a different room, tap **Leave this game** at the bottom of the phone screen.
- **Teamwork**: in Advanced, send two or more heroes to the *same zone* before pressing Battle. Each one rolls, and all their points move the same marker. Abilities like Jeff's Huddle, Janet's Cheer and Donna & Wayne's Double Team only work this way.

## Balance

Hero stats and abilities were tuned with about 100,000 simulated games.
- **Advanced:** whoever starts with any given hero wins between 47% and 54% of the time.
- **Basic:** the range is wider, about 38% to 60%. With only one hero each, raw dice matter more.
- **First player:** goes first and wins about 55% of Advanced games.

## Good to know

- **Connection server.** Phones connect to the big screen directly (WebRTC). The free public PeerJS server only helps them find each other. Game data doesn't go through it.
  - If the free server is down, the room shows "Can't reach the matchmaking server". The page keeps retrying.
  - You can run your own server (`npx peer --port 9000`). Then open `index.html?peer=your-server-host:port`, and the QR code passes that setting on to phones.
- **Networks.** It works best when everyone is on the same Wi-Fi. Phones on cellular data usually connect too.
  - Some strict networks (some offices, schools and hotels) block direct connections. If phones get stuck on "Connecting…", try putting everyone on home Wi-Fi or a phone hotspot.
- **Your repo is public.** On a free GitHub plan, anyone with the link can see the family names in the code. If that matters, use generic names, or a paid plan with a private repo. Netlify and Cloudflare Pages are other free hosts that work by dragging and dropping the folder.
- **Testing on one computer.**
  1. Run `python3 -m http.server` in this folder.
  2. Open `http://localhost:8000/index.html?net=bc`.
  3. Open the join link in other tabs of the same browser.

  `net=bc` uses the browser's local tab-to-tab messaging, so no internet is needed. Add `&slot=1`, `&slot=2` and so on to each controller tab so they act as different phones.

## Credits

This is a fan-made family gift. The game rules are adapted from *The Uncanny X-Men Alert! Adventure Game* (Pressman, 1992, designed by Richard Borg). It is not affiliated with Marvel or Pressman.
