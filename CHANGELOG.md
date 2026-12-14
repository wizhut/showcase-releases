# Changelog

## 1.4.0 (2026-12-14)

Free games: a new toolbar button lists what the stores are giving away to keep and claims it without leaving Showcase. Epic's weekly free games (free now, and the next ones announced), GOG's giveaway when its home page shows one, and the games Amazon gives Prime members on gaming.amazon.com. Claim opens the game's own store page in Showcase's browser and presses the claim button for you; signing in and any 'are you human' check stay yours. It only presses a button that claims a free game, never one that buys or subscribes. Each game says where you already own it, and a game Amazon hands out as a code for another store shows the code with Copy code.

## 1.3.3 (2026-12-07)

Steam stays signed in. Steam's sign-in token lasts about a day; when it has run out but you're still signed in to Steam, Showcase now renews the store session itself, as Steam's own store pages do, instead of asking you to sign in again.

## 1.3.2 (2026-12-07)

Steam syncs again. Since late October Steam no longer hands its sign-in token out where Showcase asked for it, so every Steam sync failed with 'Your Steam sign-in has expired' and signing in again got stuck on Steam's store page. Showcase now reads the token from the store's sign-in cookie. If Accounts shows Steam as signed out, sign in once more; a Web API key was never affected.

## 1.3.1 (2026-10-27)

Fixes for 1.3.0. In a country with no English PlayStation Store (Germany, France, Japan and others), PlayStation games were priced in US dollars and left off the collection-value card; Showcase now reads the country's own store. Change poster no longer offers Steam soundtracks, DLC or tools, or GOG games unrelated to the search. The collection-value card's footer fits on one line.

## 1.3.0 (2026-10-27)

Two new brag cards in Stats: your rarest achievements (choose the six it shows), and what your collection costs at today's store prices on Steam, GOG, Epic, PlayStation and Nintendo. Right-click a game and choose Change poster to pick a better one from its stores, SteamGridDB or a file of your own; with a free SteamGridDB key, games with only square art or none get full-size posters automatically. The library bar's filters are icons now, plus a No art filter for the games still showing a Showcase cover. Also: Nintendo syncs again after Nintendo changed its purchase history page, Epic covers are shown whole, Steam achievements that share an icon are matched by name, and What's new shows an update's notes and date inside Showcase.

## 1.2.0 (2026-10-17)

Right-click a game and choose Refresh metadata to fetch its title, art, platforms and achievements from its store again. A New filter shows the games that appeared in your library in the last 15 days. Newer Steam games now get their real covers, and a game with no art at all gets a Showcase cover with its title. Stats shows your achievements as a grid of games: open one for its achievements as cards, rarest first. Also: an Installed filter, Add game picks a platform from your signed-in stores, the sync menu lists only signed-in stores, calmer sync status and smoother filtering. Xbox is held back for now: Xbox Live stopped accepting the sign-in Showcase used.

## 1.1.0 (2026-10-06)

Showcase now keeps itself up to date: when a new version is out, it offers to install it (About has Check for updates). Also: platform logos throughout, physical copies counted with their console's platform, glossy posters, smarter matching of the same game across stores, a screenshot viewer, and your unlocked achievements per game on the Stats page.
