# XIVExp

## 0.3.9

- **Fixed**: with "Hide Blizzard's XP bar" on, Blizzard's XP bar could still show after logging in or reloading, until Edit Mode or XIVExp's settings were opened. It's hidden again after every loading screen, and whenever Blizzard's XP or reputation bar shows.

## 0.3.8

- **Type where it goes**: the Layout page has a Position row, x and y of the bar's middle from the middle of the screen (right and up are +). Type a number and press Enter, or use - and + (shift-click for 10); the numbers follow along while you drag. Every number in the settings can be typed now as well as stepped with - and +: click it, type, press Enter (Escape puts it back).

- **Fixed**: XP an hour missed the end of a level when you levelled up.
- **Lighter**: Blizzard's XP and reputation bars are left completely alone unless you hide them, and the quest log is walked only while finished quests' XP shows (on the bar or in the info text).

- **What's new box**: the first login after an update shows what changed since the version you last played, in a box you close with Escape (one box for every Frog Wizard addon that updated); with the gamepad interface on, one line in chat instead ("XIVExp updated to 0.3.8 - what's new: /xivexp"). The settings have a new What's new page with this version's notes and the two before, and XIVExp's page in Options > AddOns shows this version's. Nothing on a new install, and in a fight it waits until it's over.

## 0.3.7

- Shared code (FrogLib 1.24.0): kill messages are read with FrogLib's Util.Pattern, where XIVExp had its own copy; languages that number their values (%1$s) are read too.

## 0.3.6

- Less work: the quest log is walked once after a burst of changes, the clock only ticks while the bar shows, and kill messages make no tables.
- Shared code (FrogLib 1.12.0): see its notes for the rest of what's fixed.

## 0.3.5

- Options > AddOns with the gamepad interface: the Frog Wizard pages no longer upset the game's gamepad navigation (which could bring up errors on opening the settings). From FrogLib 1.5.0.

## 0.3.4

- Settings: a dropdown shows the current choice afresh whenever its page opens, and shift-clicking + or - moves ten steps at once. The settings controls now come from FrogLib, shared with Frog Wizard's other add-ons.
- Where you drag it is now kept only in its own settings, not also in the game's layout file, so the two can't disagree about where it goes.

## 0.3.3

### Fixes
- An experience message the game hides from add-ons no longer causes an error, and neither does being at the level cap when the game hides that.
- Text with more than six words now keeps updating (it stopped).

### Under the hood
- Text templates and the text's light tint are FrogLib's, shared with the other Frog Wizard add-ons.

## 0.3.2

### Under the hood
- Shares its options page and its texture and font lists with the other Frog Wizard add-ons (one copy of the code, so a fix reaches them all at once). Nothing changes in how it looks or works.

## 0.3.1

### Options
- Listed with the rest of Frog Wizard's add-ons: under a "Frog Wizard" heading in the AddOn list, and in its own "Frog Wizard" section of Options > AddOns, whose page lists them all with a button to each one's settings.

## 0.3.0

### Leveling info
- New text on the right under the bar, "14 kills   1h 20m" by default: how many kills to level (from your last few kills, rested bonus included) and how long to level at your pace this session. Change it on the Text tab with the words tolevel, perhour (XP an hour), eta and quests (XP in finished quests you haven't handed in), or leave it empty to hide it.
- XP waiting in finished quests shows on the bar too, as an orange stretch after your XP (like rested XP in blue), so you can see how far handing them in takes you. It can be turned off or recoloured on the Text tab.

### Fixes
- Fixed a "file not found" font error after EllesmereUI is turned off or removed while its font (Expressway) is chosen. The game's standard font is used until you pick another.

## 0.2.1

- No changes in the game. From this version, releases are published automatically to CurseForge as well as GitHub.

## 0.2.0

### Reputation
- The reputation you watch ("Show as Experience Bar" in the Reputation tab) gets its own gauge above the XP bar, with the faction's initials, your standing and your progress: "AD Friendly 2,400/6,000". It's coloured by standing, and at Exalted shows only the faction and standing.
- At max level with "Hide at max level" on, it takes the XP bar's place.
- New Reputation tab in the settings: turn it off, change its text (words: short, name, standing, value, max, percent) or give it a fixed colour.

### Blizzard's bars
- Blizzard's XP bar is now hidden, and so is its reputation bar while XIVExp shows yours. Each has its own setting to bring it back. The space they took stays empty.

## 0.1.2

### Options
- Now listed in the game's Options > AddOns, with a button that opens its settings and a list of its slash commands.

### Fixes
- Fixed a "forbidden object" error that could appear when status-effect text updated in restricted content (for example in combat).
