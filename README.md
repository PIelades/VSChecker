<p align="center">
  <img src="docs/logo.png" width="120" alt="VSChecker logo">
</p>

<h1 align="center">VSChecker</h1>

<p align="center">Your Valorant rank, stats, shop, night market and inventory on your PC and your phone, without opening the game.</p>

<img width="957" height="544" alt="image" src="https://github.com/user-attachments/assets/5574c3e7-cabc-4e6e-8494-f46dae8bea56" />


## What it does

**Stats**

- **Your rank:** rank, RR and the RR you gained or lost in your last ranked game, plus wins, ranked games and your peak rank this act.
- **Every game mode:** pick Competitive, Unrated, Swiftplay, Premier, Spike Rush, Deathmatch, Team Deathmatch, Escalation, Replication or all modes. You see K/D, win rate, combat score, headshot %, KDA and damage per round from your last 20 games, your last 10 results and your most played agents.
- **Match history:** every game with the map, score and your stats. Open one to see the full scoreboard.
- **2D replay:** watch any round of a match on the minimap. Positions are exact at every kill, plant and defuse, and the players walk between those moments.
- **Open on tracker.gg:** one click opens your tracker.gg profile for the mode you're looking at.

**Shop**

- **Daily shop:** your four daily offers with prices and rarity, plus a countdown to the next reset.
- **Bundles:** the featured bundles in a rotating banner. Tap one to see every item and its price.
- **Night market:** your discounted skins when the night market is on.
- **Accessories:** the Kingdom Credits shop, with a big preview of each item, your Kingdom Credits balance, what you can afford, and what you already own.
- **Skin preview:** every level and variant, with the in-game preview videos.

**Your stuff**

- **Inventory:** see what you own and what is equipped. Change skins, levels, variants, gun buddies, sprays, player card and title, and the change shows up in the game.
- **Favorites:** star skins, variants, sprays and cards. They are the same favorites as in the game.
- **Wishlist:** heart the skins you want. When one shows up in your shop or night market, you get told:
  - with a phone notification (Android), even when the app is closed
  - with a Discord message, if you link a Discord webhook
- **Wishlist sync:** your wishlist is the same on every PC and phone you log in on.
- **More than one account:** add all your Riot accounts and switch between them with the button next to the settings gear. Each account keeps its own wishlist and login.
- **Home screen widget (Android):** your daily shop on your home screen. Resize it to the height you want.

**The app**

- **Make it yours:** background colors, animated or still background, border color and sound volume.
- **Automatic updates:** the app tells you when a new version is out and installs it for you.
- **Fast:** everything loads in the background when you open the app, so every page opens instantly.

<img width="2544" height="1364" alt="image" src="https://github.com/user-attachments/assets/3617d530-0955-4d0f-9a4b-8bf8000ac68a" />

<img width="940" height="443" alt="image" src="https://github.com/user-attachments/assets/e84ba08d-21bf-436b-92cf-992756ad9afb" />


<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/98eecee4-5a76-44dc-8475-56f8b75d2232" />


<img width="959" height="544" alt="image" src="https://github.com/user-attachments/assets/d0f28204-4ddf-4ea9-a837-9ab402c1a1dc" />


<img width="959" height="545" alt="image" src="https://github.com/user-attachments/assets/957cb3c2-c27c-40ce-8655-bd6d0202a8af" />


## Getting around

- The app opens on **Stats**.
- The buttons at the top open **Shop**, **Nightmarket**, **Inventory** and **Accessories**. Press the one you're on again to go back to Stats.
- The **gear** in the top right opens Settings. Press it again to go back.
- The **picture next to the gear** is your account. Press it to switch or add accounts.

## Download

Get the newest version from the [Releases page](../../releases).

| Device | File |
|---|---|
| Windows 10 / 11 | `VSChecker-Setup.exe` |
| Android 6 or newer | `VSChecker.apk` |

### Windows

1. Run `VSChecker-Setup.exe`.
2. Windows may show **"Windows protected your PC"**. That is because the app is not signed with a paid certificate. Click **More info**, then **Run anyway**.
3. VSChecker is added to your Start menu and desktop. To remove it later, use **Settings → Apps** like any other program.

### Android

1. Download `VSChecker.apk` on your phone and open it.
2. Allow your browser or file app to **install unknown apps** when Android asks.
3. Play Protect may warn that the app is from an unknown developer. Tap **Install anyway**.

### Updates

When a new version is out, the app asks when you open it. Press **Update now** and it downloads and installs itself, keeping your login, wishlist and settings, or press **Later**. Some important updates can't be skipped.

After an update, the app offers to show you what's new. You can see it again anytime under **Settings → About → What's new**, and check for updates yourself with **Check for updates**.

> [!NOTE]
> **Coming from version 2.x?** VSChecker started over at version 1.0.0, so 2.x won't update to it by itself. Install 1.0.0 by hand once. On Windows, just run the new installer: your login and wishlist stay. On Android, uninstall the old app first, then install the new one and log in again. Your wishlist comes back through sync. From then on, updates are automatic again.

## Logging in

