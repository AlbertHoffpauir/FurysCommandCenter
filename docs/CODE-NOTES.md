# Fury's Command Center: code notes

Longer explanations of how the code works. They used to sit in the code as comments;
the code keeps a short line and the full text lives here. Grouped by file, in file order.

## Bridge.lua

Above `local CC = FurysCommandCenter`:

```text
The Bridge: the first tab of the Command Center window. One screen for "what needs
me, what is coming".
  Vitals       gold, bag, bank, and the time left to the daily reset, the weekly reset and the
               guild trader change, in words.
  Needs you    every tile of every Fury addon that has something, most urgent first (Urgent,
               To do: a word and an icon of its own each, never color alone), with a button
               that does the next step. Under it, "Good to know": the tiles that only report.
  Coming up    everything on a clock in the next 7 days, soonest first.
  Since you last looked   one line at the bottom, from the inbox.
Nothing here is worked out while the window is closed. While it is open the numbers follow the
strip's count (every few seconds); research timers are read at most once a minute.

For Fury addons:
  a tile may carry   action = { name = "Review", run = function() end, tip = "..." }
                     the button on its Needs you row (default: "Open", the tile's own open;
                     name may be a function returning the words; without run, the tile's open)
  FurysCommandCenter:RegisterTimeline({ id, addon, list = function() return {
      { at = <timestamp>, text = "Raffle ends", sub = "nUber", open = function() end }, ... } end })
```

## Builtin.lua

Above `local CC = FurysCommandCenter`:

```text
Built-in tiles: things worth knowing that need no other addon. They sit on the
Command Center's own card and all start turned off: pick the ones you want in Settings >
Addons > Fury's Command Center. Each reads the game directly, for the character you are on, and is cheap to count.

A built-in tile that another Fury addon already covers is left out while that addon is
installed (bag space: Inventory Toolset; riding and skill points: Character Toolset), so the
same thing never shows twice.
```

## FurysCommandCenter.lua

Above `FurysCommandCenter = {}`:

```text
Fury's Command Center: one place for all of Fury's addons.

  The strip   a small bar of icons you can drag anywhere: one button per Fury addon and one
              tile per thing worth knowing (pending applications, open writs...), each with a
              count. An addon with a tile on the strip is reached through its tiles; an addon
              with none gets a plain button. Left-click opens, right-click opens that addon's
              settings, Shift+click gives a menu. Sorted by addon name. Hides in combat.
  The view    a window with a card per Fury addon (its tiles, Open and Settings) and the other
              Fury addons you could add, and the inbox (/fury). Settings: Settings > Addons.

Each Fury addon puts itself and its own tiles here with the calls below, so this addon never
names any of them:

  FurysCommandCenter:RegisterAddon({ name, glyph, open, settings, about, order })
  FurysCommandCenter:RegisterTile({ id, addon, name, glyph, essential, count, open, tip, order })
  FurysCommandCenter:Changed(id)      -- count one tile again now (nil: every tile)
  FurysCommandCenter:Post({ addon, text, level, open })   -- a message for the inbox (Inbox.lua)
  FurysCommandCenter:AddonLast(name)   -- sit below the other addons on the Addons tab
  FurysCommandCenter:RegisterTimeline({ id, addon, list })  -- things on a clock, for the Bridge (Bridge.lua)

See README.md, "For addon authors", for every field.
```

Above `function CC:RegisterAddon(entry)`:

```text
Called by each Fury addon once while it loads.
  name      the addon's full name, "Fury's Something" (also its key here)
  glyph     its icon, a "..._up.dds" texture ("..._over.dds" is used on hover when it exists)
  open      function that opens its main window
  settings  function that opens its settings (optional)
  about     one line on what it does, shown on its card (optional)
  order     no longer used: addons are sorted by name (kept so older calls still work)
(`builtin` marks the Command Center's own card: it gets no plain button on the strip, and its
card lists only the tiles you turned on.)
An entry may carry `menu`, a function returning { { "words", function }, ... }: its own
choices in its strip icon's right-click menu (right-click then shows that menu, settings in it).
```

