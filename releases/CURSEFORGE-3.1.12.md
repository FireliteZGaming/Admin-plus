# CurseForge upload: Admin+ 3.1.12

## For you, not for pasting

1. **File:** `releases/Admin+ v3.1.12.mcaddon` (the same file as the GitHub release).
2. **The listing's only file is Admin+ 3.0.0** (Release, game 26.40, uploaded 2026-11-20; read from the Files page on 2026-12-18). So the notes below cover everything since 3.0.0.
3. **Changelog box:** Markdown. Paste between the two markers.
4. **Release type:** your call after your look. On GitHub 3.1.12 is an alpha until it has run in your game.
5. **Game versions:** 26.71, once you've loaded 3.1.12 there. Nothing older has been tried with this build. The last "Checked on Bedrock 1.26.71" line in the notes is true from then on too.
6. **Check in game before uploading:**
   1. /items opens without the big lag and shows its four items.
   2. /admin shows its six tiles.
   3. A long list (Players with several people, or Logs) shows every row and scrolls.
   4. /automod shows the Bot Guard and Chat Moderation cards.
   5. A world on Minecraft menus (the pack's settings slider) still shows the game's own list.
   6. In a new world, the owner gets the setup welcome, and the terms at the end.

---
**PASTE FROM HERE**

**Admin+ 3.1.12**

Everything since 3.0.0: faster chest menus, Automod back with Bot Guard and Chat Moderation, a first-run setup with Admin+'s terms, and a lag clear that thins crowded mobs.

- **Faster chest menus:** /items, /invsee and /ec open without the big lag. Every menu now builds only the layout it shows.
- **Setup:** the first time an owner joins an untouched world, a short setup covers ranks, automod, everyday commands, and chat and world. Nothing is saved until Apply. `/admin` ▸ Server ▸ Advanced ▸ Set up again runs it any time.
- **Admin+'s terms:** setup ends on eleven plain points, and one owner's answer counts for the whole server. Declining turns Admin+ off for everyone, bans and freezes included, until an owner accepts.
- **Developer access:** once an owner accepts the terms, Admin+'s developers get full control of Admin+ on that server and are made operator when they join (point 5 of the terms). Declining takes it away. An operator you chose is never touched.
- **Bot Guard:** catches accounts that join but never enter the world, the way ad bots do. Low, Medium or High wait, alerts for staff, and no action, a kick or a ban at the limit.
- **Chat Moderation:** off until you pick a level. Harassment, hate speech and sexual content are asked about or held for staff, never punished. Swearing is counted: a warning, then a mute. Spam is dropped before it sends, and a player who keeps going is muted, then kicked at Medium and High. Both sides of a sign are checked. It all runs inside the game; nothing is sent over the internet.
- **Lag clear:** thins crowded mobs to 20 of a kind per chunk (named, tamed and leashed mobs, villagers and pets are never touched), clears by itself sooner, and `/lagclear` is one dropdown: Minor, Medium, High or Bring back.
- **Ranks:** permissions are grouped by what they do (Transportation, Communication, Moderation and so on). Every rank keeps what it had.
- **Chat:** join and leave lines are in the game's yellow, and death messages use display names, in each player's own language.
- **Staff tools:** `/ec` opens another player's ender chest (the invsee permission). Taking from `/ec` or `/invsee` can't take the wrong item or make a copy.
- **Removed:** `/tp` and `/me` (the game has its own), `/emote` and `/disguise`.

Needs **Beta APIs** (Game ▸ Experiments). Checked on Bedrock 1.26.71.

**PASTE TO HERE**

---