**On Android:** tap **Log in with Riot** and sign in on Riot's own login page. That's it.

**On Windows**, the app needs your Riot login cookie, called `ssid`. You only do this once:

1. In the app, click **Open the Riot login page** and sign in with **Stay signed in** ticked. A "page not found" page afterwards is normal.
2. Press **F12**, open **Application** (**Storage** in Firefox), then **Cookies** and `https://auth.riotgames.com`.
3. Copy the value of the cookie named `ssid` and paste it into the app.

<img width="1151" height="754" alt="image" src="https://github.com/user-attachments/assets/e6e43011-99b0-4f8a-ad3e-ae1dcf459d4b" />


> [!WARNING]
> Your `ssid` works like a password for your Riot account. Never share it with anyone. VSChecker stores it only locally on your own device, encrypted, and only ever sends it to Riot. It is never uploaded anywhere else, not even to the VSChecker sync server.

If Riot doesn't accept the `ssid`, log out on playvalorant.com, log in again and copy a fresh one. If it still fails, try a different browser. Some Chrome setups don't keep the cookie.

**More accounts:** press your account picture next to the gear, then **+ Add new account**, and log in the same way.

## The 2D replay

Open **Match history**, press a match, then **Watch 2D replay**.

- Your team is teal, the enemy team is red, and you have a white ring. The small arrow on each player shows where they're looking.
- Pick a round, press play, or drag the timeline. Speed can be 1x, 2x or 4x. On PC, **Space** plays and pauses and the **arrow keys** jump 5 seconds.
- The side panel shows who won each round, what everyone bought, and the killfeed. Press a kill to jump to it.

Riot only saves where players are at kills, plants and defuses. Those positions are exact. In between, the app has players walk the shortest way around the walls, so that part is an estimate. The replay is for round-based modes, not Deathmatch, Team Deathmatch or Escalation.

## Wishlist alerts

**Phone notifications (Android):** turn on **Settings → Notifications → Nightly wishlist check**. A few minutes after the shop resets, the app checks your shop and notifies you if a wishlisted skin is in it. If notifications arrive late, set VSChecker's battery usage to **Unrestricted** in your phone's settings.

**Discord:**

1. In your Discord server: **Server Settings → Integrations → Webhooks → New Webhook**, then **Copy Webhook URL**.
2. In VSChecker: **Settings → Discord**, paste the link and click **Save**.
3. Optional: paste your Discord user ID under **Mention me** to get pinged. Turn on Developer Mode in Discord, right-click your name and choose **Copy User ID**.
4. Click **Send test message** to check it works.

<img width="1259" height="317" alt="image" src="https://github.com/user-attachments/assets/a4276672-78b9-45ff-abec-80034d99e65f" />


**Windows:** turn on **Settings → Windows → Open on Windows startup** to have your shop checked every time you start your PC.

## Wishlist sync

Hearts you tap on one device show up on your other devices when you log in with the same Riot account. Nothing to set up.

- Changes are sent 30 seconds after your last tap, or when you close or leave the app.
- Without internet, everything keeps working and the changes are sent later.
- **Settings → Wishlist sync** shows whether you're synced, and has a **Sync now** button.

Your wishlist is stored under an anonymous code, never your name or login. See the [privacy note](PRIVACY.md).

<img width="1150" height="1348" alt="image" src="https://github.com/user-attachments/assets/e3cdf9c4-93e4-4958-afe5-ab067be1c4ba" />


## Is this safe to use?

- VSChecker uses the same unofficial connection to Riot's servers as other shop and stats apps. Riot does not officially support it, and it can stop working whenever Riot changes something.
- Viewing your shop and stats is read-only. **Changing your loadout from outside the game is a grey area.** Use it at your own risk.
- Your login stays on your device, encrypted, and is only sent to Riot. See the [privacy note](PRIVACY.md) for everything the app stores and sends.

## Problems?

| Problem | Try this |
|---|---|
| "Your saved Riot login has expired" | Log in again. Riot signs out old logins now and then. |
| The shop doesn't load | Check your internet, then log out and in again. |
| Stats say Riot is busy or "too many requests" | Riot limits how fast match history can be loaded. Wait a minute and open the mode again. |
| The app flickers or parts of it go black | Turn off **Settings → Performance → Graphics acceleration** and press **Restart now**. |
| Windows Defender removed the update | It's a false alarm on unsigned apps. Download `VSChecker-Setup.exe` from the [Releases page](../../releases) and run it yourself. |
| A Discord message never came | Use **Send test message** in Settings. If the webhook was deleted in Discord, link a new one. |
| Android notifications come late | Set the app's battery usage to **Unrestricted**. |
| Sync says "Could not sync" | Your wishlist is still saved on the device. Press **Sync now** later. |

Still stuck? [Open an issue](../../issues) with the error text the app shows. **Never post your `ssid`.**

## Credits

- Skin pictures, videos, names, maps and agent icons come from [valorant-api.com](https://valorant-api.com).
- Made by Pleiades & Andii / Andemanden (assisted with Claude).

## License

MIT. See [LICENSE](LICENSE).

---

VSChecker isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
