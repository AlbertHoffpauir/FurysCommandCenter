# Changelog

## 1.0.12
A new look, same colors. Nothing new to turn on.
- **12 or 24-hour clock.** Command Center settings > Dates and times: one box that sets how every Fury addon writes a time (3:05 PM or 15:05). Starts on the 12-hour clock.
- **Its own icon:** a compass, on the strip, in the window and on the settings page.
- **Count badges.** The numbers on the strip sit on a small dark badge, so they read on any icon and any background.
- **Buttons** are flat Fury Night buttons that light up under the mouse, and every text box looks the same: dark, with an edge that turns violet while you type.
- **Hover tips** are drawn in the addon's own colors, in place of the game's tooltip.
- **Confirm pop-ups** are drawn in Fury Night colors: Enter confirms, Esc cancels.
- **Windows fade in** when they open (0.12 seconds).
- **Settings:** the boxes are sorted A to Z, and the page title matches the windows.

## 1.0.11
Same strip, same window, less work for your game. Nothing new to turn on.
- **Rests when you can't see it.** The strip no longer counts its tiles while it is out of sight, in combat or with a menu open. The numbers are brought up to date the moment it comes back.
- **Each tile is asked once.** One pass over the strip and the window used to ask the same tile for its number up to four times, and sorted the list of addons and tiles again every time. Now each tile is asked once and the sorted lists are kept until an addon registers something.
- **Only what changed is redrawn.** A number on the strip, or a line on a card in the window, is only touched when it changes. With the window open, the cards used to be taken down and put back every 3 seconds; now they stay where they are.
- **Gear needs repair, Weapon charge low.** These two built-in tiles now just count. The list of item names is only made when you hover the tile.
- For addon authors: a tile's `count` is called at most once per frame. Call `FurysCommandCenter:Changed(id)` when its number changes and it shows at once, as before.

## 1.0.10
- **One settings page.** The Command Center window's own Settings tab is gone: its gear, `/fury settings`, the strip's menu and the Command Center's own card all open Settings > Addons > Fury's Command Center, where everything is.
- **Needs LibAddonMenu-2.0** now, like every other Fury addon (in Minion, search for LibAddonMenu).
- The daily login reward tile is gone: the game no longer has daily login rewards.

## 1.0.9
- **Fury's Command Center has its own page in Settings > Addons**, like every other Fury addon: the strip (what it shows, when it shows, look), the inbox, the built-in tiles, and a box per Fury addon with its button and tiles. They are the same settings as the window's Settings tab, which stays. `/fury settings` and Settings on the Command Center's own card open the new page. Needs LibAddonMenu-2.0 (in Minion, search for LibAddonMenu); without it the window's Settings tab still has everything.

## 1.0.8
- **Built-in tiles** that need no other addon (all start turned off; pick them in the Settings tab): bag almost full, gear needs repair, weapon charge low, unread mail, daily login reward, and riding lesson ready and skill points to spend (these two only without Fury's Character Tracker, and bag space only without Fury's Inventory Ledger, so nothing shows twice). Once you pick one, they get a card of their own in the window.
- **Inbox** (starts turned off; Settings tab > Inbox, or `/fury inbox`): a new tab that keeps what your Fury addons tell you, newest first, so you can catch up on what happened while you weren't looking. The Command Center's icon on the strip shows how many are unread (click it to read them). Click a line to open it. Kept for 14 days, at most 100.
- For addon authors: `FurysCommandCenter:Post({ addon, text, level, open })` leaves a line in the inbox.

## 1.0.7
- The cards in the Command Center window (`/fury`) are sorted A to Z too, the same order as the strip.

## 1.0.6
- Hover text on the strip starts with the addon's name and what each click does, so a long list (like writs on many characters) can't bury them.

## 1.0.5
- **Tiles are the launchers now.** Left-click a tile to open its addon right where the tile points (the applications tile opens Applications, the bank tile opens Bank alerts, and so on). Right-click opens that addon's settings. Shift+click gives the old menu (the tile's extra choices, take it off the strip, the strip's options).
- **One icon per addon is enough.** An addon with a tile on the strip no longer also gets a plain button. An addon with no tile showing keeps its plain button, which works the same way (left-click opens, right-click settings, Shift+click menu).
- **Sorted by name.** The strip, the window title bars and the Settings tab list Fury's addons A to Z, each addon's tiles together.

## 1.0.4
- **More from Fury** now lists Fury's Tank Tools.

## 1.0.3
- First release.
- The strip: a small bar you can drag anywhere, as a row or a column, with a button per Fury addon and tiles that count what needs you. Left-click opens, right-click gives a menu. Hides in combat.
- The Command Center window (`/fury`): a card per Fury addon, status first, with "All clear" or "N need you", one line per thing it watches, and small Open and Settings links. Then cards for the Fury addons you don't have yet.
- Settings tab: every strip option, and a box for each button and tile.
- `/fury strip`, `/fury settings`, `/fury demo` (test tiles), and two keys under Controls > Keybindings > Fury's Addons.
- Fury addons that still register only with Fury's Addons Menu get a card and a button too.
