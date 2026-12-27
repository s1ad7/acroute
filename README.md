<p align="center">
  <img src="images/check.gif" width="900" alt="ACRoute checking direct and relay routes for VALORANT">
</p>

<h1 align="center">ACRoute</h1>

<p align="center">
  Lower ping in VALORANT by sending only the game through your own relay.<br>
  It measures first, and tells you plainly when the relay does not help.
</p>

<p align="center">
  <a href="https://github.com/s1ad7/acroute/releases/latest"><b>Download for Windows</b></a>
</p>

---

## Real result

Measured on Orange Maroc fiber, Casablanca, December 2026. These are VALORANT's own lobby pings, the same numbers as the in game server list.

| Server | Direct | Through ACRoute | Change |
|---|---|---|---|
| Paris | 67 ms | **47 ms** | 20 ms faster |
| Frankfurt | 74 ms | **54 ms** | 20 ms faster |
| London | 73 ms | **55 ms** | 18 ms faster |
| Madrid | 53 ms | 74 ms | slower, ACRoute says so |

The problem was not the line. The internet provider hands traffic to Riot's own network over a slow route. A relay in Paris takes a better road into Riot's network, so the game gets there faster.

## It tells you when it does not help

<p align="center">
  <img src="images/pubg.png" width="900" alt="ACRoute showing that the direct route is better for PUBG">
</p>

PUBG runs on Amazon's network, and the same connection already reaches it well. ACRoute measures that and recommends playing direct. You only use the relay where it actually wins.

## How it works

1. **Check.** ACRoute compares your direct route with the route through the relay, server by server. For VALORANT it reads the real lobby pings the game writes to its own log. For PUBG it measures Amazon's servers directly.
2. **Play.** Press Launch. ACRoute connects the relay, starts the game, and disconnects when you close it.
3. **Only the game goes through.** Browser, downloads, Discord and everything else stay on your normal connection. Only the game's addresses use the relay.

<p align="center">
  <img src="images/home.png" width="900" alt="ACRoute home screen with route and server list">
</p>

## Install

1. Download `ACRoute_x.y.z_x64-setup.exe` from [Releases](https://github.com/s1ad7/acroute/releases/latest).
2. Windows may show "Windows protected your PC" because the app is new and not signed yet. Click **More info**, then **Run anyway**.
3. One admin prompt. The installer sets up the app, a small background service, and WireGuard if you do not have it.
4. Open ACRoute and paste the invite code you got from the relay owner.

<p align="center">
  <img src="images/join.png" width="700" alt="Join your relay screen">
</p>

ACRoute updates itself. When a new version is ready it asks once, never during a game.

<p align="center">
  <img src="images/update.png" width="700" alt="Update card">
</p>

## Safe with anti cheat

- ACRoute never touches the game: no injection, no memory reading, no modified files. It starts the game through the normal launcher.
- The relay is a standard WireGuard tunnel, the same kind of connection as any VPN.
- It reads VALORANT's log file, a text file in your user folder, the same way tracker apps do.
- No region change: the relay is in Paris, inside the EU region.

## Privacy

- Only game traffic uses the relay. Nothing else leaves through it.
- Sharing results is off unless you turn it on. When on, ACRoute sends your internet provider's name and the ping numbers. Your address is never stored.
- No accounts, no ads, no tracking.

## Status

Early version, used by a small group of players in Morocco. Invite only for now. Supported games: VALORANT and PUBG. Windows 10 and 11, 64 bit.

---

<p align="center">Made by <a href="https://github.com/s1ad7">s1ad7</a></p>
