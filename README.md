<div align="center">

<img src="images/forevercore-banner.png" alt="ForeverCore - Trade Prince's Treasures" width="860">

# Trade Prince's Treasures

**An in-game shop paid with points you earn by playing.**

![Status](https://img.shields.io/badge/status-beta-E9B95C)
![For](https://img.shields.io/badge/for-ForeverCore-0078D6)
![License](https://img.shields.io/badge/license-GPL--2.0-8E6CC8)

</div>

Uses the client's own Store window. **There is no payment with real money, on purpose.**

An optional module for [ForeverCore](https://github.com/Karrz1/ForeverCore), a server for WoW Forever.

## What it does

| | | |
|---|---|---|
| 🏆 | **Earn points** | Daily bonus, time played, levels, bosses and achievements, each with its own value |
| 🏷️ | **Sales** | Discounts for the whole shop or single products |
| ⏰ | **Limited offers** | Dates, limits per account or day, and a minimum level |
| 🎟️ | **Vouchers** | Codes with a number of uses and an end date |
| 🎁 | **Gifts** | Players can give points to each other, if the server allows it |
| 📊 | **History** | Players see their points, the owner sees the last 30 days |

## Commands

| Command | Who | Effect |
|---|---|---|
| `.shop mine` | players | points, and how to earn more |
| `.shop history` | players | the last ten entries |
| `.shop redeem <code>` | players | uses a voucher |
| `.shop gift <character> <points>` | players | gives points away |
| `.shop voucher <points> [uses] [days] [code]` | game masters | makes a voucher |
| `.shop stats` | game masters | the last 30 days |

## What it needs

- A ForeverCore source with the small core hooks of this module, until ForeverCore includes them: [ingame-shop](https://github.com/OxideGer/ForeverCore/tree/hooks/ingame-shop)
- Optional for players: the client add-on [ForeverCore-Hub](https://github.com/OxideGer/ForeverCore-Hub), 0.3.0 beta or newer

## Install

1. In your ForeverCore source folder, get the module:

   ```
   git clone https://github.com/OxideGer/ForeverCore-IngameShop.git src/modules/IngameShop
   ```

2. Configure with the module and build the worldserver:

   ```
   cmake -DBUILD_INGAME_SHOP=1 ...
   ```

3. In `worldserver.conf.d`, rename `ingame_shop.conf.dist` to `ingame_shop.conf` and set:

   ```ini
   IngameShop.Enable = 1
   ```

Copy the folder `sql` of this repository into the ForeverCore source, so the updater finds it. The module creates its own tables. The SQL file adds 42 example products and is optional.

## State

Played on a beta server with the game client, as part of the core branch. This standalone version was started on a test server, not played yet. Not tested: buying each example product, character transfer, and points from bosses, levels and achievements. The tab in ForeverCore Hub was checked with a simulated client only.

- The core's simple shop also shows the example products, but without their limits and discounts

## More details

- [IngameShop](docs/DETAILS.md)

The notes in the module folders come from the ForeverCore source. Where they differ about testing, this page is newer.

## Credits and license

Made by Tempritscher (OxideGer) with the help of Claude Code.

Licensed under the [GNU General Public License, version 2](LICENSE), like TrinityCore and ForeverCore.

<sub>An unofficial fan project. Not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment, Inc.</sub>
