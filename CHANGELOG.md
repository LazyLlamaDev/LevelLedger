# Changelog

## v0.2.7
- Checked against the new WoW Forever client build (1.60.1.71346); Interface stays 16001.

## v0.2.6
- Checked against the new WoW Forever client build (1.60.1.71309); Interface stays 16001.
- Fix: characters no longer show up twice (e.g. "Kapitalisten" next to "Kapitalisten-Realm"). The WoW Forever client sometimes reports no realm name; Level Ledger now remembers your realm and never saves a character without it.
- Existing duplicates are merged automatically on login: time, XP, kills, quests and deaths are added together, /played per level keeps the right total.
- The character dropdown shows just the character name, without the realm (the realm is only added when two characters share a name).

## v0.2.5
- Checked against the new WoW Forever client build (1.60.1.71139); Interface stays 16001.
- Fixed a Lua error on WoW Forever when the game hides your AFK, combat or movement state from addons ("attempt to perform boolean test on a secret boolean value"). A hidden state now counts as not active, so that second falls into the next activity.

## v0.2.4
- Fixed a Lua error on WoW Forever when the game hides a chat message from addons ("attempt to index local 'msg' (a secret string value)"). Hidden XP messages are skipped.

## v0.2.3
- Checked against the new WoW Forever client build (1.60.1.70790); Interface stays 16001.

## v0.2.2
- Checked against the new WoW Forever client build (1.60.1.70755); Interface stays 16001.

## v0.2.1
- Also released for Retail, Classic Era, Anniversary and Mists Classic.
- Quest names are found on Classic clients too.

## v0.2.0
- Checked against the live WoW Forever 1.60.1 client; Interface stays 16001.
- Fix: quest names in the XP breakdown now resolve correctly when the quest window title isn't available (uses `C_QuestLog.GetTitleForQuestID`; the old call doesn't exist on Forever).

## v0.1.0 — first public beta
- First public beta for WoW Forever (Interface 16001).
- Time per level and zone, split by activity: on foot, mounted, flight path, swimming, standing, combat, AFK, dead/ghost, town (vendor, mailbox, auction house, bank, trainer, flight master), crafting, gathering, eating and drinking.
- XP per level and zone from quests, mob kills (with rested and group bonus shown apart) and exploration, plus XP per hour.
- Dashboard with tiles (time, XP, XP/hour, kills, quests, deaths), bar and line charts, filters, click-to-drill and a one-click character overview.
- Death log with a 15-second health recap, your target, and the cooldowns and healing potions you still had ready.
- All characters on your account in one dropdown. Minimap button. `/ledger`, `/levelledger`, `/ll`.
- All data stays local; nothing is sent anywhere.