Above `function CC:RegisterTile(tile)`:

```text
Called by a Fury addon for each tile it offers, while it loads (or later).
  id         a unique key, by custom "<AddonFolder>.<what>", e.g. "FurysSomething.pending"
  addon      the `name` the addon registered with
  name       short words for the hover text and the settings, e.g. "Pending applications"
  glyph      the tile's icon (default: the addon's)
  essential  true: on the strip on a new install. Otherwise the tile starts turned off.
  count      function returning (number, level): the number on the tile (0 or nil: nothing to
             do, the tile goes dim) and how urgent it is, "bad", "warn" (default) or "good"
  open       function run on left-click (default: the addon's open). Open the view that
             matches the tile, since the tile is also the addon's way in from the strip.
  line       function returning the words for this tile's status line on the addon's card,
             e.g. "2 pending applications (nUber 2)" (optional, default "<name>")
  menu       function returning extra choices for the tile's Shift+click menu, { { "words", function }, ... }
             (optional), e.g. one per guild
  tip        text or function returning text, shown under the name on hover (optional)
  glow       function returning true while the tile's strip icon should glow softly (optional), e.g. someone on a waiting list is online. Use it for things you
             can act on right now; the number and its words still say what it is.
  order      where it sits among the addon's tiles, lower first (optional)
```

Above `local TITLE_ICON, TITLE_GAP = 30, 2`:

```text
The other Fury addons in a window's title bar, the same call and options as Fury's Addons
Menu's TitleIcons, so the shared LibFury can use either: a row of small icons between the
window's name and its version, built the first time the window shows.
  [glyph] Title  [icons]  v1.2.3  [Start here]  . . .  [search]  [gear]  [X]
opts: skip (the calling addon's name), label (title label), version (version label),
      rightOf (leftmost control on the right of the title bar), reserve (extra room to keep
      free left of rightOf), start (the Start here button; default the child "StartHere").
```

## Inbox.lua

Above `local CC = FurysCommandCenter`:

```text
The inbox: one-off messages from Fury's addons, the things that happened while you
weren't looking ("Auto-demoted @Someone in Guild", "Research done on Vexating"). Tiles count
what needs you now; the inbox keeps what happened. Starts turned off: until you turn it on in
Settings > Addons > Fury's Command Center, messages are not kept at all.

  FurysCommandCenter:Post({ addon, text, level, open })
    addon  the name the addon registered with (its icon and name show with the message)
    text   one line, plain words (color codes are taken out)
    level  "bad", "warn" (default) or "good": the color of the message
    open   function run when the message is clicked (this session only; after a reload a
           click opens the addon)

Messages are kept on this PC (saved with the strip's settings), newest first, at most
MAX_KEPT and for KEEP_DAYS days. The same text from the same addon within SAME_GAP seconds is
kept once. The unread number shows on the strip's Command Center icon and on the Inbox tab.
```

## Settings.lua

Above `local NOTE_FIRST = GetString(SI_FURYSCOMMANDCENTER_THIS_GUIDE_TAKES_ABOUT_TWO_MINUTES)`:

```text
Start here in LibFury's guide window (opts.dots, T.Guide): short steps, one big idea each, at most six real
switches with a plain line under each (hint), and a recap with three things to remember on the last step. It opens
with the window the first time on a new install, with the Start here button, the settings page and /fury start.
Every switch reads and writes the same saved setting as the settings page; nothing turns itself on, and (suggested)
is only a word. T.Guide is made with the theme, so the file-level G is filled in when the guide is first shown.
It is built when first shown, so every Fury addon and its tiles are known. The strip and each addon's essential
tiles are on at install; the last step has a status line instead of the recap list.
```

## Strip.lua

Above `local CC = FurysCommandCenter`:

```text
The strip: a small bar you can drag anywhere, as a row or a column.
  [grip] [Command Center] | [each Fury addon, by name: its tiles, or a plain button if none show]
A tile is also its addon's launcher: left-click opens the addon at what the tile counts,
right-click opens the addon's settings, Shift+click gives a menu. Plain buttons work the same.
Tiles show a number; a tile with nothing to show goes dim (or away, if the player asked).
Hidden in combat.
Nothing is counted while the strip is out of sight (in combat, in menus), and it is
counted the moment it comes back. A button's click and hover code is set once, when the button
is made, and its number is only redrawn when it changes.
```

Above `local GLOW_MS = 1300`:

```text
A soft light that slowly fades in and out around an icon whose tile
asks for it (tile.glow, e.g. Guild Toolset anniversaries while someone on the list is online).
One small game animation, made the first time it's needed, and stopped whenever the tile
stops asking, the icon leaves the strip, or the strip goes out of sight.
```

Above `local stepping = false`:

```text
The strip's first counts are worked out one
icon per step after it is built, not all in the frame the world shows. While that runs, the
regular counting waits.
Every layout counts in steps, not only the first. Each addon that registers a
tile when the world shows lays the strip out again, and those layouts counted every icon at
once (1.3 s in the frame the world shows). A newer layout ends the older run (run number).
```

Above `local PASS_TICK, PASS_STEP = 250, 3`:

```text
The timer itself only runs while the strip or the window is on screen. Before, it
kept ticking every 3 seconds while both were hidden and only skipped the counting.
The regular count went through every tile
of every addon in one frame, every 3 seconds and each time the strip came back on screen (the
end of a fight, closing the map or a menu). It goes round in small steps now: a pass starts
every 3 seconds and counts PASS_STEP tiles each quarter second, so no frame carries them all
and a number is still only a few seconds old. A count somebody asks for (CC.Recount, a click,
a setting) is still done at once.
```

## StripButtons.lua

Above `local function BuiltinEntry()`:

```text
With the inbox on, the Command Center's own icon shows how many messages are unread,
and a left-click opens the Inbox tab while there are any.
On the grouped strip the Command Center has this one icon only. It also counts the
Command Center's own lines that need you (bag, repair, weapon charge, mail), with the ring and
"!" when one is urgent, as the other addons' icons do.
```

## StripFlyout.lua

Above `local BUILTIN_GLYPH = "EsoUI/Art/MainMenu/menuBar_character_up.dds"   -- the Command Center's own ti`:

```text
The grouped strip (Settings > Addons > Fury's Command Center > The strip > "One icon
per addon"; off until turned on). One icon per Fury addon with the number of its lines that
need you (the same lines as the Bridge's "Needs you", whether or not their tile is on the
strip). An addon with something urgent gets a ring and a "!", so it never depends on color.
Hovering an icon lists that addon's lines, each with its button.
```

## View.lua

Two files: View.lua is the window with the Bridge and Addons tabs, ViewInbox.lua is the Inbox tab.

Above `local CC = FurysCommandCenter`:

```text
The view (/fury): the Command Center's window, in three tabs. Its settings are on its page in
Settings > Addons (Settings.lua, the old Settings tab is gone).
  Bridge    (Bridge.lua) what needs you, most urgent first, and what is coming up.
  Addons    a card per installed Fury addon: what it does, its tiles with their numbers,
            Open and Settings. Then a card for each Fury addon you don't have yet, with a
            button to its ESOUI page (this is where "More from Fury" lives now).
  Inbox messages from Fury's addons, newest first, once the inbox is turned on.
```

Above `local INBOX_PREWARM = 30`:

```text
The window, the Bridge, the inbox rows and the addon cards are made ahead of
time, a step at a time, once you stand idle after login (LibFury.Prebuild). The window stays
hidden; opening it lays the tab out with what is new then.
Made ahead only when this character opened the window in
the last 7 days (an older LibFury makes it ahead every time). Two jobs
with one key: noteOpen() notes the opening and builds the window only; the tabs fill in as
before. Before the Bridge is laid out, every tile is counted once, one tile per step, so the
first (heaviest) counts no longer share one frame.
```

Above `function CC.RefreshCards()`:

```text
The Addons tab's numbers again (every few seconds while the strip counts).
Only the numbers are gone over, and only what changed is redrawn. The whole tab is laid
out again only when a card would gain or lose a line. Before, every card was hidden, rebuilt
and placed again every 3 seconds while the window was open.
```
