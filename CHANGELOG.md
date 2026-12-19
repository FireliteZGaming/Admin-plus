# Changelog

Every version of Admin+, newest first. One section per version, written when the
version is cut rather than reconstructed afterwards.

Versions between 1.4.0 and 1.15.0 were built and played but never published one
at a time — that is why the releases page jumps. From 1.15.0 on, every version
here gets its own tag, its own release and its own build, and nothing ships
without going through `python tools/release.py`.

Releases carry a channel, and it describes how sure we are rather than how big
the change was:

| | |
|---|---|
| **alpha** | the tests pass; the engine has never seen it. GitHub pre-release. |
| **beta** | it ran in a world and did what it should. |
| **release** | it has been played by somebody who did not write it. |

Nothing is renumbered on the way up. An alpha that survives is *promoted* — same
tag, same file, only the claim about it changes.

---

## 3.1.12 — 2026-12-18

**/items, /invsee and /ec open without the big lag: a menu now builds only the lists of the look it is drawn in. GitHub only.**

The user, 2026-12-18, after opening /items on the test build: "the major lag on the items itself when opening seems to be gone". They asked for it as a mandatory update, to go out as soon as it can. First reported on 2026-11-18 ("there is lag when you open /items and /invsee"), five days after Admin+ got its own look.

- **What was slow, as counted.** Every menu carried every way Admin+ can draw one, hidden: six frames holding 14 button lists, and each list has room for its own copy of every button. One button came to 511 interface pieces, where the game's own menu needs 25. /items sends 54 buttons, so it came to about 30,600 pieces and showed none of those frames. A menu of 6 buttons came to about 6,000, which is why it only lagged a little. In 2.10, before the new look, /items was about 4,900.
- **Why 3.1.7 didn't help.** It told the hidden lists to fill only while they show (`"binding_condition": "visible"`). Nobody had measured whether the game waits before it fills them the first time.
- **The change.** The frames stay as they were, but their button lists (14, in 13 places) each sit in an empty list of 0 or 1 whose length is that frame's own title rule, read as a number: `0 + (true or false)`. So a list is made only in the frame that shows. It is all in `Admin+ RP/ui/adminplus_beta.json`; `server_form.json`, the chest and every script are as they were in 3.1.9.
- **Counted, worst case:** /items 30,564 to 4,311 pieces; /ec 39,762 to 4,761; /admin 6,036 to 3,753; a 24-row Admin+ menu 15,234 to 5,268; another add-on's 24-row menu, while Admin+ is on, 15,234 to 3,561. Before Admin+'s own look (2.10), /items came to 4,941.
- **Seen in game, on the 3.1.11 test build (2026-12-17).** /items opened without the big lag. That build kept every other menu on the old way on purpose, to compare the two, so those menus still opened with a slight delay. 3.1.12 builds every Admin+ menu the new way, and that part hasn't been seen in game yet.
- The chest layout (`adminplus_ui.json`) is untouched, and its grids keep their fixed sizes. So is the game's own list, so other add-ons' menus look as they always did.
- Not part of this: settings pages still carry four copies of each field.
- Tests: `tests/look.test.js` works out from the pack's own rules which lists each title makes: only the shown frame's for every Admin+ menu, none for a chest or another add-on's menu, and never more than one of each. 77 suites, all green.
- 3.1.10 and 3.1.11 were test builds and were never released.
- **To check in game:** /admin shows its six tiles, a long list (Players or Logs) shows every row and scrolls, /automod shows its two cards, and a world on Minecraft menus still shows the game's own list.

---

## 3.1.9 — 2026-11-27

**A Dev Team section in Ranks, a permanent Developer tag, /automod in its own look, yellow join and leave lines, and death messages with display names. GitHub only.**

The user, 2026-11-27: "for the developer tag, i want to actually appear in a section called "Dev Team" in ranks, of course this section only appears if the dev is actually in the game ... and you can click the developer tag, and it will give you information about developer rank, developer rank also can't be replaced by any other role either, unless the developer themselves goes into the developer rank (which they can edit themselves) and toggles the perminant toggle off). and then i want a redo for /automod just like bot guard got". Then: "everything in and past /automod should be enhanced to the fullest with simple and cleanness as you see", and: "it shouldn't use color besides the natural yellow for join and leave messages. and nicknames for some reason didn't apply to death messages".

- **Ranks ▸ Dev Team.** While a developer is in the world, Ranks opens on a Dev Team section above In the order, with the Developer rank in it. Tapping it says who wears it (the people who make Admin+, named by gamertag in Admin+'s own code), who is here, what it can do on this server, and that nobody can be given it or have it taken away. A hidden developer doesn't make the section show for anyone else.
- **Permanent.** A rank the server gives a developer no longer replaces their Developer tag: it stays their main tag, with any cosmetic tags after it. Each developer can turn this off for themselves in **Ranks ▸ Dev Team ▸ Developer ▸ Permanent**; off is the rule from before (a rank from the server shows instead). On by default, kept per developer and per world. Staff can read the page but get no switch.
- **/automod has its own look** in Admin+'s menus, in Bot Guard's family: a banner with Automod's eye (open and glowing while either section is on, shut and grey when both are off), a light sweeping across, an ACTIVE or OFF pill, and how each section is set. Bot Guard and Chat Moderation are cards, each with a light that's on while that section is.
- **Chat Moderation has its own look too:** a banner with a speech bubble, its level and what it does with a flagged line, and a WATCHING or OFF pill, then Settings, Test a message and Held messages as three cards.
- **Cleaner pages under /automod.** Bot Moderation is two sections (Bot Guard, When one is caught) with how the score is made at the end, instead of a long paragraph on top. Chat Moderation ▸ Settings explains each level under the Level list and puts the model's note last. Test a message says "press Test", which is its button. Held messages has a Back button on the list and on each message, and says so when nothing is held instead of closing. Detected Bots' empty list reads in one line.
- **Join and leave lines are all in the game's yellow.** The display name keeps its letters but not its colour, so a coloured name no longer shows in its own colour inside the yellow line.
- **Death messages use display names.** Admin+ says the game's own death messages, in the game's own words so each player reads them in their language, with display names in place of gamertags, and switches the game's own off while it does (the showDeathMessages rule). A mob is named in the reader's language, or by its name tag. A hidden player's death isn't said. **Server ▸ Settings ▸ Chat ▸ Death messages** turns it off, which hands them back to the game; so does declining the terms. On by default.
- In Minecraft's own menus every screen is the plain list it was, with the same status words as its body.
- Tests: `tests/devteam.test.js` (38 checks), `tests/deaths.test.js` (37, including a check that every death key is in the game's own en_US.lang), `tests/look.test.js` checks both new frames from the pack's bindings; `tests/presence.test.js`, `tests/ranks.test.js`, `tests/badges.test.js` and `tests/bots.test.js` updated.
- Not seen in game. Menus fail silently, so screenshots of /automod, Chat Moderation and Ranks with a developer in the world are the check, and a death or two shows the messages.

---

## 3.1.8 — 2026-11-27

**Emergency fix: /items, /invsee and /ec show their items again. GitHub only.**

The user, 2026-11-27: "items is actually completely broken now - no items will appear we need an emergency patch before hand. and the lag is still a thing with it".

- **Chest menus draw their items again.** 3.1.7 changed the three chest grids (27, 54 and 72 slots) to count their slots from the form, the way the game's own chest screen does. In the game that count came out as nothing, so no slots were built and every chest menu opened empty. The grids are back to the fixed sizes that drew items up to 3.1.6.
- **The stall when a chest menu opens is not fixed.** It stayed in 3.1.7 even with no slots built, so the hidden slots weren't its cause, as 3.1.7 had guessed. The cause is still unknown and needs testing in game, one change at a time.
- Everything else in 3.1.7 stays: the other menus still build only the layout that shows.
- Tests: `tests/enderchest.test.js` pins the fixed sizes again; `tests/look.test.js` counts the 12 lists that build only while they show.
- Not seen in game yet: open /items and check the four items show.

---

## 3.1.7 — 2026-11-27

**Menus open faster, /ec is a staff tool, four commands are gone, and permissions are grouped by what they do. GitHub only.**

The user, 2026-11-26: "/tp technically exists as a command in vanilla already, so we can remove that as well as emotes and reactivate enderchests under staff tools as it's an invsee, we can also patch that so if it looks like it breaks it won't. You can't view your own either - and we need to fix the lag/stall when you open items and things like that ... I feel like this is connected to a possible massive UI issue. We also must remove /disguise also categories became more sane - Transportation - Communication. For staff and default permissions so it's easy to navigate." And: "bans turn off - it causes a problem if your forced to accept just to lift a ban".

- **Menus build only what shows.** Every Admin+ menu carried every layout it can draw and hid all but one: six copies of each button list, four of each settings page, and three chest grids (153 item slots, each with its picture, hover text and durability bar) on every menu, even a three-button one. Hidden copies now build nothing, the way the game's own menus do it (`binding_condition: "visible"` on a list's length, as storage management does; the chest grids take the shape of the game's own chest grid in `ui_common.json`). /items, /invsee, /ec and the long settings pages should open without the stall. Not seen in game yet: a screenshot of /items and /invsee is the check.
- **/ec and /enderchest are a staff tool**, /invsee for ender chests: always on (the Ender chests switch is gone), behind the invsee permission, and only for another player's chest. Open your own with an ender chest. Leave the player off and the player list is offered.
- **A take can't take the wrong thing or make a copy** (/ec and /invsee). If the slot changed after the screen opened, nothing is taken and the screen opens again as it is now. A take only goes into an empty slot of yours: on a nearly full inventory, part of a stack used to arrive while all of it stayed with them.
- **Removed:** Admin+'s /tp (the game has its own, and the Ender Eye from /port is Admin+'s teleport), /emote and /me (the game has /me), and /disguise with its 76 mob looks (it had been on hold since 2.12.14). Server ▸ Settings ▸ Chat loses its Emotes section. Anyone still hidden by an old disguise is shown again when they join.
- **Permissions are grouped by what they do** (Ranks ▸ a rank ▸ Permissions). Member: Transportation (spawn, warps, teleport requests), Communication (who is online, reports) and Personalization. Administrative: The panel, Staff chat, Moderation (warn, mute, kick, ban, freeze, reports, staff alerts, block TPA, invsee, staff mode, vanish), Players and the world (teleport tools, gamemode, nickname, time and weather, floating text, lag clear, Omnitool, claims), Pranks, Ranks and places, and Server settings. No permission id changed, so every rank keeps what it had.
- **/info's topics use the same words:** Transportation, Communication (now with /report and /warnings), Your things, Staff tools and More commands.
- **While Admin+ is off** (its terms declined), bans, the allowlist, maintenance mode and freezes stop too, so an owner never has to accept just to let someone back in or let them move. Each comes back as it was when an owner accepts. Terms point 6 says so.
- Tests: `tests/terms.test.js` 70 checks (bans, the allowlist, maintenance and a freeze, off and back on); `tests/look.test.js` checks that all 15 lists and grids build only while they show; `tests/enderchest.test.js` checks the new chest grids. `tests/disguise.test.js` went with /disguise. 75 suites, 4,268 checks.

---

## 3.1.6 — 2026-11-26

**Setup, Admin+'s terms, and one Developer rank.** A first-run setup for a server's owner that always ends on terms. Declining them turns Admin+ off for the whole server.

The user, 2026-11-26: "when you first join, it should give you the 'getting started' ... setting up your world/realm/server", then ranks, automod, essentials, a Set up button in /admin "that spans 2 buttons" until anything is changed, and the terms: "after you've done all that it brings you to the Admin+ terms of service, even if you press skip. You must press accept, or if you press decline, it locks everything until you press accept." Then: "everyone, it's basically disabled ... like the mod was never added, but it is, an operator just has to accept the terms", "Developers of this mod are granted full rein over every feature the mod grants", and "just 'Developer' with shifting Purple and Pink all bold colors. No Admin+ Creator or media or tester".

- **The welcome.** The first time an owner enters a world where nothing has been changed, Admin+ offers Set up now or Skip. An owner is an operator, or someone with the top rank and every permission. It comes once; after that the Set up button in /admin is the reminder.
- **Four steps, one form each, and nothing is saved before Apply:**
  1. Ranks: Basic ranks (Owner, Co-Owner, Manager, Admin, Mod and Member), Make my own ranks (the list becomes Owner and Member, then New rank opens), or No ranks (no tags in chat or above heads; operators can do everything). Keep my ranks is offered when the world has its own. A switch gives the owner the Owner rank.
  2. Automod: Off; Medium (Bot Guard, and Chat Moderation on Low, swearing allowed); High (every check on Medium, swearing counted); Max (every check on High). Anti-cheat joins the levels when it's built. Keep what's set now is offered when automod has a mix of its own.
  3. Everyday commands: Teleport requests, Homes, Warps, Spawn, Go back, Random teleport, Private messages and chats, Land claims.
  4. Chat and world: Badges, Join and leave lines, Welcome new players, Protect spawn, Lag clear by itself, Keep a chat log.
  Then a last screen says what Apply will do: Apply, Start over, or Skip setup. Closing any step skips the rest. Every answer starts on what's set now.
- **A world, a Realm and a dedicated server can't be told apart** from a script (Microsoft's Script API has no way to ask), so setup says "server" and names all three once.
- **/admin shows a wide Set up button** across both columns, above the tiles, to owners until setup is done or anything is changed by hand (a setting, or a rank made). **Server ▸ Advanced ▸ Set up again** runs it any time.
- **Admin+'s terms (version 3)** come at the end of setup, done or skipped, and before any Admin+ command an owner uses while the server hasn't accepted. They are one answer for the whole server: one owner accepting turns Admin+ on. Eleven plain points: as it is under the MIT license, no warranty, use at your own risk; the owner is in charge; what Admin+ records (public chat, staff actions, commands, signs; never private messages; nothing sent over the internet); automod can be wrong; the developers' access, operator status included; turning it off; Minecraft's EULA and the platform's rules still apply; updates can change things; not an official Minecraft product; fair use of what it records; asked again when the terms change.
- **Decline turns Admin+ off for the whole server.** Chat goes back to the game's own (no rooms, tags, filter or mutes), names above heads go back to gamertags, no join or leave lines or greeting, Bot Guard and Chat Moderation stop, signs aren't watched, automations don't run, lag clear doesn't clear by itself, spawn and land claims stop protecting, spawn stops refusing PvP, the staff items (ban hammer, Ender Eye, compass, knockback stick, staff mode, Omnitool) do nothing, presets through /scriptevent do nothing, a lag clear counting down stops, and staff aren't told "Admin+ is ready" when they join. A player's Admin+ command, a developer's included, only says it's off; an owner's command opens the terms again, and accepting turns it back on. Bans already set, and the allowlist if it's on, still apply, so declining doesn't let a banned player back in. A decline stays a decline when an update changes the terms. The resource pack stays installed, so Admin+'s menu look remains and the game's own join and leave lines stay hidden.
- **One Developer rank.** The Creator, Dev, Tester and Media badges are one rank now, "Developer", in alternating bold purple and pink, worn by the creator and any gamertag on the developer list. It sits above every rank, can't be edited or given, and shows while they're in the world. The Tester and Media badges are gone, so King bacon6016 and eXeinty404 no longer wear one.
- **The developers' grant.** Once an owner has accepted the terms, a developer has full control of Admin+ (every permission, above every rank) and is made a vanilla operator when they join, best-effort: the game log says whether it took. Nothing of it applies before an owner accepts. A decline, or new terms nobody has accepted yet, takes the control away at once and the operator status Admin+ gave as soon as the developer is in the world; an operator the owner chose is never touched. A developer only answers the terms where they are an owner without Admin+'s help, such as their own world, and setup's welcome only greets owners like that.
- Setup and the terms are in Logs ▸ Actions (under Server), and setup's settings can be undone from there. The game's log gets a line when setup is offered and applied, when the terms are answered, and when a developer is opped or deopped.
- /admin ▸ Server ▸ Automod now reads "Bot Guard and Chat Moderation".
- Not seen in game yet. Setup's screens are plain forms; the wide button is a new piece of Admin+'s look, so a screenshot is the check.
- **Stress tested** (2026-11-27, the user asked, because a fallback model wrote the terms, the grant and the off switch). It found the grant and the op running on any server that hadn't declined, with no owner having accepted; the op missing from the terms and never taken back; a developer's commands passing the gate on a declined server; a developer able to be shown, and accept, the terms for a server they don't own; a decline undone by an update; and spawn PvP, the Omnitool, scriptevent presets, a counting-down lag clear and the join line still acting while off. All fixed, terms raised to version 3.
- Tests: `tests/terms.test.js` (new, 61 checks: consent before the grant, op and deop, an owner's own operator left alone, a developer away during a decline, older terms, closing the terms, two owners, a lookalike name, every part of the off switch, and every file that listens to the game either checking or saying why not). `tests/setup.test.js` 88 checks. The badge tests check one Developer rank and its grant: nothing before an owner accepts, full control after, nothing after a decline. 76 suites, 4,331 checks.

## 3.1.5 — 2026-11-26

**Bot Guard has its own look.** An animated banner and two cards, in Admin+'s menus.

The user, 2026-11-26: "Bot guard should be its own unique UI look really animated and good, a pretty damn good layout too. And then with that we can sort it out and then we can fit 'Bot Moderation' and 'Detected Bots' in there."

- **/automod ▸ Bot Guard opens in a frame of its own.** A banner across the top holds Bot Guard's shield, its status (the level and its wait, what happens at the limit, whether alerts are on) and a WATCHING pill. Under it, Bot Moderation and Detected Bots stand side by side as cards, each with its own picture and an Open chip. Back is a row under them.
- **It moves while Bot Guard is on.** The shield slides in and its glow pulses, a scan line sweeps the banner every few seconds, the pill's dot pulses, and Admin+'s flowing gradient runs under the banner. Switched off, the shield goes grey, the pill says OFF, nothing moves, and the banner says where to turn it on.
- Built only from what the game's own menus do: sliding, fading and flip-book pictures. If an animation doesn't play, the screen still looks right: the scan line waits off the edge and the shield ends where it belongs.
- On Minecraft menus (the other end of the slider) Bot Guard is the plain list it was, with the status as its text.
- New pictures from `tools/genlook.py`: the shield, lit and grey, its glow, the scan line, the banner and the two card icons, drawn smooth at twice the size they show.
- Not seen in game yet. A resource-pack menu that fails draws nothing and logs nothing, so a screenshot is the only check.
- Tests: `tests/look.test.js` checks the frame from its own bindings (which frame each title gets, what shows lit and unlit, the animations, the cards); `tests/bots.test.js` checks the screen asks for it. 74 suites, 4,210 checks.

## 3.1.4 — 2026-11-26

**Automod is two sections, and Chat Moderation works for real.** Bot Guard and Chat Moderation; Anti-cheat comes later.

The user, 2026-11-26: "change chat in automod to something like Chat Moderation", "the simple Low Medium High", a switch for confirming with the player first, then the categories, "common categories but not too many", and "spam should be a fifth switch of course". Then: "Bot Guard and Chat Moderation should be the only 2", "for signs, if it catches it on a side, it could just completely clear the sign", "these things should also be logged in logs (chat)", and for spam, "get rid of it before it actually sends".

- **/automod has two buttons, Bot Guard and Chat Moderation.** Bot Guard holds Bot Moderation (its settings) and Detected Bots (the list once called Possible bots). Chat Moderation holds Settings, Test a message and Held messages. Ore alerts and fast breaking stay on hold until Anti-cheat.
- **Chat Moderation ▸ Settings** is one page: Level (Off to start, Low, Medium or High), Ask the player first (on), and five switches under What it catches: Harassment, Hate speech, Sexual content, Profanity and Spam. A world that set Watch chat's level keeps it.
- **Harassment, Hate speech, Sexual content:** caught by the chat model at the level, or by the word list. The player is asked first ("Are you sure you want to send this message? It was flagged by our Automod system.", Send and Cancel), or with asking off the line is held for staff while its sender sees it as sent. Never a punishment: these are guesses, and staff decide.
- **Profanity:** the line still sends, and swearing is counted. Too much in 2 minutes earns a light warning, then a mute, never a kick. Low warns after 8 and mutes for 2 minutes; Medium after 5, for 5 minutes; High after 3, for 10 minutes.
- **Spam:** too many messages in 10 seconds are dropped before anyone sees them. The crossing is a strike: a warning, then mutes of 1, 5 and 10 minutes; at Medium and High a player who keeps going after that is kicked. Low never kicks.
- **Signs:** if either side of a sign is caught, the whole sign is cleared, its writer is told the category, and staff are told where. Both sides are read now (only the front was before). Signs are checked even with the sign log off.
- **Logs ▸ Chat** keeps everything Chat Moderation did, under the line it acted on: asked and sent anyway, cancelled, held for staff, dropped as spam, warned or muted, a sign cleared. Lines that never reached chat are kept and marked so. Warnings, mutes and the spam kick are in Logs ▸ Actions too.
- Staff are never checked; Test a message lets them try a line, and it now speaks in the categories (Harassment, Hate speech, Sexual content, Profanity) and says when a category is switched off.
- The old word-list screening and chat flooding stay on hold, so they can never act beside Chat Moderation.
- Settings: `automod.chatWatch` is the level; new `automod.chatAsk`, `automod.chatHarassment`, `automod.chatHate`, `automod.chatSexual`, `automod.chatProfanity` (all on); `automod.spam` is the Spam switch; 3.1.3's `automod.chatAction` is cleared.
- Tests: `tests/chatcheck.test.js` 126 checks. 74 suites, 4,155 checks.

## 3.1.3 — 2026-11-26

**Chat: "Ask the sender first", and a model that catches threats, slurs and death wishes.** Built from the first playtest with a friend.

The user, 2026-11-26: "we can also implement the 'Are you sure you want to send this message? It was flagged by our Automod system.' message, with a send and cancel button", and "you can do what you need to on this side to improve and bug check".

- **Ask the sender first:** /automod ▸ Chat ▸ Watch chat has a second dropdown, Then: Tell staff only (the default) or Ask the sender first. Asked, a line that reaches the level isn't sent. Its sender gets a box with the user's words, the line, and Send and Cancel. Send posts it as if just said; Cancel or closing the box drops it, and the sender is told. Staff hear which they chose, with the line. Each player answers one box at a time. If their chat stays open for 10 seconds the box can't show, so the line isn't sent and they're told why. It's a nudge, never a punishment.
- Forms can wait for a busy player: `showWhenFree` in `core/ui.js` tries again every half second while the game says the player's chat is open.
- **What the first friend playtest showed (3.1.2, about 95 lines, three players):** Watch chat would have held 3 lines at Low, 5 at Medium and 7 at High, and no ordinary line. It caught insults with swearing, a slur and a short death wish. It missed threats without swear words, racist statements, a veiled threat and a pile-on threat. In Bedrock the model loaded in 222 ms, and Test a message took 3 ms for 5 scorings.
- **The model is now `b16-e2-game5`**, retrained three more rounds. On held-out lines it never trained on, against 3.1.2's model, held at Medium: slurs aimed at a player 87% (was 38%), threats against the real person 74% (was 0%), death wishes 100% (was 14%), violence 57% (was 0%), veiled threats 40% and pile-ons 22% (both were 0%), racist statements 33% (was 0%). A bare swear word is no longer held. Harmless lookalikes (a raccoon, the server's IP, "that's racist", everyone going to the nether) are held by no level. The cost is at High, where some PvP and game talk is held. Public data is unchanged.
- **Slur examples live outside this repository**, in the training folder, so they aren't published here. The word list still ships none.
- **Levels** are set on public data plus a tenth of Admin+'s own game-chat examples, so a rare output like sexual content keeps its High line between runs.
- **Colour codes:** the model and the word list read a line as players see it, with "§" and the character after it taken out. A code inside a word used to split it for the model while players saw one word. The features are version 2, so the pack refuses weights made for version 1.
- Test a message shows lines without their codes, so a typed §k no longer scrambles the screen. It explains a score only from 20 up, and its "why" re-scores at most about 1,500 characters, about 50 ms in Bedrock.
- Settings: `automod.chatAction` (tell).
- Tests: `tests/chatcheck.test.js` 110 checks, `tests/toxicity.test.js` 42. 74 suites, 4,141 checks.

## 3.1.2 — 2026-11-26

**Chat: the model is retrained on game chat.** It catches slang self-harm orders and leaves swearing at the game and PvP talk alone. Still a test: it holds nothing.

The user, 2026-11-26: "also anything else we need to work on with the model we should".

- The model in the pack is now `b16-e2-game2`. Its training adds 1,062 lines of game chat with each phrase written many ways (names, fillers, spelling) and split line by line, so every phrase is trained on and its held-out wordings test it. Before, each such phrase was one line, and the three-letter self-harm order had landed in the test split, so the model had never seen it.
- On held-out lines neither model trained on, against 3.1.1's model (`tools/toxicity/compare.mjs`):
  - Slang self-harm orders caught: Low 52% (was 15%), Medium 83% (was 19%), High 96% (was 33%).
  - Swearing at the game wrongly held: Medium 2% (was 23%), High 5% (was 55%).
  - PvP talk with the game named, such as "i will kill you in pvp": held by no level (was 4% at Medium and 15% at High).
  - Sexual harassment as it shows up in game chat: 41% caught at High (was 0%), and harmless lines that share its words (pictures of a base, a skin, a bed to skip the night) held by none. Sexual content still has no Low or Medium line, because public data never reached those precision targets for it.
  - Public data is unchanged: test AUC within 0.001 per output, and fairness to groups (BPSN) within 0.005.
- On the server's archive, counted without reading a line, Medium would hold 40 lines (was 45) and Low 14 (was 34). Whether those were right is the label check's job.
- **The label check:** `python tools/toxicity/review.py` opens a page on this PC with 658 archive lines to rate, about 33 minutes, showing neither model's answer and saving each answer as it's given. `review.py report` then compares the local labeller, both models and the word list with those answers. New tools beside it: `tools/toxicity/score_archive.mjs` and `tools/toxicity/compare.mjs`. All of them print counts only.
- THIRD-PARTY-NOTICES.md counts the new template lines.
- Tests: `tests/chatcheck.test.js` 83 checks (PvP talk and swearing at the lag are held by no level). 74 suites, 4,111 checks.

## 3.1.1 — 2026-11-26

**Chat: only discrimination, sexual content and hostility can hold a line.** A fix to 3.1.0 before it reached a world.

- The model's general Toxic score held lines in 3.1.0, and plain swearing raises it: cursing at lava or a creeper reached High on Toxic alone, and on the archive Toxic would have held 97 lines at Medium against hostility's 45. Toxic now shows on Test a message and in the content log like Swearing, and never acts. That matches how the archive counts were always made (`tools/toxicity/archive_check.mjs`), and the standing decision that swearing is the word list's job.
- Test a message says which three can hold a line.
- Found while testing: two words of swearing at the lag still score hostility 86, which Low would hold. That is the next training round's job, with the game slang 3.1.0 noted.
- Tests: `tests/chatcheck.test.js` 81 checks (swearing at the game is held by no level).

## 3.1.0 — 2026-11-26

**Automod gets a Chat section, as a test: try the new chat model in game.** It holds nothing.

The user, 2026-11-26: "can this go inside the game for me to test?" The chat model, trained on this PC from public data, hasn't passed its gate on game chat yet, so this version lets staff try it without it touching anyone's messages. Chat automod stays on hold: "the official feature is in 4.0.0 but i still would need to test it myself".

- **/automod ▸ Chat** takes the place of the greyed Chat screening row. It is one page with Save, in three sections: Test a message, Watch chat, and On hold. Chat screening and chat flooding stay on hold, so Automod holds no message and mutes nobody.
- **Test a message:** type a line and press Save. Admin+ shows what Low, Medium and High would do with it and why: each score from 0 to 100 against that level's line, how close it came when a level wouldn't hold it, the word the top score depends on most (for example, Hostility 71 falls to 4 without "kill"), and what the word list would do with the same line. Nothing is sent to chat.
- **Watch chat:** one dropdown, Off (the default), Low, Medium or High. The model reads each line once it has gone to a chat room, and tells staff what that level would have held, with the line and its scores. It never holds, hides or changes a message, and the sender sees nothing different. Private chat, and lines that never post (a muted player's), are left out. Staff lines are read too, so you can try it by typing yourself.
- Each line Watch chat reads goes in the content log with its five scores and what each level would do, never its words. Test a message logs how many scorings it ran and how many milliseconds they took, a real speed number from Bedrock.
- **The model** is `b16-e2-bpsn`: 65,536 rows of int8 weights for five outputs (toxic, discrimination, sexual content, hostility, swearing), trained on Civil Comments, Measuring Hate Speech, HateXplain and 1,138 template lines written for Admin+. Its levels were set on public data, at 95%, 85% and 70% precision for Low, Medium and High, and haven't been checked on game chat, which the Chat page says. Swearing never holds a line by itself, because the word list is better at it. THIRD-PARTY-NOTICES.md credits the data; no text from it ships.
- The weights decode only when something needs them (opening Chat, or Watch chat being on when the world opens), a slice at a time over several ticks with `system.runJob`. The content log says when the model is ready and how long it took.
- **A known miss, found by the tests:** the model scores the common three-letter self-harm order at 0, which the word list catches. The next training round needs game slang.
- Settings: `automod.chatWatch` (off). The `/automod` description mentions Chat's Test a message.
- 3.0.3 was built but never released, so its changes ship in this version too.
- Tests: `tests/chatcheck.test.js` (79 checks), and the test stand-in gains `system.runJob`. 74 suites, 4,107 checks.

## 3.0.3 — 2026-11-25

**Bot Guard gets levels, and lag clear thins crowded mobs.** GitHub only.

The user, 2026-11-25: bot detection works ("i turned it to 60 seconds and it only caught bots which was good, although those bots had time to do something"), and lag clear has to "actually clear lag".

- **/automod ▸ Bot Guard:** bot detection is called Bot Guard now. It catches half-joined accounts: they join but never enter the world. A **Level** replaces the wait slider: Low (2 minutes, for a slow server where players take a while to load in), Medium (1 minute, the default) and High (20 seconds). Max, almost instant, is in progress. A world that set the old wait moves to the nearest level by itself.
- Bot Guard writes each flag and each kick or ban to the content log, so a playtest log shows what it did.
- **Lag clear thins crowded mobs out of the box:** at most 20 of one farm animal or monster in a chunk, the cap Bedrock servers commonly use, the farthest from players first. Named, tamed, leashed and ridden mobs, mobs holding things, villagers, golems and pets are never touched. Setting it to 0 turns it off.
- **It clears by itself sooner:** at 500 clearable things instead of 1,500, with extra mobs counted, or when the server stays slow for a minute with at least 100 to clear (it was 300). Still never twice in 5 minutes, and a clear that didn't help still waits longer next time.
- **/lagclear is one dropdown, then Submit:** Minor, Medium or High lag clear, and Bring back the last clear when there's something to bring back. The user: "you can do a high lag clear, or a minor lag clear or like in between", and "Have it be a dropdown instead then you press submit". Minor takes dropped items and XP orbs only. Medium takes what the lag clear settings say, the same as a clear by itself, and the dropdown starts on it. High takes all clutter, falling blocks too, and thins mobs down to half the limit (10 of a kind per chunk). The text above the dropdown says what each level takes and how many that is now, and every level keeps what's somebody's.
- Busiest places stays in /lagcheck, and its Clear now opens the same dropdown. `/lagclear 10` still runs a medium clear after a 10-second countdown. Merging the same items first always happens when dropped items are taken, so its switch is gone.
- Settings: `automod.botLevel` (medium) replaces `automod.botGrace`; `cleanup.mobCap` is 20 (was 0); `cleanup.autoAt` is 500 (was 1500); `cleanup.merge` is gone.
- Tests: `tests/bots.test.js` (45 checks), `tests/lagclear.test.js` (111 checks). 72 suites, 3,990 checks.
- CHANGELOG.md: the 2.12.13 notes had a real NUL byte where the text `\u0000` was meant; it reads as text now.

---

## 3.0.2 — 2026-11-20

**Bot detection gets an Alerts switch.** GitHub only.

The user, 2026-11-20: "in Bot Detection, it has a toggle before actions, it has the alert toggle".

- **/automod ▸ Bot detection:** Alerts sits between the Bot detection switch and what to do at the limit. On, staff are sent each flagged account; off, they aren't. Flagging (the Possible bots list) and the chosen action happen either way. On by default.
- The Bot detection button on /automod says "alerts off" while they are.
- Setting: `automod.botAlerts` (on).
- Tests: `tests/bots.test.js` (35 checks). 72 suites.

---

## 3.0.1 — 2026-11-20

**Bot detection, the first part of Automod to come back, with /automod.** GitHub only for now.

The user, 2026-11-20: "this would fit into automod, as a 'bot detection' and as a /automod command ... you can have it flag you, or you can have it both flag you and kick (or ban) the person ... No Action, Kick, Ban. and it adds them to a possible bot list as well. theres a percentage to these things too ... an emergency introduction basicly, and won't be released to curseforge, only github". It answers the ad bot from the 3.0.0 playtest (Obsidian: Admin+ ▸ Ad bot (2026-11-20)).

- **What it looks for:** an account that joins but never enters the world. That is what the ad bot did: it sat in the player list, no selector could find it, and it still posted.
- **Never judged:** a player still loading in (nothing is judged for the first 2 minutes, a setting), and anyone who has entered the world, including a player on the death screen with instant respawn off (the user's warning).
- **The score:** never entered after the wait 60%, still not after two and a half waits +20, chatted without entering +15, posted a link +10, a name like Xbox's made-up ones +5, at most 100.
- **What happens:** staff are always told, once per step, in Automod's voice, and the account goes on the possible bots list. At the limit (80%, a setting) it does what the server chose: No action (just flag, the default), Kick or Ban. Kicks and bans go by name, because the bot has no player object. An account that later enters the world comes off the list by itself.
- **/automod** (and /admin ▸ Server ▸ Automod): Bot detection, Possible bots (each with Kick, Ban and Not a bot), then ore alerts and fast breaking, and chat screening, greyed out and on hold. It needs the rank's Automod permission (`admin.automod`), which is back on the Server settings list.
- **The hold, split:** `AUTOMOD_ON_HOLD` still holds the old checks; the new `AUTOMOD_SECTION_ON_HOLD` (false) decides whether the section shows.
- Settings: `automod.bots` (on), `automod.botAction` (none), `automod.botActAt` (80), `automod.botGrace` (120 seconds).
- **Not verified in game:** the check rests on the game reporting a join (`playerJoin`) for an account that never spawns, and no first spawn for it. Both fit what the ad bot did, but only a bot or a test account can confirm them.
- Tests: `tests/bots.test.js` (new, 30 checks), plus updates to `hold`, `settingsui`, `settingspages`, `readable`, `audit` and `ranks`. 72 suites.

---

## 3.0.0 — 2026-11-20

**The 3.0.0 milestone: Admin+'s own menus, a rebuilt rank system, one page per settings group, and a lag clear that thinks before it removes.**

The user, 2026-11-20: "do as much as you can on 3.0.0, since i want to publish this stuff", "engineer the lag clear perfectly", and "any fixes can go in 3.0.1 after we post".

**Admin+ in 3.0.0, in short** (each version below has the detail):

- **Admin+ menus:** a dark look with tiles, cards, a Logs timeline and a Profile card, on by default. The pack's settings slider switches back to Minecraft's own menus.
- **Ranks:** four types (Default, Staff, Cosmetic, Unlisted), one main tag per player, rank badges, a short New rank flow, and nobody can give out a permission they don't have.
- **Settings:** Server ▸ Settings is one page per group with every switch and number on it. < Code > edits the whole setup as text that is read, never run.
- **Getting around:** homes, /back, warps, /spawn, /rtp that flies out to find ground, teleport requests with Accept and Refuse, and one Teleportation page for every wait time.
- **Staff tools:** staff mode (/mm), /invsee and /ec, the Omnitool and land claims (/wts), timed grants that give back gamemode, inventory and a trip to spawn, private chat, reports, and logs with undo.
- Automation, Personalization (name effects) and searchable help.
- **On hold:** automod and /disguise. One line each in `core/hold.js` brings them back.

**New in 3.0.0: the lag clear, engineered from research** into how lag clears work and what lags Bedrock (Obsidian: Admin+ ▸ Research):

- **Items a saved copy can't hold are never cleared, by rule, whatever a server's own valuables list says:** shulker boxes, dyed bundles (2.12.17's list had only the plain one), bee nests and beehives, armour (trims), enchanted books, other add-ons' one-of-a-kind items, and anything that holds items.
- **Death drops stay shielded** through a /reload, a restart, and the chunk unloading while the owner respawns far away: the shield rides on the item as a tag, and expires on its own clock. Anything never seen before counts as new for 30 seconds.
- **Clears for a slow server back off when they don't help:** the next waits 10, then 20, then 40 minutes, and staff are told the lag is probably not dropped items. A clear that helps starts over at 5.
- **Bring back** keeps the newest 3,000 stacks across clears, not just the last clear, puts them back a batch per tick, and is exact in the same session because it keeps the real items, as /mm does.
- **Gathering** never moves fresh drops, items in water or on a hopper, or anything through a wall or floor. It gives the game 45 ticks to merge (it checks about every 40).
- **The mob limit** spares mobs holding or wearing something (often a player's gear) and removes a batch per tick.
- **/lagcheck** says "a tick every 50 ms" instead of "50 ms a tick", says when the server is keeping up (so lag is on the player's side) or when it is slow with little to clear, flags chunks with 10 or more villagers, and shows the last clear's script time and the speed before and a minute after. XP orbs weigh as much as items; item frames are gone from the weights (they are blocks on Bedrock).
- **The saved item copy** (bring back, and /mm after a reload) also keeps dye colour, keep on death, lock mode, and can place on / can destroy.
- **The 20-second check reads each item's stack once:** name, enchantments, lore and hidden data are remembered per item (a stack on the ground can't change), and the valuables list is still checked every time, so a change to it applies at once.

**Fixed from the 2.12.12 playtest log:**

- **Floating text in chunks nobody has loaded** is no longer tried every 2 seconds with an error each time. It waits until someone is near, then appears.
- Still open, and on hold with `/disguise`: the disguise locator and look-layer errors at world load.

- Tests: `tests/lagclear.test.js` (90 checks), `tests/holograms.test.js` (43). 71 suites.

---

## 2.0.0 — 2026-09-04

**The milestone. Everything since the last stable, consolidated.**

Between 1.7.3 and here, nineteen versions of work went up as alphas and never as
a stable release. 2.0.0 is that work, released — the first real stable in a long
time — and the point where versioning changes: from now on, patches (`2.0.x`) are
the day-to-day, a minor (`2.x.0`) is a whole new section, and a major (`x.0.0`)
is reserved for a milestone like this one.

What that body of work amounts to:

- **Bans and kicking, rebuilt on what the engine actually does.** `Player.kick()`
  turned out to be the `/kick` command underneath, reporting success it never
  checked; kicking now tries three routes — the self-kick SafeGuard uses first —
  and reports honestly which one worked. Bans match by id *or* name. Ban length
  is one slider whose last notch is permanent, gated so temp is Admin-and-up and
  permanent is Manager-and-up.
- **Staff mode (`/mm`)** — stow your inventory, take a tool bar, vanish, with a
  lossless restore and a snapshot fallback that admits when it rebuilt.
- **`/items`** — a chest picker for the Ban Hammer, a teleport compass and a
  knockback stick.
- **The troll section** — `/smite` and `/sudo` behind a `feature.troll` switch
  that ships off.
- **`/cmd`** (was `/exec`) runs the full 56-command Bedrock whitelist without op;
  **`/mode`**, **`/version`**, **`/credits`** round out the command set.
- **Storage** stopped writing defaults over worlds — the early-execution read
  failure that reset warps, ranks and bans on every rejoin for six versions.
- **`tools/release.py`** with alpha/beta/stable channels, gated on the content
  log so nothing ships stable that the engine has never run.

The per-version detail for all of it is below, unchanged.

---
## 2.12.17 — 2026-11-20

**Lag clear is rebuilt. It merges piles before it removes anything, never takes what is somebody's, can be undone, shows where the lag is, and can clear by itself.**

The user, 2026-11-20: "upgrade lag-clear to make insanely better, I mean it can't be simple anymore, it has to be super complex and advanced behind the scenes while simple to use".

- **Two commands.** `/lagclear` opens one menu: Clear now, Merge only, Clear the busiest places only, Busiest places, and Bring back the last clear (once there is something to bring back). `/lagclear 10` still clears at once with that countdown. `/lagcheck` opens Busiest places. Both need `admin.lagclear`.
- **Merge first.** Identical plain drops lying within 4 blocks of each other are moved together so the game stacks them, before anything is removed. 300 cobblestone entities become 5, with every block still there. Merge only does just this. Named, enchanted, damaged or lore items are never merged.
- **What a clear never takes:** anything not on the list, named or renamed things, enchanted items, items with lore, the valuables list, anything tagged `keep`, `persist`, `admin:keep` or `nolagclear`, items whose data a script can't copy (maps, fireworks, banners, arrows, ominous bottles, books, potions, suspicious stew, goat horns, bundles, shields, crossbows, lodestone compasses), anything dropped in the last 30 seconds, and what a player drops when they die (items and XP orbs) for 5 minutes. The death shield works whichever order the game reports the death and the drops.
- **Bring back the last clear.** Every item a clear removes is written down (up to 3,000 stacks) and can be put back where it was. A place nobody is near isn't loaded, so its stacks wait for the next try.
- **Busiest places.** Server speed from real tick times (ticks a second, average and slowest tick), what is loaded, and the 5 heaviest chunks by a cost per entity (a mob weighs more than an item, a villager most), with who is near. A chunk's button takes you there with `admin.tp`, and refuses while you are frozen.
- **Clearing by itself** (on by default, Lag clear: clear by itself). A check every 20 seconds clears when 1,500 clearable things are loaded, or when the server runs under 15 ticks a second for 3 checks in a row with at least 300 to blame. It always counts down at least 10 seconds, never runs twice in 5 minutes, and is logged as Admin+ (automatic). From 150 dropped items it merges quietly first.
- **An optional mob limit** (0, off, by default): at most that many of one farm animal or monster per chunk. Never a named, tamed, leashed, ridden or tagged mob, and villagers are never on the list.
- **Big clears are spread out:** 150 removals and 60 merge groups a tick. Before a clear, everyone sees the countdown on their action bar.
- **The messages name things.** Everyone reads "Lag clear removed cobblestone ×320." Staff also get what was kept and why.
- **No longer removed:** thrown tridents (somebody's trident; a dropped trident was already kept as valuable), ender pearls (stasis chambers) and fishing hooks (AFK fishing). Their switch now reads Spent arrows, snowballs and thrown potions.
- New settings on Server ▸ Settings ▸ Moderation ▸ Lag clear: merge piles first, leave items newer than, keep death drops for, clear by itself, clear by itself at, and the mob limit.
- Tests: `tests/lagclear.test.js` (new, 67 checks: merging, the keep rules, death drops in either order, load, the mob limit, speed, clearing by itself, a whole clear with bring back, the menu and report), and `tests/cleanup.test.js` for the new wording. 71 suites.

---
## 2.12.16 — 2026-11-20

**Timed grants can give things back, /rtp works far out, private chat is fixed, and teleport settings sit in one place.**

The user, 2026-11-20: "/grant should now have a new optional ability that you can choose to toggle. (they always will return to there original gamemode btw when the grant ends) but you can choose to have them return to there original inv right before they got the rank, it keeps even if they leave and reconnect ... you can also to put them at spawn when it ends (if spawn isn't set it'll just put them at worldspawn)", "perfect and fix prchat", and "make sure theres a server settings for 'Teleportation' and it covers all of tp including rtp so make that work too."

- **Bare /grant asks who first, then opens the Grant screen.** It used to open the panel's rank list, which led somewhere else (queued 2026-11-19: "just doing /grant mess's up"). The player parameter is mandatory, so the registry asks; `offline: true` gives the shared pick list an Everyone seen button (`pickPlayer` and `pickSeen` in `core/ask.js`), because a rank can be given to someone who isn't online. The list is titled "Grant · pick a player".
- **When a timed grant ends, they always go back to the gamemode they had,** and two switches on the Grant screen (both off by default) add more: give back the inventory they had right before the rank, and send them to spawn (Admin+ spawn, or the world's spawn when none is set). If the grant ends while they're offline, it all happens when they next join. Taken away early counts as ending. A grant renewed while it runs keeps what they had before the FIRST one; made permanent, it never ends, so nothing is kept. The inventory works like staff mode's: the real items when the world hasn't reloaded since (lossless), otherwise the saved copy, which can't carry what the script API can't read (a shulker box's contents, a book's pages). Someone who was offline when it was given is noted the first time they're seen while it runs; someone never seen while it ran had nothing changed, so nothing is given back. While they're in staff mode, it waits until their real things are back. Grants are now checked every 10 seconds instead of every minute. `core/grants.js` keeps two new tables, `grantKeep` and `grantDue`; `features/grant.js` has `beginGrant`, `runGrantChecks` and `sendToSpawn`. The staff-lost rule that puts a creative player in survival steps aside while a grant's own gamemode is coming back (`gamemodeComingBack`), so they get the exact one they had, not survival.
- **/rtp flies out to look.** A script can't read blocks that aren't loaded, and the ground hundreds of blocks out isn't loaded until someone is near it. /rtp searched only from where you stood, so with the defaults (256 to 4,000 blocks) almost every spot it tried was unloaded and it nearly always said "Couldn't find a safe place". Now, after the warmup, the player is moved high over a random spot with slow falling, the game loads the ground, and they land on it if it's safe (just above the bedrock roof in the Nether). Water, lava or nothing to stand on: the next spot, up to eight, about two seconds each at most. If none works they go back where they started and the cooldown is given back. A spot already loaded is still taken at once.
- **Server ▸ Settings ▸ Teleportation** (was Travel; the id stays `travel`, so nothing saved moves). Wait times now covers every teleport: the warmup, moving cancels, a cooldown for spawn, warps and /tpa, and new server-wide cooldowns for /home, /back and /rtp (`teleport.homeCooldown`, `teleport.backCooldown`, `teleport.rtpCooldown`; a rank's own number still wins, and the defaults match the old built-in ones). "Staff skip warmups and cooldowns" now covers the warmup too: it read a built-in constant before, so switching it off still let staff skip warmups.
- **Private chat:**
  - A session is saved, so a script reload (/reload) no longer drops it while both people are still here. Before, the next thing either typed, still believing it was private, went to the whole room.
  - Accepting a request can no longer open a session over someone's existing one. That ended the old session without a word, and the old partner's next line went to the room. `startPair` refuses instead.
  - The request says `/praccept` and `/prdeny` on their own: `/praccept <name>` broke for a gamertag with a space in it.
  - A request that runs out is announced to both people, once.
  - Bare /prchat leaves a session you're in, as before; otherwise it now lists the requests waiting for you, with Ask someone else, or goes straight to the player list.
  - If private chat is switched off mid-session, the session closes and the line you typed isn't posted to the room.
- **Members wear no badge out of the box** (queued 2026-11-19). This was already so in code: only a badge someone picks shows. The badge seen on some members is the Admin+ team badge, which testers and devs always wear (2.12.2). `tests/badges.test.js` now holds it.
- Tests: `tests/grantend.test.js` (new: bare /grant, every end action, offline and reload, staff mode, the world's spawn), plus `privatechat`, `teleport`, `rtp`, `settingsui` and `badges`. 70 suites.

---
## 2.12.15 — 2026-11-19

**Bare /report opens the player list.**

The user: "you only have to type /report and it pops up with the playerlist if you don't select a player."

- `/report` alone now asks who first, from the same player list every command uses, with the reporter left off (the `player` parameter is mandatory, so the registry asks for it). Picking someone opens the form, which names them ("Reporting ...") and asks only what kind and what happened. `/report <name>` skips the list; naming yourself says "You can't report yourself."
- The form keeps its Who dropdown only when it is opened without a player.
- `tests/reportcommand.test.js`: the list, who is on it, the form, the filed report, and the self-report refusal.

---
## 2.12.14 — 2026-11-19

**Automod and /disguise are on hold.**

The user, 2026-11-19: "just put a hold on automod and /disguise since those aren't working".

- **All of automod** (`AUTOMOD_ON_HOLD` in `core/hold.js`). `installAutomod` listens for nothing, so ore alerts and break-rate alerts stop too, not only the chat parts held since 2.9.2. /admin ▸ Server loses its Automod button; the Server button and tile no longer say automod (the tile reads "Settings and more"); the automod switch leaves Ranks ▸ Permissions ▸ Server settings and the "Moderation, full" set; Credits stops listing it. The engine, its settings and its screens stay, and stay tested.
- **/disguise** (`DISGUISE_ON_HOLD`). The command isn't registered, so it doesn't exist in game, and its switch leaves Ranks ▸ Permissions ▸ Pranks. Anyone still disguised when this loads is turned back as they join, and leftover bodies are swept, as before. `tests/disguise.test.js` registers the command itself (`registerDisguiseCommandForTests`), so the engine stays tested.
- Bringing either back is one line in `core/hold.js`. `tests/hold.test.js` and `tests/ranks.test.js` check both holds.

---
## 2.12.13 — 2026-11-18

**Private chat shows its messages again, teleport requests are rebuilt, help can be searched, and chest menus draw lighter.**

From the 2026-11-18 recording and the user's list: "br chat doesn't work", "redo the whole tpa system", "make help way 100% better", "there is lag when you open /items and /invsee".

- **Private chat lost every message.** In the recording each /prchat line ended at the colon. `routePrivate` passed the message as a `\u0000` placeholder to swap in afterwards, but `render()` uses that same character as its own gap marker and strips it, so the words went with it. The message now goes in as itself, the way room chat does it; `render()` already keeps a message exactly as typed.
- **Teleport requests, rebuilt** (`features/tpa.js`).
  - A request pops up for the player asked, with Accept and Refuse. Closing it keeps the request waiting. A new My settings switch, "Teleport request pop-ups" (`tpa.popup`, on by default), turns pop-ups off.
  - Sounds: a chime when asked, a note when answered, the portal on landing.
  - Both people are told when a request expires or its sender leaves; before, it vanished silently (`takeLapsed` in `core/tpa.js`).
  - Asking the same player again waits 10 seconds, and 30 after a refusal, so a pop-up can't be used to pester anybody (`askWait`).
  - `/tpatoggle` turns requests to you off and on. `/menu` ▸ Travel ▸ Teleport requests shows who is waiting, your own request and both switches.
  - The warmup counts down on the action bar, once a second, for every teleport (`core/teleport.js`).
- **Help can be asked** (`/info`, and Help in `/admin` and `/menu`). Search by what you want to do; browse every command you can use by topic; each command has a page with how to type it (read from the command itself, so it can't go stale), examples, and Do it now when it needs nothing typed. A command without a written page still appears under More commands, and a page for a command that doesn't exist is never shown.
- **Chest menus draw each item once.** Every slot drew its item three times (normal, hovered and pressed), each with its own durability bar and picture copy, so a 54-slot `/invsee` built 162 item renders and the 72-slot one 216. Each slot now has one; the hover highlight and tooltip are unchanged (`item_visual` in `Admin+ RP/ui/adminplus_ui.json`).

None of this has been seen in game yet.

## 2.12.12 — 2026-11-14

**A new pack icon: the Admin+ plus.**

The user: "the icon shouldn't be the panel but it should be the plus, so no
line on top but the + is centered in the middle too. And a bit more around
... slap an Axiomation Syndicate below on the bottom of the pack icon".

1. **Both packs' `pack_icon.png`:** the five-tile plus (aqua, violet and pink
   tiles you could press) dead centre, on a stage in front of a faint wall of
   tiles, with a few loose tiles around it, and Axiomation Syndicate's mark and
   name along the bottom. It replaces the shield with the crown.
2. The old icon is kept in Obsidian, Admin+ ▸ Branding ▸ Old pack icon.

### Not checked
1. In game: how the icon looks in the pack lists and the world settings.

## 2.12.11 — 2026-11-14

**Axiomation Syndicate's name on Admin+.**

The user: "that is what we slap on everywhere, especially in the Admin+
Menus, so it says Axiomation Syndicate (C) 2026 or something like that."

1. **Every Admin+ menu** (Admin+ menus on the pack slider) has a footer:
   Axiomation Syndicate's mark and "Axiomation Syndicate © 2026", in the
   frame's quiet grey, under a thin rule. The content area is 13 pixels
   shorter to make room.
2. **About** and **/version** say "Axiomation Syndicate © 2026". **Credits**
   adds the year to its Axiomation Syndicate lines.
3. **The pack list:** both packs' descriptions end with "© 2026 Axiomation
   Syndicate".
4. The mark is a new texture, `textures/ui/adminplus/axiomation.png`, drawn
   with strokes thick enough for a few pixels.

### Not checked
1. In game: the footer's place and size in every menu, including tiles,
   forms and the tall text editor, and that © draws in the game's font.

### Checked
1. The menu file still parses; tests and the verifier below.

## 2.12.10 — 2026-11-14

**Beta is everyone's, and the pack slider picks the menus.**

The user: Beta "should become the default look yes, but we have to add a
switch that can switch it to normal".

1. **Every feature that was Beta-only is on in every world:** badges,
   Personalization in /menu, Settings as one page per group, < Code > as
   JavaScript, Automod's Checks pages, /disguise, and Back to defaults in
   Saved setups.
2. **The slider picks the menus.** Behavior Packs ▸ Admin+ BP ▸ the gear
   reads "Minecraft menus ——— Admin+ menus". New worlds start on Admin+
   menus. A world keeps what it had: one that was on Beta has Admin+ menus,
   and one that was on Default has Minecraft's menus, now with every feature.
3. **Minecraft menus** are the game's own. What only Admin+'s menus can draw
   falls back: Logs shows its list instead of the timeline, + New rank shows
   rows instead of cards, and /menu has no Profile card.
4. **A rank's Basics has no Name colour for anyone.** Players choose their
   own colours in /menu, behind the rank's Name effect switch. A Name colour
   a rank had saved no longer shows.
5. **A rank's screen is Basics, Permissions, then Badge,** after the two
   main doors.
6. The badge on Admin+'s panel says ADMIN+ instead of BETA LOOK. About says
   which menus are on.
7. **Credits:** "An Axiomation Syndicate project", the part of Overhang
   Studio that makes in-game mods.
8. **Why one slider:** a script can read only the behaviour pack's slider.
   Mojang's pack settings screen allows many switches, but for a behaviour
   pack it is still experimental (Microsoft's docs, checked 2026-11-14). So a
   Beta channel comes back after 3.0.0, once there is something new to put
   in it.

### Not checked
1. In game: both menus, a new world starting on Admin+ menus, and an
   existing world keeping its menus.
2. In game: every feature in Minecraft's menus, which only the tests have
   seen.

### Checked
1. The tests that checked Default's old screens now check that Minecraft's
   menus get the same features: badges, Personalization, Settings pages,
   JavaScript < Code >, the Checks pages and /disguise. Badges are tested
   with their own switch off instead.
2. 68 test files, 3,705 checks. Verifier: 0 problems.

## 2.12.9 — 2026-11-14

**Server presets is hidden, and the disguise looks are fixed from the game's
own log.**

1. **Server presets is hidden, not dropped.** The user: "since presets won't
   be here, not dropping it but hiding". Every place a player could see it is
   gone, in both looks:
   1. /admin ▸ Server shows Settings, Automod, Automation and Advanced. The
      Server button says "Settings, automod, automation and advanced".
   2. Ranks ▸ a rank ▸ Permissions ▸ Administrative ▸ Server settings has no
      "server presets" switch. Ranks that hold the permission keep it.
   3. The Manager template's third tick reads "Allowlist, Automation", which
      Manager has and Admin doesn't, instead of "Server presets".
   4. `/version` says how many ranks there are, without naming a preset.
      Credits' Discord line says "Help, updates and ideas:".
   5. Nothing was deleted: the screen, the four presets, the permission and
      /scriptevent are all still there. `SERVER_PRESETS_ON_HOLD` in
      `core/hold.js`, beside chat automod's hold, brings every place back at
      once.
2. **Logs ▸ Server** says "saved setups" in its hint, the name the panel uses,
   instead of "presets".

### Fixed: the disguise looks
A build carrying the 2.12.8 code, still numbered 2.12.7, ran in a world on
2026-11-14 (08:35 and 09:14). So the 2.12.8 note "Nothing has run in game"
was wrong. Its content log held 42 error lines naming the disguises:
1. **30 mobs: "model already has a locator armor_offset.default_neck that
   doesn't exactly match".** The game works out a neck point for every
   geometry a look lists, and the baby's differs from the grown-up's. A
   disguise is always the grown-up in its default variant, so the geometries
   it never draws (the baby, a cow's warm and cold coats, a sheared sheep, the
   copper golem's other poses) now point at the default one.
2. **The warden's glowing layers, the creaking's eyes and the magma cube**
   asked for names that none of the game's files define:
   `geometry.default_bioluminescent`, `geometry.eyes`, `material.opaque` and
   `material.glow`. Each is now given the part the game's own file names
   there. Without them the game can't draw those layers.
3. The look files keep the game's animation formulas. The user: "whatever
   makes it the most accurate".

### Tools
1. `tools/state.py` shows the build the game actually has. The user opens
   Admin+.mcaddon, which the game unpacks into folders like `Admin+v2(4)`, so
   the deploy folder (still 2.7.7) said nothing about what ran. It also counts
   content-log errors that name `adminplus:`; it said "problems none" about
   the 42 above.
2. CLAUDE.md: run `setversion.py` before the first `verify.py` of a version.
   `verify.py` rebuilds Admin+.mcaddon, and the user may open that file at any
   time, which is how the build above ran under the old number.

### Not checked
1. In game: Server's four buttons, the four Server settings switches, the
   Manager card and `/version`.
2. In game: after a world loads, the content log shows no `[Geometry]` or
   `[Molang]` error naming `adminplus:disguise_`. The warden shows its glowing
   spots and heart, the creaking its eyes, and the magma cube draws.
3. The magma cube's two names both get its one material, as its old look had.
   Whether the game draws it brighter than the real one is unseen.

### Checked
1. `tests/settingsui.test.js`: Server has four buttons and its button doesn't
   say presets; the hidden screen still asks for ideas on the Discord;
   Credits doesn't ask for preset ideas.
2. `tests/ranks.test.js`: no switch for the presets permission while hidden,
   and the panel still checks it. `tests/rankgap.test.js`: the mixed
   ready-made set is Tidying up now, since Server shape holds Settings alone.
3. `tests/disguise.test.js` (73): no look draws a baby geometry that differs
   from the grown-up's; the cow's coats and the sheared sheep are the default;
   a plain look lists one geometry; the warden, creaking and magma cube have
   the names the game asks for.
4. 68 test files, 3,714 checks. Verifier: 0 problems.

## 2.12.8 — 2026-11-14

**/disguise: become any mob that walks or swims. In Beta.**

The user: "add a /disguise that lets you disguise as anything. Sorta like a
morph mod, it uses the same technique as vanish, but without leaving the game
... skip flying mobs."

1. **`/disguise <mob>` turns you into a mob, and `/disguise off` turns you
   back.** Add a player's name to disguise someone below you. Typed alone, it
   shows the mobs as buttons, on land and in the water.
2. **76 mobs:** every mob that walks or swims, from Armadillo to Zombie
   Villager and from Cod to Zombie Nautilus. Flying mobs are left out, as
   asked: allay, bat, bee, blaze, ender dragon, ghast, happy ghast, parrot,
   phantom, vex and wither. A mob newer than the running game isn't offered.
3. **How it works:** you're hidden the way vanish hides you (invisible,
   armour and held items too, no name), with no "left the game" line. A body
   that looks like the mob walks where you walk and turns where you look. It's
   Admin+'s own entity: no AI, can't be hurt, pushes nobody, and no mob hunts
   it. A real mob couldn't be used: a script can't switch a mob's AI off, so a
   creeper would explode at people, and hostile mobs don't exist on Peaceful.
4. **The look:** each body names the game's own model, textures and
   animations; no Mojang model, texture or animation file is copied into
   Admin+. `tools/gendisguise.py` writes the 76 look files from the installed
   game. The copper golem shows its plain, unoxidized look, because its own
   look reads state only the game's mobs can have.
5. **Vanish and disguise together:** vanishing while disguised hides the body
   too, and coming out of vanish leaves you in your disguise.
6. **Its own switch:** Ranks ▸ the rank ▸ Permissions ▸ Administrative ▸
   Pranks ▸ disguise. Owner and Manager already have it, through every admin
   permission.
7. **It ends** with `/disguise off`, a factory reset, or leaving the game. It
   stays through death and dimension changes. Staff read lines like "Disguised
   Steve as a Pig", and Logs show them under Moderation.

### Fixed, in both looks
1. **Vanish keeps your own effects.** Coming out of vanish removed
   invisibility and night vision outright, so a potion drunk before vanishing
   was lost. They now come back with the time they had left. The user: "using
   /vanish to disappear and appear should not affect your current effects or
   invisibility".
2. A vanished player's name came back for one tick every 5 seconds: the
   nametag refresh wrote it, and the vanish loop blanked it again.

### Not checked
Nothing has run in game. To see: the body walks in step (its legs should
move, because it is pushed along rather than teleported), turns with you,
keeps up when you sprint, jump and fall, and follows you into the Nether. A
hit on the mob reaches you inside it where the hit lands within a player's
width. The content log will show any of the 76 look files the game rejects.

### Checked
1. `tests/disguise.test.js` (67): vanish gives effects back; Beta only and its
   own switch; no flying mob; every mob has a body and a look with matching
   names, no AI, no damage, no pushing, a hit-through hitbox, no game-only
   property, every variable set; the body appears, is pushed along, snaps when
   far, follows dimensions and is remade; vanish and disguise together;
   switching, off, another player, outranked, leaving, strays and factory
   reset; the mob buttons.
2. 68 test files, 3,703 checks. Verifier: 0 problems, all 79 entities have a
   look file.

## 2.12.7 — 2026-11-14

**Server settings overhauled: one page per group, every setting in its place,
and < Code > written as JavaScript. In Beta.**

The user: "it just feels like an absurd list of buttons that can be edited,
which is what confuses people and is what would need an Overhaul", and for
< Code >: "we actually make that JavaScript too, instead of how it is now".
Default keeps its Settings, Advanced and < Code > as they were, apart from the
fixes at the end.

1. **Each Settings group is one page.** Server ▸ Settings ▸ Chat (and every
   other group) opens as one page with a bold section for each thing in it,
   like + New rank's permissions, and a Save button. The way to the chat
   rooms moved to the Settings list, because a page of settings can't hold a
   button.
2. **Every setting has one home.** 39 settings could only be changed through
   Every setting or < Code >. 36 of them are now on the page they belong to:
   1. Chat: how a chat line, a broadcast, a private message, an emote, and
      the join, leave and greeting lines look.
   2. Names and tags: how a rank tag looks, its brackets, what goes between
      two tags, the tag for a player with no rank, and the name above heads.
   3. Moderation: how many chat lines and commands the logs keep, what lag
      clear never clears, the staff action line, and the /invsee icon nudge.
   4. Automod ▸ Checks: how far apart ores still count as one vein, how long
      before a vein is reported, the watched ores, and the break rate. The
      chat flooding numbers join them when chat automod comes off hold.
   5. Automod ▸ Chat screening: the four word lists, the words never
      flagged, and how many held messages are kept.
   6. Three stay in < Code > alone: the creator's own name, the Creator & Dev
      console, and the rank permission editor's style.
3. **Every setting is gone** from Server ▸ Advanced, since it only repeated
   the pages. Advanced is Saved setups, < Code > and Factory reset.
4. **Realm, Strict and Quiet are gone, in both looks.** The user: "it even
   has a preset somewhere like quiet, idk why we have that thing, shouldn't
   actually exist". A world's own saved setups stay. In Beta, Vanilla is
   **Back to defaults**: it counts the settings it will change and asks first.
5. **< Code > is written as JavaScript:** `const settings = { spawn: {
   radius: 16 } }`, one heading per group. Admin+ reads it and never runs it,
   because code run there could do anything, past every rank rule. A mistake
   names its line and saves nothing. The block's rules stay: a deleted line
   goes back to its default, a value of the wrong kind keeps what it had and
   names its line, an empty box saves nothing, and a name Admin+ doesn't use
   asks first. Two are better than the block's: a chat line that lost {MSG}
   keeps its own value instead of the default, and a group written twice in
   one `{ }` is a mistake to fix, where JavaScript would drop the first.

### Fixed, in both looks
1. The gap between rank tags starts as one space, and a space read as the
   number 0, so every save of Every setting ▸ Formatting or < Code > said
   "Not a number, left as it was: format.tagJoin".
2. The chat preview in Settings ▸ Chat showed `{BADGE}` and `{NICKNAME}` as
   written.
3. < Code >'s `preset =` line loaded nothing: the lines below it put every
   value back. Checked against 2.12.6, where a setup with a 9-second warmup
   left it at 2. Saying No to a name Admin+ doesn't use also no longer loads
   the setup anyway, and Logs' undo goes back to before the setup.

### Not checked
Not seen in game. The long pages use the same labels and dividers as + New
rank's permissions. The JavaScript is 3,889 characters, 11% longer than the
block (3,507); the 2.0.0 playtest found the box slow at 7,467.

### Checked
1. `tests/settingspages.test.js` (62): every setting but the three has one
   home; Default's pages are unchanged; Beta's pages, sections, Save, the
   colour-code tip, saving, refusing a line without {MSG}, the space between
   tags, a short reply saving nothing, Automod's sections, Advanced, Back to
   defaults, and the fixed preview.
2. `tests/jsconfig.test.js` (82): reading, text kept exactly, a line-numbered
   message for each mistake, nothing ever run, the written document reading
   back every setting exactly and fitting the editor, the save rules, setups,
   and Default's block and its setup line.

## 2.12.6 — 2026-11-13

**Admin+'s own look moves. In Beta.**

The user: "the second one that has animations, I mean everyone loves
animation right?"

1. **The aqua-to-pink flows.** The bar along the top of every Admin+ menu
   slowly drifts from aqua to pink and back, about once every five seconds.
   The BETA LOOK badge, the Select chip on template cards and the open Logs
   tab's underline flow with it.
2. **Menus rise into place.** A menu slides up 10 pixels as it opens, over a
   fifth of a second.
3. **The day markers on the Logs timeline pulse** softly.

### Built to fail safe
Each animation copies a pattern the game's own menus use: the flow is a flip
book like its loading bar, the rise a move like its pop-up messages, the
pulse a fade like its titles. If one doesn't play, the menu still looks right:
nothing fades in from invisible, and every move ends where the menu belongs.
The game doesn't say whether a flip book steps across its picture or down, so
the flowing picture works either way.

### Not checked
Not seen in game yet. A broken menu shows no error, so a screenshot will tell.

### Checked
`tests/look.test.js` (237): every animation used is defined and of a kind the
game uses, the menu ends in place, nothing is left invisible, every
aqua-to-pink picture flows, and the flowing picture holds every frame either
way and loops without a jump.

## 2.12.5 — 2026-11-13

**Logs, overhauled: a timeline with tabs and filters. In Beta.**

The user: "do a complete overhaul on logs and do what you think is honestly
best, in both style and layout, you see, like we added the sick feature for
template choosing for ranks, I want something distinct and for logs too, not
close to the template one of course." Default keeps the old Logs as they were.

### Layout
1. **Logs open on the log itself.** Before, there were six buttons (Actions,
   Chat, Commands, Players, Filter, Search) before a single entry.
2. **Three tabs across the top: Actions, Chat, Commands**, each with how many
   it holds.
3. **Three filters under them: Player, Kind, Search.** Player and Search work
   on all three tabs at once, so picking a player shows what they did, what
   was done to them, and what they said and typed. Kind narrows the open tab:
   moderation, ranks, land and the rest for actions; signs for chat; refused
   commands or command blocks for commands.
4. **One tap opens an entry.** It used to take two.
5. **An entry page** says what happened in words, then the kind, the details,
   and whether it can be undone. Undo is a button, or the page says why you
   can't. It also offers "Everything about" each person in it.

### Look (Admin+'s own, in Beta)
1. **Tabs** as a row, the open one underlined in Admin+'s aqua-to-pink.
2. **Filter pills** under them, lit aqua while a filter is set.
3. **Actions as a timeline:** a line down the left, a round picture on it for
   each kind of action (a hammer for moderation, a crown for ranks, a gear
   for the server, a shield for land and more), and a day marker such as
   "Today" where the day changes.
4. **Every entry is one plain sentence:** "Firelite banned Steve", "Modder
   muted Nova", "The server changed settings". The entry page no longer
   shows codes like "mod.ban". Automod is named Automod, and the server "The
   server", never "console".
5. Chat and Commands stay as readable text, grouped by day, since a
   conversation reads best run together.

### Unchanged on purpose
Who may read what: you only see what you could have been told, and anything
you were part of. Undo still needs the action's own permission and the rank
rules.

### Not checked
The new look hasn't been seen in game. The timeline, tabs and pills are new
pieces of Admin+'s resource pack, and only a screenshot shows whether the game
draws them right.

### Checked
`tests/logbook.test.js` (45, new): every action the scripts write has its own
sentence with no codes in it; Default keeps the old screens; tabs, pills,
pictures and day markers; one tap to an entry; the filters on every tab; the
reading rules; pages. `tests/look.test.js` (225): the timeline frame worked
out from its bindings, and every picture in the pack.

## 2.12.4 — 2026-11-13

**Name effects is your own switch, in Personalization ▸ Settings. In Beta.**

The user: "in personalization, there's obviously 'settings' and you can toggle
these on and off, for name it'll be Name Effects as a toggle. If it's off you
won't be able to see a way to change it until you turn it on. And this toggle
is basicly like if you wanted to turn it on and off yourself, the rank
settings give you the permission to do so."

1. **/menu ▸ Personalization opens on Settings**, your own switches. The first
   is **Name effects**. It starts off.
2. **While it's off there is no way to change your name effect**: the Name
   effect button appears only once you turn it on. Turning it off again hides
   your effect and the button, and keeps your colours for next time.
3. **Your rank still decides whether you may.** Without the rank's Name
   effect switch, Settings says it isn't switched on for your rank and where
   staff switch it on, instead of offering a switch that can't work.
4. **It isn't one of My settings.** Personalization keeps its own switches,
   which start off; My settings keeps the ones about being reachable, which
   start on.

### Checked
`tests/personalize.test.js` (61): Settings with and without the rank's
switch, the editor hidden while off and shown while on, colours kept while
off, and the switch read by the code that paints names.

## 2.12.3 — 2026-11-13

**Name effect is a rank switch only, and /menu has a Profile card. In Beta.**

### Name effect
The user, seeing a rank's Basics on the phone preview: "Wtf is name colour
doing here? It's supposed to be a toggle thing, also let's change it to 'Name
Effect' and it's supposed to be in permissions under a personalization
section".
1. **In Beta a rank's Basics has no Name colour any more.** A rank no longer
   gives its players a colour or moving effect; its saved one stops showing in
   Beta. Default keeps the list and works as before.
2. **The rank switch is now called Name effect**, still under Permissions ▸
   Member ▸ Personalization and still off until it's switched on. Players
   with it pick their own effect in /menu ▸ Personalization ▸ Name effect.
   The switch's id changed with its name, which is safe because no 2.12 build
   had run in a world.
3. **Server ▸ Settings ▸ Names and tags says Name effects in Beta**, and that
   players pick their own in /menu. On Default it still says Name colours,
   set in each rank's Basics.
4. Your own name colours from the creator identity are untouched.

### The Profile card
The user: "in /menu, you can see your skin and then right by it it has your
rank, and stuff".
1. **/menu has a Profile card above its tiles**, under a "Profile" heading.
   It can't be pressed.
2. **On the left, your own player model**, drawn by the same piece of the
   game that draws you in the inventory, so it should show your real skin,
   its head following the cursor as it does there.
3. **Beside it:** your name in your name effect, your gamertag if you go by
   another name, your badge and tags, how long you've been here, and any
   warnings or mute. Six lines at most.
4. On Default /menu is exactly as it was.

### Not checked
The card has not been seen in game. Whether the game draws the model inside
a form like this, and at what size, needs a screenshot.

### Checked
`tests/personalize.test.js` (46): the switch's new name, Basics without Name
colour in Beta and with it on Default, a rank's effect hidden in Beta, the
settings words in both looks. `tests/look.test.js` (200): the card shows only
for /menu, hides the plain body, holds the model and the body, and has
nothing to press; /menu on Default is unchanged.

## 2.12.2 — 2026-11-13

**The whole Admin+ team always wears the Admin+ badge, even over a rank's
own. In Beta.**

The user: "no matter what, you will always get the admin + badge ... the
admin+ badge marks who is a true cooperator of the admin+ team. even if you
have an owner tag you still get admin+ over the crown".

1. **Creator, Dev, Tester and Media all wear the Admin+ badge.** Before, only
   the creator and the devs did; testers wore the flask and Media the camera.
2. **It wins over any rank's badge.** A team member who is an owner shows
   "| (Admin+ badge) | [Owner]", not the crown. Their tags stay what the world
   gave them; only the badge changes.
3. **It shows even when their rank gives no badge**, such as VIP's gem being
   replaced, or a rank whose tag was blanked.
4. **The Badges switch and rank tags off still hide it**, as they hide
   everyone's. On Default there are no badges at all.
5. **The camera badge from 2.12.1 is gone** ("the media badge should probably
   go"). It was the last picture on the badge page, so no other badge moved,
   and the game's logs show 2.12.1 never ran in a world.
6. The flask stays a badge any rank can pick; testers just don't wear it.

### Checked
`tests/badges.test.js` (97): the team badge over the crown and over VIP's gem,
in chat, on a room line and in player lists, in both styles, and hidden by the
Badges switch and by rank tags off. A non-team owner keeps the crown.

## 2.12.1 — 2026-11-13

**Permissions is right under the Template cards again, and an Admin+ Media
badge.**

### The Template screen (Beta)
The user's screenshot of + New rank ▸ Template: "you have to scroll really far
to reach permissions".
1. **The row of cards was as tall as all four cards stacked.** A side-by-side
   row sized `100%c` adds up its children's heights, so four 180-pixel cards
   made a row 720 tall, drawn in its top 180, with 540 empty pixels before
   Permissions. The screenshot's scroll bar measured the whole list at 786,
   which is exactly that. The row is now as tall as its tallest card
   (`100%cm`, which the game's own files use 102 times for this).
2. **The tile menus had the same mistake** (/admin, /menu): the two columns'
   heights were added, so a tile menu could scroll on past its last tile. Not
   seen in a screenshot; it follows from the same rule.
3. Hidden copies of buttons take no room, so cards and tiles are still made
   the same way.

### Admin+ Media
1. **A new team badge, Admin+ Media**, for the people making Admin+'s videos,
   in the same colours as Creator, Dev and Tester. The user's spelling:
   "§bAdmin§d+ §l§eMedia".
2. **The Media list in `core/ranks.js` holds one gamertag: `eXeinty404`**,
   who is helping make the showcase video.
3. Like the Tester badge, it gives no permissions, no weight and no Creator &
   Dev console, and a world's own rank replaces it.
4. **In Beta it wears a new camera badge**, added at the end of the badge
   page so no badge already in a world moved. Any rank may pick the camera,
   like the flask; only the Admin+ badge is the team's alone.

### Checked
`tests/look.test.js` (181, three new: no stack of ours adds up its children
across), `tests/ranks.test.js` (280, the Media badge), `tests/badges.test.js`
(87) and `tests/console.test.js` (26).

## 2.12.0 — 2026-11-13

**Personalization in /menu: choose your own name colours. In Beta.**

The user's idea: "a personalization area, sort of how discord does it". It
starts with the name.

### Personalization
1. **A new Personalization button in /menu** (a tile in the Beta look), open
   to everyone.
2. **Name colours:** four boxes, Colour 1 to 4. Each takes a colour code, like
   c or §c, and the codes are shown in their own colours above the boxes,
   Bedrock's extra ones (g, h, i, j, m, n, p, q, s, t, u, v) included. Empty
   boxes are skipped:
   - one colour makes a still name;
   - two to four shift along the name like the built-in effects, each colour
     held for two letters and then running back, so the wave is smooth;
   - all empty turns it off, and the rank's own effect shows again.
3. **It shows above the head and in chat** (chat shows one still frame, since a
   chat line can't move). A player's own colours beat their rank's effect.
4. **A box that isn't a colour** says which one and asks again with
   everything kept.

### Who can choose colours
**A rank switch, off until you turn it on.** The user: the colour shift is
"rank specific, so it would have to be turned on for the rank, it is tagged
under personalization and 'Name Color'". Every rank's Permissions ▸ Member now
has a **Personalization** section with one switch, **Name colour**. Without
it, Personalization still opens and Name colours says it isn't switched on for
their rank and where staff switch it on. Switched off later, a player's
colours stay saved but stop showing. The long permissions list in + New rank
has the section too.

### Not in this version
1. Display names stay with staff (/nick, a player's Display screen).
2. Protecting names from lookalikes ("Firelie" for "Firelite", names worked
   out from gamertags) waits for automod in 4.0.0, the user's call. The exact
   copy rule from 2.10.1 still stands.

### Checked
`tests/personalize.test.js` (38): the colour wave, the switch and where it
sits, the screens in both looks, choosing, wrong boxes, the rank's effect and
the switch going off. `tests/ranksui.test.js` and `tests/rankgap.test.js`
follow the new section.

## 2.11.7 — 2026-11-13

**The Admin+ badge belongs to the Admin+ team.**

In the 2.11.6 playtest a player made a rank called "ADMIN+ CREATOR". It showed
no badge, which is how it could be told from the real one, but anyone allowed
to edit ranks could have given it the Admin+ badge and made it look exactly
the same. The user: "admin+ badge is specific only to me and other devs now".

1. **Only the creator and the devs wear the Admin+ badge.** Testers keep the
   flask.
2. **A rank's Badge screen no longer offers it**, and picking it is refused
   even from a screen left open since before the update.
3. **A world's own rank that already picked it** goes back to its default: the
   ban hammer for a staff rank, no badge for any other.

### Seen in game (2.11.5, 2026-11-13)
The badges and the template cards again; your Admin+ badge shows in Staff chat.

### Checked
`tests/badges.test.js` (84, eight new).

## 2.11.6 — 2026-11-13

**Rename lines say the old name and the new one, and who really did it.**

In the 2.11.5 playtest a player renamed themselves to look like the creator,
and staff read "[Firelie: Changed own display name to Firelie]": the line
named them by their NEW name and never said what it was before. The user:
"it still doesn't show the previous name then changed to new one".

1. **In any name change, the person who did it is named by gamertag**, so a
   new name can't hide who chose it: "[eXeinty404: Changed own display name to
   Firelie]".
2. **The old display name is said when there was one**: "Changed own display
   name from Bob to Firelie", "Renamed Midnight from Bob to Rob", and
   clearing reads "Cleared Midnight's display name (was Bob)". A gamertag in
   a colour doesn't count as a name of their own, so "Renamed Midnight to
   Rob" stays as it was.
3. **Names in these lines are plain**, so a coloured name can't recolour the
   rest of the line.
4. Every other staff line still names the actor by display name.

The old name was already kept with each rename for Logs undo; it now also
reaches the spoken line (`record()` passes it to `announce()`).

### Seen in game (2.11.5, 2026-11-13)
Badges sit level with the words in chat and in the rank list, and the template
cards are right: small badges, text-sized ticks, no stray bold, Owner's
warning inside its card.

### Checked
`tests/audit.test.js` (81, nine new), including a rename recorded the real way
and heard by staff.

## 2.11.5 — 2026-11-13

**Badges and ticks drawn at text size, and the template cards fixed, after the
user's first look at 2.11.4 in game.**

### Badges
1. **They drew four lines tall.** The user's screenshots showed every badge
   covering the chat lines above and below it, and the template cards' titles.
   The game draws a picture from a font page at one of its pixels per picture
   pixel, centred on the line, and never shrinks it. The badges filled their
   whole 32-pixel cell, so they came out 32 pixels tall beside 7-pixel
   capitals. 2.11.3 had assumed the game shrinks them to one letter; it
   doesn't.
2. **Now 10 pixels, centred in the cell**, like the game's own icons (page E0
   keeps 9 to 23 pixel icons centred in 32-pixel cells). One chat line tall.
3. **The tick on the template cards is about as tall as a capital** (7 by 5
   pixels) instead of twice the text.
4. `tools/genbadges.py --preview` now draws badges beside the game's own
   letters at their real size, reading the font out of the game's install. The
   old preview shrank the badges, which is how the size went unnoticed.

### Template cards
1. **Bold no longer runs down the whole card.** In game a colour code doesn't
   end bold, so each card's name made every line under it bold. The name now
   ends in `§r`.
2. **Owner's warning stays inside its card**: "Only for someone you fully
   trust." Cards are 176 tall instead of 160.

### Seen in game (2.11.4, 2026-11-13)
1. The bars work: "| (badge) | [Admin+ Creator]" in Players and "General |
   (badge) |" in chat.
2. The four template cards stand side by side.

### Checked
`tests/badges.test.js` (every badge at most 10 pixels and centred, the tick
no taller than a capital), `tests/look.test.js` (card height),
`tests/ranksui.test.js` (card names close their bold, Owner's short warning).

## 2.11.4 — 2026-11-13

**+ New rank in short steps, template cards for staff ranks, and one badge
per player between bars.** All of it is the user's design from 2026-11-13,
in both looks.

### + New rank, in steps
The one long form is now short steps, and each rank type takes only the
steps it needs:
1. **New rank:** name, Bold, Italic, font and type, with a Continue button.
   "Also gets everything from" and "Put it just below" are gone from it.
2. **Template (Staff only):** Mod, Admin, Manager or Owner, or Permissions to
   pick each one yourself. In the Beta look the four are cards side by side,
   like Discord's role templates: badge and name, one line, ticks for what it
   gives, and Select. The Owner card says it is as strong as the owner. A
   template copies its permissions and its badge once.
3. **Permissions:** one long form with every switch, a bold title and a
   divider per section, instead of buttons that lead to sections. Staff ranks
   get all 8 sections (46 switches); other ranks get "What they can use".
   The basics start switched on, copied from the new players' rank.
4. **Where it goes:** "Put it above" any rank below yours, or At the bottom.
   It starts just above the new players' rank.
5. **Create this rank?:** the tag as it will look in chat and a summary, then
   Back or Create. Every path ends here; Back keeps what you chose.

Staff: 1, 2, (3 with no template), 4, 5. Default: 1, 3, 4, 5. Unlisted: 1, 3,
5. Cosmetic: 1, 5. Closing any step makes nothing.

The four templates' permissions are placeholders, the shipped Server ranks
flattened, until the user sets them (`core/rankTemplates.js`).

Only places below your own rank are offered, only switches you have yourself
are listed, and a template that gives more than you have is hidden. Create
checks all of it again.

### One badge per player
1. **Only Staff and Default ranks wear a badge.** Cosmetic and unlisted ranks
   have no Badge button.
2. **A player wears one badge,** from the rank their main tag shows, in front
   of every tag and between bars: "General | (badge) | [Owner] [Builder]" on a
   line labelled with its chat room, "| (badge) | [Owner]" everywhere else,
   above heads included. The user's words: "General | (badge) | {ranks}" and
   "for normal view: | (badge) |".
3. A new `{BADGE}` token in the chat, chat room, nametag and private chat
   formats. Right after a bar (the one after the room's name) it shares that
   bar. No badge leaves no empty bars. Worlds that changed a format keep
   theirs and add `{BADGE}` where they want it.

### Under the hood
1. `modal()` draws section titles and dividers, names its button
   (`{ submit: "Continue" }`), and with `strict` refuses answers that don't
   line up with the fields (`INCOMPLETE`), so a short reply saves nothing.
2. The Beta list frame draws card-marked buttons (`CARD`, `§j§c§a§s`) as cards
   in a row above the other rows, built like the tiles.
3. A green tick on the badge page (U+EA20) and four card strips
   (`stripe_mod` and so on), drawn by our own tools.

### Checked
`tests/ranksui.test.js` (124), `tests/rankgap.test.js` (63),
`tests/badges.test.js` (71) and `tests/look.test.js` (174). 63 test files,
3,263 checks.

## 2.11.3 — 2026-11-13

**Badges redrawn, the badge moves in front of the tag, and renames say what
changed.**

### Badges
1. **Redrawn as flat, bold shapes.** The user found the first symbols'
   pixel art "sloppy", the ban hammer most of all, and sent Twitch's and
   Discord's badges as the style to aim for. Every symbol is now built from
   shapes (bars, rectangles, circles, arcs) at eight times the size and then
   shrunk, so edges are clean and angles true: the ban hammer is a gavel
   whose head sits square across its handle. Nothing is copied from the
   references.
2. **A sword joins**, so there are 12.
3. **32-pixel pictures**, the size the game's own smooth icons use. They
   still draw one letter tall.
4. **The badge goes in front of the tag**, outside the bracket:
   `<badge> [Owner]`. The user: "I feel like thats how it should be".

### Renames
The staff announcement for a display-name change read "Renamed Midnight to
Midnight" in a playtest. It was built after the rename, so it named the
player by their new display name. It now names them by gamertag, and:
1. A new name: "Renamed Midnight to Bob".
2. The same letters in a new colour: "Changed the look of Midnight's name".
3. Your own: "Changed own display name to Bob" and "Changed the look of own
   name", the way the game says "Set own game mode".
The messages to the player and the person who did it say "now looks like"
when only the look changed.

### Checked
`tests/badges.test.js` (52) and `tests/audit.test.js` (72, six new).

## 2.11.2 — 2026-11-13

**Rank badges, in Beta.**

The user's idea: badges like the little ones on Twitch and Discord, "not their
way, but our way. In our theme and style", on rank tags and "to the buttons
instead of putting staff". Of the first previews they liked two styles, so
both ship.

### What it does
1. A small picture before each rank's tag, in chat and above heads:
   `[<badge> Mod]`.
2. In the rank list, a staff rank shows its badge instead of the word staff,
   on one line.
3. Ranks ▸ a rank ▸ Badge picks one of 11: Crown, Ban hammer, Shield, Star,
   Gem, Heart, Bolt, Pickaxe, Flask, Check and Admin+, or No badge.
4. Until a badge is picked, the owner wears the crown, admins the shield,
   managers the star, mods and every other staff rank the ban hammer, VIPs
   the gem, and the Admin+ team its own mark. Other ranks wear none.
5. Server ▸ Settings ▸ Names and tags ▸ Badges turns them off, or switches to
   the classic style: coloured squares instead of Admin+'s dark tiles with
   the aqua-to-pink bar.
6. Beta only. On Default, tags and buttons are exactly what they were.

### How it works
1. Minecraft draws pictures inside text from glyph pages. Admin+ draws its
   own page, `Admin+ RP/font/glyph_EA.png`, with `tools/genbadges.py`: row 0
   is the Admin+ style, row 1 the classic. Page EA is used by neither the game
   nor any pack installed on the PC it was made on.
2. `core/badges.js` names each picture by its place on the page.
   `tests/badges.test.js` checks the two agree, that every picture is drawn
   and nothing else is, and that Default never changes.
3. The ban hammer is a mace shape drawn from scratch, because Admin+'s Ban
   Hammer is a real mace in game.

### Not seen in game yet
How big a badge draws next to text, and whether it lines up with the words.

## 2.11.1 — 2026-11-13

**Admin+'s own look, fixed after its first test, and the slider starts on
Default.**

The user tested 2.11.0 on Beta and sent a screenshot: the frame showed, but
squashed, and /admin had no tiles. They also found the slider had started on
Beta.

### Fixed
1. **Squashed shapes.** The game keeps a picture's own shape unless told not
   to, so the panel's colours drew as a square and a thin strip, and the BETA
   LOOK badge as a line through the words. Every picture of Admin+'s now
   stretches to its box, and buttons draw their faces the same way.
2. **No tiles.** The grid the tiles were drawn in showed nothing in game.
   Tiles are now two columns built the way the game builds its own menu
   lists. Each tile is made in both columns and shown in one.
3. **A small frame.** The frame came out at its smallest size, 225 by 200,
   because the panels above it had no size. Both are now full screen, and the
   smallest size is 300 by 200 so two columns of tiles still fit.
4. **The slider started on Beta.** The game now ranks subpacks by a field
   that needs an experimental manifest, so Admin+'s two tie, and on a tie the
   game picks the last one listed. Default is now last: the slider reads
   Beta, then Default, and new worlds start on Default. A world that already
   has a setting keeps it, so check the gear on yours.

### Checked
`tests/look.test.js` now checks that every picture stretches, that each tile
shows in exactly one column, and that the words fit at the frame's widest and
narrowest. `tests/channel.test.js` checks the new order.

### Not seen in game yet
All four fixes. If the tiles are still missing, the next try is a single
column of tiles.

## 2.11.0 — 2026-11-13

**Admin+'s own look, in Beta.**

The user approved the concept on 2026-11-13: "Yes the UI is perfect, we can
start on that." It is the first thing behind the Default ↔ Beta slider.

### What it looks like
1. Every Admin+ menu and form opens in Admin+'s own frame: a dark panel with
   the aqua-to-pink bar, "Admin+" and the screen's name in the title bar, a
   BETA LOOK badge and a close button.
2. /admin and /menu are drawn as tiles, two to a row. Each tile has a pixel
   icon, a stripe in its section's colour, its name in white and one short
   line.
3. Other menus are dark rows that light up with an aqua edge. Section labels
   are grey, and dividers are thin lines.
4. Forms keep the game's own switches, sliders and boxes, on the dark panel.
5. Text chosen for the game's light grey buttons is lifted so it stays
   readable: black becomes white and dark grey becomes grey. The value in a
   text box is never changed, because that is what gets saved.

### How to turn it on
Behavior Packs ▸ Admin+ BP ▸ the gear ▸ slide to Beta. On Default every menu
is exactly what it was.

### How it works
1. `core/look.js` adds a hidden marker to a form's title only when the slider
   is on Beta: `§b§e§t§a`, plus `§q§u§a§d` for tiles. Like the multi-line
   editor's marker, it is all colour codes, so nothing prints.
2. `Admin+ RP/ui/server_form.json` draws a marked form in Admin+'s frame
   (`ui/adminplus_beta.json`) instead of the game's.
3. The textures are drawn from scratch by `tools/genlook.py`: flat colours,
   two gradients and 12 tile icons taken from the concept. No game texture is
   copied.
4. `tests/look.test.js` works out from the pack's own bindings which frame
   shows for each kind of title, and checks that every texture and control
   exists, that Default is untouched and that every tile's text fits.
   `tests/multiline.test.js` now does the same for the four kinds of form.

### Not done yet
1. Not seen in game. The layout copies patterns from the game's own 1.26.45
   menu files, but a mistake in a resource pack's menu only shows when the
   game draws it.
2. Still to come from the concept: switches and drop-downs in Admin+'s
   colours, the 16 colour codes as squares, the rank list's number and type
   on each row, and the code editor's error box and colours.

## 2.10.1 — 2026-11-12

**The exploit check, and the Default ↔ Beta slider.**

### Exploits closed
The user asked for anything that works but wasn't added on purpose to be
closed, with this example: "changing a display name through other means than
/nick or display in admin".
1. **Chat and name lines always show who is talking and what they said.** A
   chat line, emote, private message or nametag format that left out {MSG},
   or {NAME} and {NICKNAME}, could make every player "say" one fixed line or
   wear one name. A tester did this with a Saved setup. Such a format is now
   refused when saved, dropped from a Saved setup or the text editor with a
   note saying so, and ignored if a world already has one.
2. **Nobody gets a display name another player already goes by.** /nick and
   Display refuse another player's gamertag or display name, whatever the
   colour codes or capital letters.
3. **Frozen players stay put.** /spawn, /home, /back, /rtp, /warp and /tpa
   checked nothing, so a frozen player could teleport away. Every teleport now
   refuses while frozen, including one already counting down.
4. **Colour codes in chat need a permission.** Anyone could type § codes to
   make a fake rank tag or system line. Typed codes now need "Colour codes in
   chat" (Chat permissions). Without it the codes are taken out and the words
   stay. Owners, operators and the staff ranks of the built-in rank lists have
   it. It covers chat, private messages and emotes.
5. **Automations follow the rank order.** Anyone with the Automation
   permission could turn off, rewrite or delete an automation saved by someone
   above them. Now only its saver, or someone who outranks or equals them, can
   change it. Others can only try it.

Checked and already safe: mutes hold in /pm, /r, /me, /emote and private
chats.

### The Default ↔ Beta slider
1. Admin+ BP now has a slider in its pack settings, the gear beside it in a
   world's Behavior Packs, reading Default then Beta. The user asked for it,
   like the slider RTX packs have.
2. It is the pack's subpacks, the same thing the Lifesteal pack on this PC
   uses. New worlds start on Default.
3. Help ▸ About and the game log say which one is on. Nothing is in Beta
   yet; Admin+'s own look will be the first.

## 2.10.0 — 2026-11-12

**Automation: automations that run by themselves, written in a text editor.
And one main tag per player.**

A new section with its own switch (Server ▸ Settings ▸ Automation). The user
asked for it after King bacon6016 showed how much a world can do with a few
lines of text.

### Server ▸ Automation
1. A list of automations, each with its own on/off, like the automations in
   Apple Shortcuts.
2. + New automation asks for a name, then opens the tall text editor with a
   short example in it. The instructions sit above the box.
3. A mistake doesn't save. The editor opens again with the same text and the
   problem on top, such as "Line 2: I don't know 'tel'. Did you mean tell?"
4. An automation's page shows when it runs, whether it's on, who saved it,
   when it last ran and its last problem. Its buttons are Edit, Turn off (or
   on), Try it on me, Rename and Delete.
5. Try it on me says what the automation would do for you, and does nothing.
6. How to write automations shows an example of everything.

### The language
1. `when join`, `when first join`, `when leave`, `when chat`, `when death`,
   `when respawn`, and `every 5 minutes` (10 seconds at the shortest).
2. `if (...) { } else { }` with ==, !=, >, <, >=, <=, contains, starts with,
   ends with, and, or, not, has rank "VIP", is staff and chance 10%. The
   user's own form works: `if({Rank} == "Owner") {`.
3. Words in braces, the same as chat formats: {NAME}, {NICKNAME}, {RANK},
   {MSG} and {ONLINE}. Capital letters don't matter.
4. It can say, tell, tell staff, show a title or text above the hotbar, play a
   sound, send to a warp, give a rank (for a set time, if you like) or take
   one, wait, and stop. In `when chat` it can also cancel a message or
   replace its words.

### Rules that keep it safe
1. An automation can only do what the person who saved it can do: say needs
   Broadcast, warp needs Teleport, give and take rank need Give ranks and a
   rank they could give themselves, and cancel and replace need Mute. This is
   checked on saving and again on every run.
2. An automation never gives or takes a rank from the person who saved it.
3. One run does 20 things at most, its waits add up to 10 minutes at most,
   and one automation has 20 runs waiting at most. Three problems in a row
   turn it off, and Logs say why.
4. When an automation stops or changes a message, Logs keep the real words
   and staff who can see that player are told. Server ▸ Settings ▸
   Automation ▸ "Automations can change chat" turns cancel and replace off.
5. Messages an automation sends never start `when chat`, so automations
   can't set each other off.
6. A world can have 50 automations at most.

### One main tag
1. A player shows one main tag: their highest Default or Staff rank. Two staff
   ranks show only the higher one, and a staff rank replaces the default one.
   This is the user's rule.
2. Cosmetic ranks are the extra tags. They follow the main one, in the
   holder's own order.
3. Every rank still counts for what they can do. A player's rank page now
   lists the ranks they hold that don't show as a tag.

### Also
1. Server ▸ Automod's button says chat automod is on hold.
2. Credits: King bacon6016 is "tester, and the spark for Automation".

## 2.9.3 — 2026-11-12

**Factory reset wipes everything, Help you can read, and a chat archive.**

### Factory reset is a complete wipe
1. Factory reset now wipes Admin+ completely, as if it had just been added to
   the world. The user asked for this. Before, it only put settings back.
2. It deletes ranks and who has them, bans, mutes, warnings, warps, spawn,
   homes, land claims, chat rooms, reports, logs, floating text, settings and
   Saved setups. Keys left by older versions go too. Other packs' data is not
   touched.
3. What belongs to players is handed back first. Staff in staff mode who are
   online get their things back. Staff who are offline keep their stowed
   things and get them back when they join. Vanished players are shown again,
   and frozen players can move again.
4. Everyone online gets the starting rank again. One log line says who reset
   it, and everyone is told.
5. Only an operator can do it, and it asks twice: a confirm that lists what
   goes, then typing RESET.
6. Admin items handed out before stop working, because their signature is
   part of what is wiped.
7. To put only the settings back, use Server ▸ Advanced ▸ Saved setups ▸
   Vanilla.

### Glitches found on the way
1. A player who was vanished when their record went, such as by a reset while
   they were away, stayed invisible with nothing to undo it. Joining now shows
   them again.
2. Floating text whose record went while its chunk was unloaded stayed for
   good on a world with no other floating text. It is now removed when its
   chunk loads.
3. Reports and warnings made in the same millisecond could get the same id.
   One report then replaced the other, and taking back one warning removed
   both. Ids now use a counter. A test that failed once in a while found it.

### Readable buttons
1. Help, Credits and "What can I do?" were grey on the grey button, so they
   were hard to read in game. They are black now.
2. The other grey button titles are dark grey now: Search, Move up and down,
   Dismiss, Remove one, Keep editing, A number, Everyone seen, and Change the
   tag order.

### Chat archive
1. `python tools/chatarchive.py` copies every chat line from the game's logs
   into `notes/chat-archive/chat.jsonl`, never twice and with nothing
   filtered. It is for training moderation later, stays on this PC, and git
   ignores it. The first run kept 2,300 lines, from 2 September to 12
   November.

## 2.9.2 — 2026-11-12

**Chat automod on hold, smaller section titles, and colour-code help the
Essentials way.**

### Chat automod is on hold
1. Chat screening holds nothing, and chat flooding warns and mutes nobody,
   whatever the settings say. The user asked for a complete hold.
2. Server ▸ Automod shows Chat screening greyed out and marked "On hold".
   Pressing it opens nothing and says it is on hold.
3. Checks leaves out the Chat flooding switch. Ore alerts and fast breaking
   carry on.
4. Messages held before this stay in Held messages until staff allow or
   delete them.
5. Nothing was deleted, and it is all still tested. `CHAT_AUTOMOD_ON_HOLD` in
   `core/hold.js` brings it back.

### Section titles
1. In the Ranks list, "In the order" and "Cosmetic and unlisted" drew too big
   between the dividers. They are now bold text at the normal size.

### Colour-code help, the Essentials way
1. Minecraft Essentials explains colour codes with an example in the box and a
   "!" tooltip that ends in §. Admin+ now does the same in its own words:
   "Colour codes start with this sign: §". A § at the very end has no letter
   after it to hide.
2. The tooltip is on every box that takes colour codes: a rank's Name and Chat
   colour, a player's display name, chat room names and warp names. Empty
   boxes show an example, such as "Example: §eHelper".
3. The help no longer says "the section sign". `&` stays out, because it
   isn't a Bedrock code.

### Help fixes
1. Help ▸ Staff tools said to type `/kick Steve`, but Admin+ has no `/kick`.
   Typing it runs the game's own command, which needs operator. It now points
   to /admin ▸ Players ▸ a player ▸ Actions ▸ Kick.
2. Help ▸ Chat says "Chat rooms", not "Channels". It no longer promises an
   automatic mute for spam while that is on hold.

## 2.9.1 — 2026-11-12

**Colour-code help that shows in game, a Tester badge, and thanks in Credits.**

### Colour-code help
1. Help that wrote `§§` to show the section sign showed nothing in game. The
   game hides `§` and the character after it, so `§§` vanishes. Seen in a
   screenshot from the user's world.
2. The help now names the section sign in words: a rank's Name and Chat
   colour, a player's display name, chat room names and warp names.
3. The row of codes under a rank's Name still shows each code in its colour.

### Admin+ Tester
1. A new pack badge, `Admin+ Tester`, in the same colours as Creator and Dev.
   Like them, it carries no permissions, adds no weight, and shows only while
   the player holds nothing but the starting rank.
2. Testers get no Creator & Dev console.
3. The tester list in `core/ranks.js` holds one gamertag: `King bacon6016`.
   It is named here so world owners can see who wears the badge.

### Credits
1. Help ▸ Credits has a new section, "Testers and thanks". King bacon6016 is
   in it, as a tester and the spark for Automation, which is coming.
2. The last three lines that joined two thoughts with " — " (two in Credits,
   one in the command log) now use a comma or a colon.

## 2.9.0 — 2026-11-12

**World tools: `/wts`, the Omnitool, and spawn as an area.**

A new section with its own switch (Server ▸ Settings ▸ Omnitool ▸ General),
designed by the user.

### /wts
1. `/wts` (or `/worldtools`) opens World tools. Staff with the new Omnitool
   permission (Staff tools ▸ Omnitool) get the Omnitool from it.
2. Land claims are in World tools too, for everyone, while claims are on. With
   claims off, a player without the Omnitool permission can't open `/wts`.

### The Omnitool
1. A stick for admins that selects areas the way WorldEdit does. It never
   edits blocks: WorldEdit already does that, and does it well.
2. Left click a block sets pos1, right click sets pos2, and the block is never
   broken or used. Shift + right click saves or cancels while editing.
3. It changes look between a stick, a blaze rod and a breeze rod, all with
   the enchant shine, using the game's own textures. It doesn't change while
   it's in your hand, and it can't be dropped while you're editing.
4. A white dotted outline shows the selection: corners and edges for a box,
   three rings for a sphere. Only the person using it sees it, unless
   "Everyone sees the outline" is on.
5. A selection clears when its owner leaves, or after 10 idle minutes (a
   setting).

### Spawn as an area
1. The first time, the Omnitool asks: "Do you want to enable Spawn through the
   Omnitool?" Yes sets simple spawn (a point and a radius) aside.
2. Pick a shape (sphere first, or cuboid), click the blocks, then confirm.
   For a sphere, pos1 is the centre and pos2 sets the radius. For a cuboid,
   they're opposite corners.
3. The first time, it asks where `/spawn` sends players: Set spawn point
   (click a block), Keep current, or Don't set spawn (turns `/spawn` off).
4. Once spawn exists, a click offers: Flash the border (about 10 seconds),
   Recalibrate, Set spawn point, Settings, and Delete at the bottom.
5. Delete, or turning "Spawn through the Omnitool" off, puts simple spawn
   back exactly as it was: its point, and each setting stored or not.
6. Spawn protection uses the area while Omnitool spawn is on. Places ▸ Warps
   and spawn shows the area and the same settings.

Tested under Node: 54 suites, 2,752 checks. The new `tests/worldtools.test.js`
has 61 checks; with Delete's restore switched off, 7 of them fail. **Not yet
run in game**: clicks, the outline, the item looks and the lock all need a
world.

## 2.8.8 — 2026-11-12

**Every line players read, rewritten to be plain.**

The user asked for every screen and message to follow the 7 C's (clear,
concise, concrete, correct, coherent, complete, courteous), after spotting
"Where it lives" in Credits. All of the roughly 2,400 strings in the scripts
were read, and about 500 were rewritten. What changed, by kind:

1. **No more dashes as joiners.** 125 lines used " — " to glue two thoughts
   together. Each is now two sentences, or a colon, or "so". The three left
   are in console logs no player sees.
2. **One word for one thing.** "Display name" everywhere (not nickname or
   account name), "chat room" (not channel), "settings" (not config or
   values), "rank list" (not ladder), "a player" (not somebody), "expires"
   (not lapses), "Saved setups" for saved settings, both on the button and
   inside the screen.
3. **The same situation says the same thing.** "Nobody matched that name."
   wherever a name finds no one. "Skipped because they outrank you: ..."
   wherever some targets were skipped. "Couldn't read your position. Try
   again." wherever the game could not say where you stand. "That ... no
   longer exists." for anything deleted while you looked at it.
4. **No developer words.** No "node", "runtime", "selector", "sentinel",
   "wire format" or "beta-gated" in what players read.
5. **Facts fixed while reading.** The console setting no longer describes
   the vanilla-command whitelist removed in 2.8.2. The chat screening switch
   no longer says flagged messages are never punished (warn and mute exist
   since 2.8.3). Paths that pointed at "Limits and cooldowns" now point at
   Ranks ▸ a rank ▸ Permissions ▸ Member ▸ Limits. /info no longer calls
   smite harmless, or says only the owner gives ranks.
6. **Credits.** "Where it lives" is now "Links", and the technique notes
   are in plain words.
7. **Pack descriptions** in the game's pack list lose the dash and the
   capital REQUIRES.

Left as it was, on purpose: the Beta APIs warning ("Turn on Beta-API's or
Update/Install the latest version of this mod"), because it is worded exactly
as asked for in 1.1.0 and a test pins it.

Tested under Node: 53 suites, 2,691 checks. **Not yet run in game.**

## 2.8.7 — 2026-11-12

**Nobody can give out a permission they don't have.**

Before this, the rank screens only checked that a rank sat below the person
editing it. They never checked what that person could do. So anyone who could
edit ranks could raise their own power:

1. Switch on any permission for a rank below them, Ban or Everything (*)
   included, even one they did not have.
2. Press a ready-made set, which did the same for a whole group.
3. Make a rank below them get its permissions from a rank above them, such as
   Owner.
4. Then give that rank to themselves.

The Logs had the same hole from another side: anyone who could read them could
undo a ban, a mute, a settings change or a rank change, with no check on
whether they could do that thing themselves.

What happens now, the way Discord roles work:

1. **The switches** show only permissions you have. The rest of the rank's
   permissions stay as they were.
2. **Ready-made sets** switch on only what you have, and say how many stayed
   off. Each set's button says up front if you lack some of it.
3. **"Also gets permissions from"**, and "Also gets everything from" on a new
   rank, list only ranks whose permissions you have.
4. **Giving a rank** lists only ranks below yours whose permissions you have.
   That covers Give a rank, Replace all their ranks and `/grant`.
5. **You can't raise yourself** by changing ranks. Taking a rank off yourself,
   deleting a rank, moving one, or changing its type or the starting rank is
   checked first, and refused if it would give you a permission you lack.
6. **Rank templates**, and putting the whole list back, need an operator or
   someone with the top rank and every permission, because they rewrite every
   rank, the top one included.
7. **Undo in the Logs** needs what the action needed: lifting a ban needs Ban,
   a settings change needs Settings, and a rank change follows the rules for
   giving ranks.

Owners and operators are not limited by any of this.

Tested under Node: 53 suites, 2,691 checks. The new `tests/rankgap.test.js`
tries every door above through the real screens, and fails 20 of its checks
with the rule switched off. **Not yet run in game.**

## 2.8.6 — 2026-11-12

**Server presets asks for ideas, and Credits has a place for the Discord.**

1. **Server presets** no longer offers the four old shapes (Server, Realm, SMP,
   Quiet survival). It says new presets are on the way and asks people to
   suggest ideas on the Discord. The four are still defined, and
   `/scriptevent` can still apply them, so nothing that relied on them breaks.
2. **Credits** has a Discord section, for help, updates and preset ideas.

The Discord link is one setting, `brand.discord` in `config.js`. Until it is
filled in, both screens say the link is coming soon.

Tested under Node: 52 suites, 2,634 checks. **Not yet run in game.**

## 2.8.5 — 2026-11-12

**Colour codes use §, and a player's actions have their own button.**

### § codes, not &

Names are coloured with `§` and a code, as in Minecraft and Essentials:
`§c§lAdmin`. The `&` stand-in from 2.8.1 is gone. This covers rank names, a
player's display name, `/nick` and the chat colour box. The boxes show the
name with its `§` codes, and the help writes the sign as `§§`, which is how
this pack's chat room and warp forms have always shown it.

### Players ▸ a player ▸ Actions

A player's screen is now:

1. **Basics**: display name, font and ranks.
2. **Actions**: teleport, gamemode, make visible, freeze, their TPA, mute,
   kick and ban. The button lists the ones you can use on them.
3. **Inventory** and **Warnings**, at the bottom as before.

Kick and ban still return you to the player list afterwards, since the player
is gone.

Tested under Node: 52 suites, 2,628 checks. **Not yet run in game.**

## 2.8.4 — 2026-11-12

**/clock and /sky are Admin+'s own commands.**

1. **/clock** sets the time. Type a time the game names, and the game suggests
   them as you type: `/clock day`, `noon`, `sunset`, `night`, `midnight`,
   `sunrise`. For a number, `/clock set 6000` (0 to 24000; 6000 is noon).
   Typed alone, `/clock` shows the six times as buttons, each with its clock
   time, plus "A number". `/clock set` with no number asks for one.
2. **/sky** sets the weather: `/sky clear`, `/sky rain`, `/sky thunder`,
   suggested as you type. Add minutes for how long it lasts: `/sky rain 10`.
   Typed alone, it shows the three as buttons.

Both set the time and weather directly through the game's script API, so they
need no operator. Who may use them is the rank switch now called "time and
weather" (Permissions ▸ Administrative ▸ Server settings). It is the old
"commands" switch, so ranks that had it keep it.

This fixes `/clock` on its own: it used to ask set, add or query, then run
without a value and fail.

### The rest of the vanilla command machinery is gone

With /clock and /sky built in, nothing used the code that wrapped vanilla
commands. Removed: the wrapper registration, its parameter table, the
selector tagging and entity routes, the operator-level command runner, and the
per-command `cmd.*` permission mechanism. The check that no Admin+ command
takes a name the game owns stays, in a list of its own.

### The console's help was wrong

It said the console runs at operator level. Since 2.8.2 it runs Admin+
commands with the person's own rank. It says so now, with `clock day` among
the examples.

Tested under Node: 52 suites, 2,624 checks, including a new test for /clock
and /sky. **Not yet run in game.**

## 2.8.3 — 2026-11-12

**Server is Settings, Automod, Server presets and Advanced.**

### Settings: every switch, in groups

Server ▸ Settings holds every on/off switch, in five groups. Each group's
button lists what is inside it:

1. **Travel**: Spawn, Warps, Homes, Go back, Random teleport, Teleport
   requests, Wait times.
2. **Chat**: Admin+ chat, Chat rooms, Private messages, Emotes, Join and leave.
3. **Names and tags**: Rank tags, Cosmetic ranks, Names above heads, Name
   colours.
4. **Moderation**: Reports, Warnings, Bans, Vanish, Inventory viewing, Lag
   clear, Logs, Staff announcements, Staff items and pranks.
5. **Player extras**: Land claims, Ender chests.

Each thing has one page with everything about it. Teleport requests holds its
switch and how long a request lasts. Random teleport holds its switch and its
distances. Spawn holds `/spawn` and spawn protection. Each page's button says
whether it is on. Saving writes only what you changed, and Logs can undo it
like any other settings change.

Who may use a staff tool, such as gamemode, is still set per rank. The
Moderation group says where.

### Automod: its own door

Server ▸ Automod holds:

1. **Checks**: ore alerts, fast breaking and chat flooding.
2. **Chat screening**, now with its own screen: on or off; how hard to look for
   each kind (discrimination, sexual content, hostility, ordinary swearing);
   what a held message costs the sender (hold, warn or mute); how long a mute
   lasts; and whether staff skip it. The word lists stay in Advanced.
3. **Held messages**, when any are waiting.

### What moved

1. Server ▸ Features is now Server ▸ Settings.
2. Server ▸ Teleports is now Settings ▸ Travel ▸ Wait times and Teleport
   requests. Its reset button is gone; Advanced ▸ Every setting still sets any
   value back.
3. Server ▸ Chat is split: chat rooms are in Settings ▸ Chat, and
   auto-moderation and held messages are in Automod.
4. The staff alert for a held message points at Server ▸ Automod ▸ Held
   messages.

Tested under Node: 52 suites, 2,696 checks, including a new test that drives
the Settings and Automod screens. **Not yet run in game.**

## 2.8.2 — 2026-11-12

**Only admin tools: the items and commands that were not admin tools are
gone.**

### Removed from /items

1. **Orbital Strike**, the rod that dropped TNT from the sky, with its eight
   settings and the console's `toggle nuke`.
2. **Spectral Trident**.
3. **Mirror Totem**.

/items now holds the Ban Hammer, the Teleport compass, the Ender Eye and the
Knockback stick. The three removed items shipped in 2.5.10, so a world that
handed them out keeps the items, but as ordinary ones: a fishing rod, a
trident with Loyalty, a totem of undying.

### Removed: 52 vanilla command wrappers

Admin+ registered its own copy of 54 vanilla commands, such as `/slay` for
kill, `/gift` for give and `/region` for fill, so staff without operator could
run them. 52 are gone. Two stay:

1. **/clock** runs `/time`.
2. **/sky** runs `/weather`.

Game modes stay as Admin+'s own `/gm`, `/gmc`, `/gms`, `/gma` and `/gmsp`.
Operators still have every vanilla command. The command list went from 118
Admin+ commands to 66.

### Removed: Server ▸ Vanilla commands

That screen had 56 switches, one per vanilla command. Nothing had checked them
for a long time, so switching one off did nothing. The screen and its setting
(`commands.allowed`) are gone. Whether a rank may use /clock and /sky is still
its switch under Permissions ▸ Administrative ▸ Server settings ▸ commands.

### The console runs Admin+ commands only

The Creator & Dev console promised it could only run the owner's own list of
vanilla commands. That list had stopped being checked, so in practice it ran
any vanilla command short of /op. It now runs Admin+ commands only, /clock and
/sky included, and each one checks the person's own rank.

### Fixes

1. Messages that say where to switch a permission on named a "What it can do"
   button. Since 2.8.0 that button is Permissions, split into Member and
   Administrative. The messages now name the real path, such as "Ranks ▸ the
   rank ▸ Permissions ▸ Administrative ▸ Pranks ▸ smite", and a test walks the
   screens to keep them matching.
2. The Help screen's "Who" page used `/eff` and `/slay` as examples. It uses
   `/gmc` and `/gms` now.

Tested under Node: 51 suites, 2,676 checks. Verifier: 0 problems. **Not yet
run in game.**

## 2.8.1 — 2026-11-11

**Rank types, typed names and fonts, a Basics button on every player, and the
rank list in two sections.**

### Ranks have a type

The Staff rank switch is now a Rank type list in Basics, like Discord roles:

1. **Default**: a normal rank in the order, like VIP. Giving it replaces the
   starting rank.
2. **Staff**: the same, plus staff tools under Permissions ▸ Administrative.
3. **Cosmetic**: a tag added beside the player's rank. No place in the order
   and no permissions.
4. **Unlisted**: shows no tag, but its permissions still apply.

Cosmetic and unlisted ranks weigh nothing, so they never make anyone outrank
anyone, and rank templates keep them. Ranks made before this read their type
from the old staff switch, so an existing world keeps working as it was.

The separate cosmetic tags from 2.8.0 are gone. A cosmetic rank does the same
job from the same list as every other rank. 2.8.0 was never deployed, so no
world has tags to lose.

### The rank list has two sections

Ranks now shows:

1. **In the order**: Default and Staff ranks, strongest first.
2. **Cosmetic and unlisted**: ranks with no order. With none yet, it says how
   to make one.

A divider sits between them. Every rank's button names its type (staff,
default, cosmetic, unlisted), and the starting rank says "new players get it".
Giving and taking a rank use the same two sections.

### Names are typed

A rank's name is typed with its colours, the way Essentials explains it: put
`&` and a code in front, and everything after it takes that colour. `&c&lAdmin`
shows as a bold red Admin. `§` works too. The colour list for names is gone.

The Bold and Italic switches start on when the name already has `&l` or `&o`.
Flip one and it adds or removes that code across the whole name. Leave it, and
the name keeps exactly the codes you typed. A name with no colour shows white.

Chat colour is typed the same way: `&e`, or just `e`.

### Fonts

Rank Basics and a player's Display have a font list: Normal, Small caps, Tiny
and Circled. Fonts are look-alike letters, so they need no resource pack. Under
a rank's font are three switches:

1. Apply to the rank tag (on by default).
2. Apply to their name.
3. Apply to their messages.

A player's own font beats a rank's. A cosmetic rank's font only changes its own
tag.

### Players ▸ a player ▸ Basics

The Display name and Ranks buttons are one Basics button with two choices:

1. **Display**: the display name in a text box, filled in with the current
   name, and the font. Their gamertag or an empty box means no display name.
2. **Ranks**: give, take away, change the tag order, or replace all their
   ranks.

Basics lists the current display name, font and ranks above the two buttons.
`/nick` takes `&` codes too.

### Fixes

1. A new rank could land on the same weight as the bottom rank, so neither
   outranked the other. A rank joining the order now gets a weight of its own.
2. Changing a player's tag order could do nothing when an unlisted rank sat
   between two tags. Tags now swap past hidden ranks, and move only among ranks
   of their own type, because staff tags always come first.
3. The starting rank cannot be made cosmetic or unlisted, which would have left
   new players with no rank.
4. Closing the form that bare `/nick` opens no longer throws an error.

Tested under Node: 52 suites, 2,887 checks. **Not yet run in game.** The two
things most worth checking: that the fonts draw, and that tapping a rank under
a section header opens that rank.

## 2.8.0 — 2026-11-11

**Cosmetic tags, a rank editor in two parts, and switches for servers that run
another mod.** A minor version, because cosmetic tags are a new section with
their own switch.

### A rank opens on Basics and Permissions

Tap a rank and there are two choices:

1. **Basics**: name, rank colour, bold, **name colour**, **chat colour**, staff
   rank, and whether new players get it.
2. **Permissions**, in two halves:
   - **Member**: what any player with the rank can use, how many homes and
     land claims they get, and their cooldowns.
   - **Administrative**: staff tools. It only shows for a staff rank, so
     switching Staff rank on in Basics is what makes a rank staff.

"Also gets permissions from" moved inside Permissions. The rank screen shows a
sample chat line drawn in the rank's own colours.

### Name colour and chat colour

- **Name colour** is one list: Default, sixteen plain colours, then the moving
  effects (Rainbow, Fire and the rest). It colours the name in chat and above
  the head. The separate Name effect screen is gone; it lives here now.
- **Chat colour** colours what the player types.
- "Default" leaves the colour to the player's other ranks.

This also fixes something 2.7.9 said wrongly: a rank's name effect never
appeared in chat, only above the head. It does now.

### Cosmetic tags

Ranks ▸ Cosmetic tags. A tag is a word beside a name, such as [Builder] or
[Event Winner]. Tags have no order, give no permissions, and never decide who
outranks whom. Make one with a name and a colour, then give it to players from
their rank screen. Tags show after rank tags, inside the same limit on how
many tags show.

### Switches for servers with other mods

Server ▸ Features has four new switches:

1. **Admin+ chat**: off leaves chat to the game or another mod. No chat rooms,
   tags or filter in chat. Mutes still work, and chat is still logged.
2. **Rank tags**: off hides rank tags in chat and above heads. Ranks still
   decide what people can use.
3. **Names above heads**: off means Admin+ never changes nametags. Turning it
   off puts every name back to the plain gamertag once.
4. **Cosmetic tags**: the new section.

`/chat` and `/mutechat` say plainly that Admin+ chat is off rather than
appearing to work.

Tested under Node: 52 suites, 2,828 checks, including a new test for the
switches, cosmetic tags and colours. **Not yet run in game.**

## 2.7.9 — 2026-11-11

**A cleanup sweep: fewer buttons, plainer words, and ranks anyone can make.**
The goal is a pack people can find their way around without reading
instructions.

### The staff panel has six choices

`/admin` used to show up to eleven buttons, mixing staff tools with personal
ones. It now shows six, each named for what you came to do:

1. **Players**: find somebody to help, warn or punish (was Actions).
2. **Ranks**: make ranks and give them to players.
3. **Places**: warps and spawn, floating text, and land claims.
4. **Logs**: what happened, who did it, and undo.
5. **Server**: features, chat, teleports, vanilla commands, server presets,
   and an Advanced page for everything else.
6. **Help**: what everything does, the version, and credits.

Waiting reports still appear at the top when there are any. Settings went from
nine buttons to six. The four ways of editing the config by hand (every value,
saved setups, `< Code >` and factory reset) moved into Server ▸ Advanced.

### The player menu leads with travel

`/menu` now has Travel, People, Land claims, My settings and Help. Travel puts
spawn, warps, your homes, `/back` and `/rtp` on one screen, so a player never
has to know those commands exist. Each button runs the real command, so
warmups, cooldowns and permissions work exactly as if it had been typed.

### Ranks

- Opening Ranks shows the ranks straight away, strongest first. New rank, Give
  a rank to a player, Rank templates and Undo sit under the list.
- **A new rank needs a name and a colour.** The colour comes from a list drawn
  in its own colours. The id is made from the name. You also choose which rank
  it gets permissions from and where it sits. No `§` codes, no ids.
- Name and colour can be changed later the same way. A rank with two colours,
  such as VIP+, keeps them unless you pick a new one.
- A rank's screen now says in words what it can do ("Punishments: 5 of 8"),
  instead of listing raw permission names.
- Plainer names throughout: "What it can do" (was Permissions), "Also gets
  permissions from" (was Inheritance), "Limits and cooldowns", "Name effect".

### Two things that were wrong

- The new-rank form had a "Replaces lower ranks when granted" switch that was
  never saved, so it did nothing. The prompt for giving a rank also told people
  to turn it off. Both are gone.
- The Limits and Cooldowns screens passed their explanation to a function that
  ignored it, so nobody ever saw it. It now shows above the first slider.

### Name effects

Colour-shifting nametags are called **name effects** everywhere now. Each
effect is described by its colours ("dark red up to yellow"), not by jargon.
The rank screen says where the effect shows, and when it is switched off it
points at Server ▸ Features instead of a setting name in `< Code >`.

### Words

- Every command's description is a plain sentence. The game shows the argument
  names beside it, so the description only says what the command does.
- Messages that name a menu path use the new names, so none point at a screen
  that no longer exists.
- A switched-off feature always says "turned off on this server".
- Rank templates are described by what is in them.

Tested under Node: 51 suites, 2,774 checks, including a new test that fills in
the new-rank form the way a person would. **Not yet run in game.**

## 2.7.8 — 2026-11-11

**Every command now works the same three ways.** One command offered a list to
pick from and the next did not, which was wrong. The rules live in the command
registry now, so each command gets them without being written to and none can
drift.

**Leave an argument off and Admin+ asks for it.** A player becomes a pick list,
a fixed set of words becomes buttons, and text becomes a box to type in. Type
as much or as little as you like:

- `/ban` alone lists the players, then opens the ban screen.
- `/pm` alone lists the players, then opens a box for the message. `/pm Steve`
  skips straight to the box.
- `/warp` alone lists the warps you can use, which is what `/warps` did.
- `/unban` alone lists who is banned. `/unmute` alone lists who is muted.
- `/gm` alone asks which gamemode. `/broadcast` alone asks who should see it,
  then what to say.

Closing any of those is "never mind", and nothing happens. 24 commands had a
required argument and were refused by the game without it; none are now.

**One player pick list**, used by every command that asks who. Nearest first,
with whoever you last acted on above them, a search once the server is busy,
and vanished staff hidden from anybody who may not see them.

**Every player argument offers the game's player list as you type.** That was
already true of 24 commands. `/tpaccept` and `/tpadeny` took a typed name while
`/praccept` and `/prdeny` offered the list; all four offer it now. `/gm` and its
four shortcuts still take typed text on purpose, so `/gm creative @a` keeps
working.

**Sentences no longer need quotes.** `/pm Steve meet me at spawn` works as
typed. So do `/r`, `/emote`, `/sudo`, `/nick`, and the reason on `/mute` and
`/maintenance`. Up to seven words, as `/broadcast` already allowed; quotes are
still the way past that, and so is leaving the text off and using the box.

**Several requests waiting are handled one way.** `/praccept` with two people
waiting printed an error asking you to type a name, and bare `/prdeny` turned
everybody down without asking. Both now list who is waiting, exactly as
`/tpaccept` and `/tpadeny` do, and the deny list keeps its "turn them all down"
button.

Nothing was removed: every command that worked as typed before still does.

Tested under Node, 2,758 assertions. **Not yet run in game**, and three things
here only the game can confirm: that a form opens cleanly straight after a
typed command for the new cases, that the engine accepts these commands with
every parameter optional, and that unquoted sentences arrive as separate words
the way `/broadcast`'s always have.

## 2.7.7 — 2026-09-20

**Sign logging held a Block handle for twenty seconds, which is not a thing you
may do.**

Reported as an empty Signs screen. A sign is placed blank and the words arrive
afterwards in a client-side screen scripts cannot see, so the watch reads the
block back at 2, 5, 10 and 20 seconds — and it was holding the `Block` object
from the event across all four.

A Block handle is only valid while its chunk stays loaded. Read one after the
chunk has gone and the API throws `LocationInUnloadedChunkError`, which
`signText`'s `safe()` turns into `""` — so the watch concluded the sign was
blank and recorded nothing, silently and with no warning anywhere. Twenty
seconds is a long time in chunk terms: place a sign, walk off while typing, and
every remaining look is dead.

It remembers WHERE now and re-fetches with `dimension.getBlock` on each look,
which is the documented-safe shape. The coordinate is read once up front too,
while the handle is certainly good — asking for it twenty seconds later was the
same stale-handle throw, and it would have lost the one detail that makes a
logged sign actionable.

**The honest limit:** if the chunk stays unloaded for the whole twenty seconds,
the sign is still lost. Nothing can buy that back. What re-fetching buys is the
commoner case — the event's handle goes stale while the location stays perfectly
readable — and that case now works where it silently did not.

### The stub was wrong in the same way the code was

No test could see any of this, because the stub handed out a plain object that
worked forever. That is the fault 2.7.4 hit with the explosion hook, in a
different file: **a test and its stub agreeing proves nothing when one person
wrote both.**

`@minecraft/server`'s stub now models `dimension.getBlock` and both halves of
the real behaviour — a held handle throws once its chunk has gone, and
`getBlock` returns `undefined` for an unloaded chunk and works again once it is
back. Putting the old held-handle code back fails three assertions by name.

## 2.7.6 — 2026-09-20

**Two faults in 2.7.5's creator identity, both reported from a world.**

### The name only changed above their head

2.7.5 replaced the creator's gamertag on the NAMETAG and nowhere else, so they
read as `Firelite` above their head and `FireliteZGaming` in the chat line
directly under it. That is worse than doing neither, because it looks like two
people.

Every templated line goes through one funnel — `nameTokens` — so the fix belongs
there rather than at the nine call sites it feeds. Chat, join, leave, the
greeting, both directions of a private message, broadcasts and the staff notice
all carry it now, and so do Admin+'s own sentences, which already followed a
nickname and had no business treating this differently.

Those surfaces print once and are never redrawn, so they get the STILL rather
than the animation — which is exactly the string that was asked for, because
frame 0 of the molten ramp is `§mF§4i§nr§ce§6l§pi§gt§ee`. It is BUILT from the
ramp rather than pasted as a literal, so a hardcoded copy cannot drift the day
the ramp is touched.

**`{NAME}` is deliberately untouched** and stays the gamertag. It is what a ban
matches and what the audit log stores, and neither may quietly become a display
name.

The creator's gamertag, name and style now live in `CONFIG.creator` — one place,
because `core/identity.js` needs them too and cannot import `core/ranks.js`.

### The colour never moved

> *"they couldn't even see my name changing color"*

Not replication, not the palette: **the string genuinely never changed.**

The nametag renderer asked two questions — does this player have a creator
identity, and does their rank name a style. The animation tick asked only the
second. The creator's rank names no style, so the tick skipped them on every
frame, and their name sat frozen on whatever frame had last painted it. The
colours were right, which is exactly why it looked like a display fault rather
than a logic one.

Both now ask one function, `effectiveNametagStyle`. A second caller asking a
narrower version of the same question is how this happened, and a shared answer
is the only thing that stops it happening again. Six steps now give six
different nametags where they gave one; a test asserts that, and asserts the
rank-given path still animates so one case was not fixed by breaking the other.

### If it still looks choppy

`namecolour.speed` is ticks between steps. A nametag reaches other players as
entity metadata, and how often the server pushes that is not something a pack
controls — so if the wave stutters for others rather than for you, raise the
number rather than lowering it.

## 2.7.5 — 2026-09-20

**Names that shift colour.**

A rank can now give its holders a colour that travels along their nametag.
Eight palettes — Rainbow, Fire, Ice, Toxic, Void, Gold, Sakura, Molten — chosen
in Ranks ▸ a rank ▸ **Nametag colour**, which draws each one in its own colours
on that rank's own name so the choice is made by looking rather than by
guessing what "Void" means.

### What "smooth" can honestly mean here

**Bedrock has no true RGB in a nametag.** There is no `§#FF8800`; there is a
fixed palette — the sixteen legacy codes plus the twelve material ones added in
1.21.20 — and that is the whole of it. So this cannot interpolate between two
arbitrary colours, and anything claiming to would be lying about what the
renderer does.

What it does instead: hold a ramp of palette colours, paint one per character,
and move the ramp one step along the name each frame. The colours stay discrete;
the wave travels. Travelling colour reads as continuous even when every stop is
a step, which is why the same trick looks fluid in Java plugins on a far smaller
palette than this one.

Four of the ramps lean on the **material colours** — `§g` minecoin gold, `§m`
redstone, `§n` copper, `§p` gold, `§q` emerald, `§s` diamond, `§u` amethyst.
Almost nothing uses them, because almost everything was written before they
existed, so these do not look like every other rainbow name.

### The creator wears the name they go by

The pack's creator has the gamertag `FireliteZGaming` and goes by `Firelite`.
They picked `§mF§4i§nr§ce§6l§pi§gt§ee` for it, and **frame 0 of the Molten ramp
on that text is byte-for-byte that string** — the still they chose is what
renders, and the animation is that still moving. A test pins the two equal, so
reordering the ramp fails the suite rather than quietly rendering something they
did not pick.

It is a DEFAULT, not an override:

- a nickname they set **beats** it
- clearing that nickname comes back **here**, not to the bare gamertag — which
  is the whole point, since the reset should land on the name they use
- a rank supplies the TAG beside the name and this supplies the NAME, so rank
  changes never contend with it. The Creator badge still draws alongside.

Gated on `isCreator`, so it is one person by construction rather than by
configuration. `creator.identity` turns it off.

### Cost

A second timer, separate from the 100-tick one that re-stamps nametags, because
dropping *that* to three ticks would have made every player pay for a feature
almost none of them use. The new one does nothing at all unless somebody is
actually wearing a style: three cheap gates before anything is iterated, and the
rank is asked before any work is done per player.

`namecolour.speed` is ticks between steps, so smaller is faster — 3 reads as a
smooth flow, 1 is frantic, 10 is a slow drift.

### Found while building it

**Three of the pack's own guards caught omissions in this feature**, which is
the first time they have all fired on one change:

- a `feature.` key with no row on the Configuration screen — the rule that a
  switch nobody can find is a section nobody can turn on
- a settings prefix with no heading written for it
- `RANK_VALUES` assuming every entry is a number

That last one was a real design question rather than a slip. `nametag.style` is
a CHOICE — no range to clamp, no number to compare — and the easy way out was to
keep it out of `RANK_VALUES` entirely. It stayed in, and the test learned to
check by `kind` instead, because the table exists precisely so that a value the
code reads and nobody can set cannot happen, and the style deserves that
guarantee as much as a cooldown does.

`feature.nameAnim` was renamed **`feature.namecolour`** on the way: the test
that checks Configuration rows matches `feature\.[a-z]+`, which encodes a real
convention — every other feature key is one lowercase word. Fitting the
convention beat widening the guard.

## 2.7.4 — 2026-09-20

Four sessions of work that had never been cut into a version, so nothing since
2.7.3 was loadable. That is the headline: the `/ec` picker, land claims and the
rest were all correct in source and unreachable in a world.

**Homes are one command.** `/sethome`, `/homes` and `/delhome` are gone. `/home`
opens a screen with Teleport and Homes on it, and Homes is where you make, move,
rename or delete one. Four commands was the Essentials shape — four things to
remember, three of them used once a week. `/home <name>` still goes straight
there, because that is what somebody types on their fourth day.

**Homes ship off, like land claims.** Both hand players something new to own,
and a world should switch that on rather than find it running after an update.

**`/back` returns you to where you were.** Third thing off the "removed on
purpose, do not build unasked" list, after `bring` and homes.

Two things lay a mark and they are not equal. A teleport is convenient; a DEATH
is where your things are, and is the only reason the command is worth having. So
a death mark is never overwritten by a teleport mark — dying and then warping to
spawn must not lose the coordinates of your stuff. A second death does replace
the first, because the newest body is the one you want.

The mark is laid when a teleport COMMITS, not when it is asked for, so a warmup
somebody walks out of leaves nothing behind. It is cleared on use, or `/back` is
a two-way shuttle rather than an undo — and the return trip lays its own mark
first, so `/back` twice puts you where you started. `back.cooldown` defaults to
10s, deliberately much shorter than `/rtp`'s minute: the usual reason to use it
is that you just died, and making somebody wait for their things is a
punishment.

**The ban hammer will not fall on an operator**, whoever swings it. This sits
ABOVE the ladder check because the ladder cannot express it: `canActOn` is
equal-or-below, so two operators on one rank could hammer each other — and an
operator holding NO rank is below everybody, which made the person who owns the
world the easiest target in it.

**`/mutechat` now answers to `admin.mute`.** It was `chat.manage`, which meant a
Mod could not quiet a raid without also being handed the power to create, gate
and reorder every channel on the server. Mod carries `admin.mute` in every
shipped ladder, so the gap closes with no new switch to explain.

Two rank switches are renamed to say what they do: `chat.manage` is **make &
edit chats** rather than claiming the mute it never had, and `chat.viewall` is
**see all chats**. "Every channel" and "channels" used to sit next to each other
sharing a word and differing by a shrug.

**Watching automod and retuning it are two different jobs.** `admin.automod` was
both, so a moderator who should see "somebody is mining forty blocks a second"
had to be handed the spam ladder and the held queue to get it. `admin.alerts` is
the watching half; `admin.automod` keeps the editing. The alert path accepts
EITHER node, deliberately: the new one is absent from every rank table already
out there, so a world upgrading would have gone silent for its whole staff. The
split only ever adds.

**A demoted staff member no longer keeps creative.** Nothing used to happen at
all — they stayed in creative for good and could not put themselves back,
because the demotion took `admin.gamemode` with it. The change fires on the
TRANSITION out of staff, so an owner who deliberately leaves somebody in
creative is never overruled.

**Bare `/grant` opens the player list, offline included.** The picker is the
engine's and can only offer players who are online, so `/grant Steve` while
Steve was offline answered "nobody matched" for something the panel did
perfectly well.

**Land claims have a route into the logs.** Claims started writing
`claim.created` and `claim.removed` in 2.7.0 and the Logs screen reached
neither: they appeared in the flat Actions list and under no filter, which is
the same fault 2.6.6 was written to fix, reintroduced four versions later by a
feature that had no reason to know the screen existed.

The fix that matters is the test. It reads every action string the pack hands to
`record()` straight out of the source and asks the screen whether it can reach
each one — so a new action under an existing prefix passes on its own, and a
brand new prefix fails until somebody files it.

**The action log sorted on timestamp alone.** `record()` is synchronous, so
entries in one tick share a millisecond exactly, and a filter group's sort input
is its prefixes concatenated — every `mod.*`, then every `automod.*`. A stable
sort leaves tied entries in prefix order rather than time order, so automod
muting somebody in the same millisecond a staff member banned them read
backwards, on the one screen whose whole job is saying what happened first.
`seq` already existed for this and was not being used.

### Two things caught by re-reading rather than by playing

**The claims explosion hook could never have worked.** It read
`event.impactedBlocks` and set `event.cancel`; an `ExplosionBeforeEvent` carries
`getImpactedBlocks()` and `setImpactedBlocks()`, and each block knows its own
dimension. **The test passed anyway, because the stub had been written from the
same guess as the code** — a test and its stub agreeing proves nothing when one
person wrote both. The stub now models the real event.

Filtering also beats cancelling: a creeper on a claim border used to have its
whole blast cancelled, protecting unclaimed ground nobody had paid for. Now the
claimed blocks are removed from the list and the rest goes up.

**`GameMode.creative` is `undefined`** — this pack and the stub use
`GameMode.Creative`. The lowercase form would have made the demotion guard true
for every mode and reset everybody to `undefined`.

## 2.7.3 — 2026-09-20

**`/ec` and `/enderchest` get the player picker**, which every other command
that names one person has had since 2.6.5. Type `/ec ` and the game offers the
list instead of a blank box.

They were missed twice, and the reason is worth writing down because it was not
carelessness — it was a blind spot in how they were being looked for. Both
declare their parameter as a named constant:

```js
const PLAYER = [{ name: "player", type: CustomCommandParamType.PlayerSelector }]
command({ name: "ec", optional: PLAYER, ... })
```

Every audit of "which commands take a player" scanned each `command({...})`
block for `CustomCommandParamType.PlayerSelector` and found nothing inside
these two — so both were reported as taking no player at all, twice, by a check
that was working exactly as written.

**The fix that matters is the test, not the two lines.** There is now a check
that reads the REGISTRATIONS rather than the source, so a parameter list behind
a constant is seen exactly like an inline one, and it requires every command of
ours that names a person to be either on the picker or carrying a written
reason why not. The reasons cannot rot either: one naming a command that no
longer takes a player fails the suite.

That check immediately earned itself twice over — it rejected a reason written
for `/tp`, which declares plain String parameters by hand and so is not subject
to the rule at all, and re-flagged `/ec` when the picker was removed again to
confirm the check was not vacuous.

`/gm`, `/gmc`, `/gms`, `/gma` and `/gmsp` stay off the picker on purpose and
now say so in writing: `/gm creative @a` for a build event is real group use,
and keeping live commands on the String path stops that downgrade rotting into
code only unit tests ever reach.

## 2.7.2 — 2026-09-19

**`/rtp` — get dropped somewhere you have not been.**

Picking a random X and Z is one line. The whole feature is the safety check:
not dropping somebody into lava, into the sea, into the void, inside a
mountain, or onto the Nether's bedrock roof.

It searches in a **ring** rather than a square. A square puts a quarter of
every attempt near spawn, which is the one place somebody asking to be sent
elsewhere does not want to land — and on a realm that is also the most built-up
ground, so those attempts were the likeliest to fail anyway. `rtp.minimum`
decides how close it will ever drop you, `rtp.range` how far.

**The Nether is scanned downwards**, because its ceiling is a block — "the
topmost block" there is the roof, and landing on top of the world is a
one-way trip.

**The search is bounded** by `rtp.tries`, not run until it succeeds. On an
ocean world an unbounded loop would spin inside a single tick and be killed by
Bedrock's watchdog, which reads as the addon crashing rather than as the sea.
It gives up and says so instead.

It looks for the spot **before** the teleport warmup rather than after, so a
world with nowhere to land tells you immediately instead of charging you five
seconds first. And the landing itself goes through `tryTeleport`, which refuses
rather than pushing somebody into a block — the spot passed every check a
moment earlier, and a moment is long enough for somebody to have built there.

`/rtp` has its own cooldown on the rank (`Permissions ▸ Cooldowns & limits`),
defaulting to a minute. It drops you thousands of blocks out and then it is a
long walk back, so a server that rations it usually wants it rationed harder
than a warp — and one that does not can set it to zero.

No `/wild` alias. It was written and taken out again: two names for one command
is the kind of duplicate this pack spent 2.6.x rooting out.

## 2.7.1 — 2026-09-19

**The Admin+ Creator badge replaces the default rank instead of sitting in
front of it.** It used to draw as `[Admin+ Creator] [Member]`, which reads as
somebody who collected a cosmetic rather than as the pack's own mark.

Everything else about it is unchanged, and the parts that matter are worth
restating because they are what makes a badge safe to ship in other people's
worlds: it disappears the moment a world gives them a rank of its own, it
grants no permission at all, it is not in the rank table so it cannot be handed
out, and it adds no authority — a Mod can still act on them.

**It also does not touch what they can DO, and getting that wrong is the whole
story of this version.** The first attempt made the swap in the list that
`playerRanks` was built from — so a creator quietly lost the default rank's
permissions and its ladder weight, ending up with *fewer* rights than a
stranger. The display list and the authority list are now built separately
rather than one from the other, and six assertions pin both halves, because the
display half passing on its own is exactly what the bug looked like.

## 2.7.0 — 2026-09-19

**Homes and land claims.** Two new sections, each behind its own switch, which
is what makes this a minor rather than another patch.

### Homes

`/sethome`, `/home`, `/homes`, `/delhome`, and the same thing in the panel.
Stand somewhere, name it, come back to it later.

Homes were dropped on purpose years of versions ago and have sat on a "do not
build unasked" list ever since. Asked for back on 2026-09-19 — the second thing
to come off that list, after `bring`.

**A warp is the server's; a home is yours.** Everything about how this is built
follows from that. Homes are stored per player, never listed to anybody else,
and there is no staff screen for reading them. Somebody's base coordinates are
the one thing on a survival server genuinely worth hiding, and a panel that
showed them to every moderator would be a griefing tool with a nice interface.
Staff can see *how many* homes somebody has and nothing else — a test pins that
the row carries exactly a count and an id.

Setting a home over an existing name moves it rather than costing another slot,
because "move my base here" is what everyone does after the first day.

### Land claims

`/claim`, `/unclaim`, `/trust`, `/untrust`. Claim the ground around you and
nobody else can break, place, open or blow up anything inside it.

A square, centred on where you stand, as wide as you ask for. The two-corner
selection every Java plugin uses — stand here, run a command, walk there, run
another — is a lot to hold in your head when you just want your house left
alone, and it is the step people get wrong.

**Claims are full height.** The base, the mine underneath, the tower on top. A
claim that stopped at head height would be a trap disguised as protection.

Protection covers breaking, placing, opening chests and doors, touching item
frames and animals, and explosions. That middle part matters: a claim that kept
your walls up and handed over everything inside them would be worse than no
claim, because it would look like it was working.

`/trust` lets a friend build there. Trusting somebody is about your own land
rather than about them, so a member can trust an owner — the question is whose
ground it is, not who outranks whom.

⚠ **Land claims ship OFF.** They change who may break blocks, and that is not
something to inherit unasked in an update. Turn them on in
`Settings ▸ Configuration ▸ Land claims`.

Staff carry a bypass (`admin.claims`, in Permissions ▸ Staff tools) so a
moderator can deal with what is inside a claim. It is on the Mod rank in every
preset. **An existing world's Mod rank will not have it** until an owner turns
it on or re-applies a preset — same caveat as the vanilla-commands switch in
2.6.4.

### A rank can carry numbers now, not only switches

This is the part that makes the other two configurable rather than guessed at.

**A permission is not always a yes or a no.** "May they set homes" and "how
many" are one question asked twice, and a pack that can only answer the first
ends up hardcoding the second — so every world gets one person's guess.

Ranks now carry values as well as nodes, and they sit **with** the switches:
`Ranks ▸ a rank ▸ Permissions ▸ Cooldowns & limits`.

| | |
|---|---|
| Teleport cooldown | warps, spawn and TPA |
| `/home` cooldown | its own, separate from teleports |
| Homes allowed | 0 stops the rank setting any |
| Land claims allowed | 0 stops the rank claiming ground |
| Claim size | how wide a single claim may be |

Cooldowns collapse to zero for staff ranks, as they always have. **Limits do
not** — how much of the world somebody may occupy is a decision for whoever
owns the server, not something the addon should assume.

Lowering a limit never deletes anything. Homes and claims already set stay
where they are and simply cannot be added to.

The screen that used to be called "Meta values" is gone. It held exactly one
slider and was the reason almost nobody knew teleport cooldowns could be
changed at all.

### Also

- Teleport cooldowns are tracked **per action**. Waiting on `/home` no longer
  blocks a warp, which it would have done the moment the two lengths differed.
- `Settings ▸ Configuration` lists both new features, and `/info` explains the
  home commands to newcomers in the same plain words as everything else.

## 2.6.6 — 2026-09-19

**The logs, sorted out.** Half of what Admin+ wrote down could not be read back,
and two of the things that could were filed where nobody would look for them.

**Seven of the fourteen kinds of record had no route to them at all.** Automod
punishes people for spamming, and *why it did* was unreachable from the Logs
screen. So were vanish, staff mode, holograms, smite, the creator console, chat
screening decisions, and every `/a:` command anybody had ever run. They were all
being stored correctly and none of them could be found.

The nine flat branches are now six groups, and a group takes whole *prefixes*
rather than a hand-written list — so something that starts logging tomorrow is
reachable tomorrow, instead of on the day somebody remembers to extend a list.

### Chat means everything a player put in front of other players

**A sign is chat.** It used to be filed as a staff action, which put it under
Recent between a ban and a rank grant, while the Chat screen — reading a
different table — could not see it at all. Two halves of "what did people say
here", in two stores, on two screens.

They are one screen now, and the lines say which is which:

```
[Chat] Notch: anyone got spare iron
[Sign] Herobrine: FREE STUFF ->
         10, 64, -20 in the overworld
```

A sign's coordinates moved off the line and underneath it. You need them second,
after deciding the words matter, and a coordinate in the middle of a sentence
makes the sentence unreadable. An edited sign keeps what it said before, because
that is usually the entire reason somebody came looking.

### Commands are written down — all of them, including the refused ones

A third log, beside actions and chat. Every command typed, what its arguments
were, and whether it ran:

```
[Cmd] Steve: /a:eff mobs speed
        ran as /effect @e[tag=tmp1] speed
[Cmd] Member: /ban Notch
        refused — no permission
```

**Refusals are the half worth having.** Somebody working down the command list
trying what sticks looks exactly like a column of red, and nothing in the pack
would have shown it.

It is recorded in the one place every command already passes through, rather
than command by command — which is how a command ends up unlogged. Anything
added later is covered the day it exists.

Command blocks live here too, since "what commands ran on this server" is one
question and a repeating command block is the loudest possible answer to it.

**Its own table, deliberately.** `/warps`, `/online` and `/info` get typed
constantly by ordinary players. Sharing the action log's ring buffer would push
every ban and mute out of Recent within minutes — the audit trail destroyed by
the thing meant to support it. Chat has been kept separate for that reason since
2.3.0; commands are the higher-volume half of the same argument. Both have their
own cap and their own on/off switch under Settings.

**Search now covers all three at once.** You arrive knowing a word, not knowing
which log it is in.

### Finding a player in Actions

The player list opens in a useful order now: anybody you have just acted on,
then whoever is nearest you. A mute is followed by a kick more often than by
anything else, and that used to mean finding the same name again from scratch.

There is a **Search** button above the list as well — part of a name, any case,
matching **nicknames as well as gamertags**. Staff read chat, chat shows
nicknames, and a search that only knew gamertags would miss the name they
actually saw.

### `/eff` was unusable without asking somebody

`/a:eff` takes a target first, and that slot was labelled `targets_or_me` —
which reads as "name some targets, or leave it out and it means me". Leaving it
out is the one thing that does not work.

`me` always worked. So did `all`, `everyone`, `nearest`, `mobs`, a player's
name, and `@s @a @p @r @e`. The label simply lied about how to use them. Required
slots now read `<targets_me_or_all>`; optional ones keep `_or_me`, where it is
honest. `/tp` had the same problem.

### Also

- Releasing can see a realm now. The release tool checked the local content log
  for proof a build had run — and a realm runs its scripts on the realm, so
  nothing played there could ever satisfy it. `--played` records a realm test as
  what it is: the tester's word, labelled as such wherever it is shown, never
  dressed up as a log line.
- A world upgrading from an earlier version keeps its old sign entries
  reachable, under a group that removes itself once they have aged out.

## 2.6.5 — 2026-09-18

**Pick a player off a list instead of spelling their gamertag.** `/mute` got the
game's own player list on 2026-09-12 and it held up, so the same treatment goes
to every command of ours where naming one person *is* the job: `nick`, `sudo`,
`invsee`, `grant`, `report`, `smite`, `mm`, `tpa`, `tpahere`, `msg`, `pm`,
`praccept`, `prchat`, `prdeny`, `vanish`.

Typing a gamertag exactly is the single most common way one of these commands
fails, and the names that are hardest to type are the ones most likely to need
moderating.

**The trade, stated plainly, because it is real.** Keeping the list means keeping
the real `PlayerSelector` type so the *engine* expands it — and the engine
expands at the **caller's** permission level. On these commands a non-operator
can no longer type `@a`, `@p` or `@s`. The picker and that refusal are the same
registration; there is no version with both.

It is the right bargain here. What is lost is group targeting on commands that
are single-target by nature — `/mute @a` is not a thing, `/nick @a` is nonsense
— and an operator typing `@a` still works, because they have the level the
engine asks for. `@s` is the one genuine loss, and every command on the list
already defaults to you when you leave the argument off: `/vanish` vanishes you,
`/mm` toggles you.

**`/gm` and `/tp` are deliberately left off**, and they are the two where group
use is real — `/tp @a spawn` to pull everyone in, `/gm creative @a` for a build
event. Both still take plain text and resolve selectors themselves, so they work
for everyone regardless of rank, as do the 55 vanilla passthroughs. Keeping live
commands on that path also stops it rotting into code covered only by unit
tests; `registry.test.js` names `/gm` for exactly that reason, and its allow-list
is spelled out by hand rather than derived, so nothing joins it quietly.

---

**Why this is 2.6.5 and not more of 2.6.4.** The build archived as 2.6.4 on
09-15 and the build sitting in the project on 09-17 were different code under the
same version number — the picker work landed after the archive was cut. Nothing
in a pack list can tell two builds of one version apart, which is the whole
reason the number exists. Cutting a new one is cheaper than explaining that.

## 2.6.4 — 2026-09-15

**The script module is no longer pinned to a beta version that the game has
moved past.** `@minecraft/server` was `"2.10.0-beta"`; it is now floating
`"beta"`.

A beta module version is tied to a game build. When the build moves on, the old
one stops being served and the pack fails to load its **script module entirely**
— it still appears in the world, and nothing runs. That is the worst shape a
failure can take here, because it looks like the pack is installed and broken
rather than not running.

This machine is on **1.26.5101.0**. `min_engine_version` was never the problem —
it is a floor, and `[1, 21, 130]` is below anything current. The dependency
version is the part that can stop resolving.

Settled against the packs installed here, which is how module versions are
decided in this project — never from memory. Of 1,230 manifests: **52 float on
`"beta"`**, including WorldEdit BE and Soulbound Essentials, the two that have
survived every update on this machine. Twenty others pin `2.10.0-beta` exactly
as this pack did.

The cost is real and worth stating: a floating version follows API changes
silently instead of failing loudly on a known-good pin. Three things already
absorb that. `core/health.js` probes chat, commands and block events at startup
and names whatever is missing. `PlayerInputPermissions.setPermissionCategory` is
called through a `typeof` check, because that one was renamed once already and
cost weeks. And the content log is read after every playtest.

**Still unconfirmed, honestly:** the newest content log on this machine predates
the update, so nothing here has yet *proven* the old pin stopped resolving. Load
a world with Content Log File on and the log says which version resolved.

---

**The Permissions screen was rebuilt for the person who actually reads it.**
95 switches became 41, in eight groups sized 2–8 rather than 2–55, ordered least
dangerous to most and named in words rather than categories: Everyone, The
panel, Chat, Staff tools, Punishments, Pranks, Ranks & places, Server settings.

**The 55-switch "Operator" group is gone** — one node per vanilla command, 58%
of the whole editor. Every one was a *denial* switch, so all fifty-five read ON
by default and nobody had ever turned one off. The mechanism survives: a rank
carrying `-cmd.fill` is still refused `/a:fill`, set in `< Code >` rather than
hunted for in a list nobody could scan.

**`admin.troll` split into `admin.smite` and `admin.sudo`.** One switch called
"troll" says nothing about what is being handed over, and the halves are not the
same trust — smite is lightning and a few annoying items, sudo puts words in
somebody's mouth and runs commands as them. Shipped ranks are unaffected;
Developer and Manager hold `admin.*` and Owner holds `*`. A world that granted
`admin.troll` to a *custom* rank has to grant the two.

**A toggle now means what everyone reads it as.** A node arriving through
inheritance or a wildcard used to show OFF while the holder plainly had it, and
turning it off did nothing — there was nothing of that rank's to remove. The
switch now shows whether the rank ends up with it, and switching it off writes
the `-node` denial that carves a real hole. The note underneath still says where
the grant came from.

**`admin.commands` was a switch that did nothing, and now it is the one that
matters.** It was declared in the group list and checked nowhere. Its own test
already said "handing somebody the vanilla command set is a decision an owner
makes for one person" — the intent was written down and never connected. It is
now the single gate on `/a:` commands, in Server settings.

⚠ **A rank without `admin.commands` loses `/a:` vanilla commands until it is
granted.** Owner (`*`) and Developer/Manager (`admin.*`) are covered by their
wildcards; a Mod who was using `/a:effect` is not.

**And the test meant to catch dead switches could never fail.** CLAUDE.md
promises a node exists only if the code checks it. Proven vacuous by injecting
`admin.totallyFakeNode`, which nothing anywhere checks: it passed. The scan read
all of `scripts/`, which includes the file the nodes are *declared* in, so every
node matched its own declaration. It now cuts the declaration block out first,
and it caught the injected fake and the real dead switch on the next run.

## 2.6.3 — 2026-09-12

**Command blocks are logged — who placed one, where, and which of the three.**
`/admin ▸ Logs ▸ Command blocks`. Breaking one is recorded too, because "who
took out the command block that ran spawn protection" is the same question in
reverse.

**The command inside cannot be read, and that is the game, not this pack.**
Bedrock has no NBT and the script API exposes no command-block component.
Settled the way everything here is settled — against the packs installed on this
machine: WorldEdit's `util.js` keeps one list of components it CAN read
(inventory, sign, piston, record_player, fluid_container) and a separate list of
block IDs it has to special-case, and all three command blocks are in the
second. A pack whose whole job is copying blocks faithfully would read the
command if there were a way to.

No staff bypass, deliberately: staff are exactly who you audit for this. Switch
it off with **Log command blocks placed and broken**.

## 2.6.2 — 2026-09-12

**The Spectral Trident's tick loop cost something on every world, forever.**
Asked plainly: does any of this lag a server? Audited every repeating loop in
the pack, and one of twelve was wrong.

`vanish` and `enderview` both already do the right thing — one cheap check turns
the idle case into a return, and vanish even documents why. `tickTridents` had
no floor at all: it asked **all three dimensions** for their thrown tridents
**every tick**, sixty entity queries a second, on worlds where nobody owns a
Spectral Trident and nobody ever has. It arrived with 2.5.5, which traded broken
events for polling and never put a floor under the polling.

It now looks only when there is something to look for — a throw pending, or one
of ours already in the air.

### And the gate exposed a second bug, which was the worse one

`pending` was only ever emptied by a SUCCESSFUL claim. Throw a trident somewhere
we could not match it — into the void, across a chunk border, or it simply was
not ours — and the entry sat there for the rest of the session. So the sweep
could never idle again once anyone had held one, and the Map grew by one entry
per player, permanently.

Measured rather than reasoned about, which is the only reason it was found:

| | before the fix | after |
|---|---|---|
| 100 idle ticks | 300 queries | **0** |
| one tick, throw pending | 3 | 3 |
| 100 ticks after it lapses | 300 | **0** |

The test counts the real calls against the dimensions `loadedDimensions()`
actually returns. Its first version watched `__test.dimension`, which is NOT the
object `world.getDimension()` hands back — so it counted nothing and made a
broken gate look perfect.

## 2.6.1 — 2026-09-12

**`< Code >` drew a perfect editor and threw away everything typed into it.**
Reported from a world: the box renders as the tall editor it is supposed to be,
takes your edits, and every submit comes back *"no config in it"*. A factory
reset from the same screen worked, which was the clue — that path does not go
through the text box.

Both ends were provably fine. `toBlock()` produces 3049 characters over 141
lines, well inside the 32767 cap, and parses straight back to 92 keys with no
errors. So the document was good and the save path was good; the form was
returning nothing.

**The fault is in the JSON-UI, and it is three lines.** The custom form's input
is an item in the `custom_form` COLLECTION — that is how the server reads a
field's value back. The outer `custom_multiline_input` gets this right and
matches vanilla's working single-line `custom_input` exactly. The inner
`multiline_dialog_text_edit` then overrode it:

| | vanilla's working input | ours, before |
|---|---|---|
| binding type | `collection` | **`global`** |
| collection name | `custom_form` | **`#custom_input_text`** — a binding name |
| `bindings` | inherited | **`[]`**, which replaces the parent's |

A control bound to a global that nothing reads, in a collection that does not
exist, with its inherited bindings wiped. It still RENDERS, because the visual
tree comes down the inheritance chain untouched — which is exactly why this
looked like it worked.

All three are corrected, with the collection named literally rather than
through a variable that would have to survive propagation down through the
scrolling panel.

Inherited from Chest-UI upstream, where the same chain sits behind a
`JavaScript REPL` title — so this was very likely never working there either.

## 2.6.0 — 2026-09-12

**Chat screening, in the shape of Twitch's AutoMod.** A minor, because it is a
whole section behind its own switch with its own settings group and its own
screen — not one feature.

Four categories, each with its own sensitivity: **discrimination, sexual
content, hostility, profanity**. A flagged message is **held for a moderator**
at `/admin ▸ Held messages` — approve and it posts where it was going, deny and
it is dropped.

### What was taken from Twitch, and it is the good part

**The message is held, not punished, and the sender is never told.** They see
their own line echoed back as if it posted. That is the cleverest part of
Twitch's design: a troll who cannot see which words were stopped has nothing to
iterate against. It also means a false positive costs a moderator one tap
rather than costing an innocent player ten minutes.

It keeps faith with the rule this pack already had — automod punishes what it
**counts** (flooding) and only ever alerts on what it **guesses**. A term filter
is a guess, so it holds.

### What was NOT taken, because we cannot

Twitch's AutoMod is a machine-learning classifier: it scores a message and reads
context, which is why "I hate this block" survives where the same words aimed at
a person do not. **Scripts here have no network at all** — `@minecraft/server-net`
is dedicated-server only — so this matches TERMS. It cannot read intent and does
not pretend to.

### Evasion, and the thing that will misfire

Both the message and the term list are folded the same way: case, zero-width
characters, Cyrillic lookalikes, then leet (`sh1t`, `b4d`) and stutter
(`fuuuuck`) at level 2, and every separator removed at level 3 (`f.u.c.k`).

Which brings the Scunthorpe problem. **Levels 1 and 2 match whole words** for
exactly that reason; only level 3 looks inside them, and it comes with an allow
list. Allowed words are *removed from the message* before matching rather than
consulted — the first version excused every occurrence in the line, so typing
one innocent word bought you the real one for free. Its own test caught that.

### Choices worth knowing

- **Discrimination ships with no terms at all.** A slur list belongs to a
  community and a language, and this pack will not pick yours. Fill in
  `Terms: discrimination` and it works; leave it and that category catches
  nothing. Honest, where a token list pretending to cover the subject would not
  be.
- **Profanity ships OFF.** Holding every "shit" buries the queue, and the queue
  only works if somebody can face reading it.
- **Staff bypass by default**, as Twitch exempts its moderators.
- **It can act, not only flag.** `What a flagged message costs` takes
  `hold` / `warn` / `mute`. Hold is the default and the message is held
  whichever you pick — punishing never replaces the queue, because a false
  positive has to stay undoable.
- Approve and deny are **never announced**. An audit line saying "X denied your
  message" would tell the sender they were filtered and undo the whole design.

## 2.5.15 — 2026-09-12

**What people write on signs is in the log now.** Asked for directly, and it
closes a real gap: chat is logged, names are logged, commands are logged — and
sign text, the one thing a player can put in front of everyone permanently, was
invisible to any staff member who was not standing there when it went up.

`/admin ▸ Logs ▸ Signs`, with the text, who wrote it, and coordinates to walk to.

### Bedrock has no sign-edited event, so this is a watch

A sign is placed **blank** and the words arrive afterwards, typed into a
client-side screen no script can see, with no callback when it closes. Checked
against all 40+ behaviour packs installed here: not one sign-specific event
between them, and the only pack that reads sign text does it on
`playerInteractWithBlock` — which answers "somebody touched a sign", a different
question entirely.

So the block is watched and read back, at 2, 5, 10 and 20 seconds. Repeated
looks because there is no signal for when somebody stops typing, and it is one
component read on one block.

- **Two entries, not one.** `sign.written` for a fresh sign; `sign.edited` for
  an existing one changed, which carries the old text too — a place-only hook
  would have missed editing somebody else's sign entirely, and that is the more
  suspicious case.
- **Blank signs are never recorded**, and merely reading a sign records nothing.
- **`§` codes are stripped.** Hiding a word behind `§0` on a black sign is
  exactly the trick this exists to catch, and a stray `§` would repaint the log
  line around it besides.
- **Recorded, never announced.** A survival world writes signs constantly, for
  shops and labels and directions; announcing each one would bury staff chat in
  furniture. The log is the record.
- Switched off with **Log what is written on signs**. The watch list is capped
  at 64, so a sign farm cannot grow it without end.

## 2.5.14 — 2026-09-12

**`< Code >` refused an edit and explained nothing.** Reported from a world:
changing `{NICKNAME}` to `{NAME}` came back as *"That came back with no config
in it — nothing was saved."*

The guard was right and the config was never at risk — that message exists so a
mangled document cannot silently factory-reset every setting. What it did not
say is the one thing worth knowing: **this screen is only a multi-line editor
because the RESOURCE pack overrides the form.** Without the RP on — a world
running only the behaviour pack, for instance — it falls back to a plain
one-line box, and a sixty-line document does not survive that.

The refusal now says so, and points at `Settings ▸ All values`, which edits the
same keys one field at a time and needs no resource pack at all.

## 2.5.13 — 2026-09-12

**The player picker is back on the moderation commands.** Asked for directly:
*"put player selectors for mute, warn and those things so people can actually
use them."*

Typing `/mute ` pops the game's own list of online players again, so a
moderator picks a gamertag instead of spelling one — which is the half of the
picker that was actually worth having.

It is an **opt-in**, not a revert. 2.5.12 fixed `@` targeting across 23
commands by handing Bedrock plain text; going back on that wholesale would
re-break `/vanish @s` the day after it was reported. So `picker: true` on a
spec keeps the real selector type, and everything else keeps the working one.

- **With the picker:** `/mute`, `/ban`, `/unmute`, `/warn`, `/warnings`.
- **Without it, still resolving `@` forms:** `/vanish`, `/invsee`, `/tpa`,
  `/sudo`, `/nick`, `/gm`, `/grant`, `/smite` and the rest.
- The trade, stated plainly: on those five, `@a` and `@p` go back to being
  refused by the engine. A name — typed or chosen from the list — works, which
  is what those commands are for. `/mute @a` is not something anybody needs.
- **The console is unaffected.** It reads the original spec and never goes
  through the engine, so `mute @a 5m spam` still works there on all five.
- The test lists the five by name, so a command cannot join them quietly —
  anything that appears with a selector without being added on purpose is the
  old bug coming back.

## 2.5.12 — 2026-09-12

Two reports from a world, and the second one was caused by an earlier fix.

### `@s` was refused by every command that takes a player

Reported as *"/vanish doesn't work"* — and it is `/vanish @s` that fails, not
`/vanish`. A parameter registered as `PlayerSelector` or `EntitySelector` is
expanded by the ENGINE at the command's declared permission level, and this
pack declares `Any` for everything on purpose, because Admin+ exists to be
usable without operator. So every `@` form was refused before the handler ran.

`/tp` was fixed at its call site in 2.1.21 and the 54 vanilla passthroughs in
theirs. main.js said out loud that roughly two dozen of the pack's own commands
were still wrong, and listed them. This is those: **23 registrations across 14
files** — `/ban`, `/mute`, `/warn`, `/nick`, `/invsee`, `/sudo`, `/tpa`,
`/smite`, `/gm`, `/grant`, `/vanish` and the rest.

- Fixed **once, in `core/registry.js`**, not in 23 handlers: a selector
  parameter is handed to Bedrock as text and resolved back to entities before
  the handler is called. Every handler is untouched, and a new command cannot
  reintroduce the bug by declaring the type that looks right.
- It looked random for months because the two commonest cases are the two that
  worked: a literal name, and leaving an optional argument off.
- **`system.beforeEvents.startup` was a no-op in the test stub**, so the
  registry's entire engine-facing half had never been executed by a test. That
  is exactly where this lived. It now runs against a recording registry, and
  `tests/registry.test.js` asserts that no command hands Bedrock a selector —
  reading the REGISTRATION, not the source text, because the specs still say
  `PlayerSelector` and translating them is the point.

### The leave line lost its yellow

`§r` resets to WHITE, not to what the format string had. Ending a styled
nickname with `§r` — which 2.1.25 added so a name could not repaint the words
after it — therefore wiped the line's own colour too: `§e{NICKNAME} left the
game` rendered the name, then everything after it in white.

Both things have to be true at once, so `render()` now follows a styled value
with the formatting **the template itself was in at that point** rather than a
bare reset. A colour clears styles and a style stacks on the colour, as
Minecraft does it, so `§e§l` comes back as both. Uncoloured templates are
unchanged.

## 2.5.11 — 2026-09-12

**"What is it inherited from? Literally nothing."** Reported from a world, and
exactly right. The permission editor showed Manager as having ban *"inherited"*
while its Inherits list was empty.

`rankState` asked "does this rank say so itself" with an exact string match, so
`admin.*` — sitting in Manager's OWN perms — missed it, fell through to the
flattened own-plus-inherited list, matched `admin.ban` there, and got reported
as inherited. Clearing inheritance changed nothing, because inheritance was
never what granted it. **The permissions themselves were right the whole time;
the screen explaining them was not**, which is the worse of the two to get
wrong — a wrong answer you can check, a wrong explanation sends you hunting.

- New state `wildcard`, separate from `inherited`, and the screen now names the
  source either way: *"has it already, from its own admin.\*"* or *"inherited
  from Admin"* or *"denied by Admin"*.
- `rankGrant(rank, node)` returns `{ state, via }` — the pattern for a wildcard,
  the rank object for anything inherited. `rankState` is now a wrapper on it.
- Both sides are **scored** rather than own-first-wins, so an ancestor's exact
  `-admin.ban` still beats this rank's broad `admin.*` — the screen and `has()`
  must never diverge, and a test now pins them equal on that exact case.
- The old test asserted a wildcard grant was `"inherited"`, which is how this
  survived. Its own comment named the two as different things in the line above.

## 2.5.10 — 2026-09-12

**A second rank was invisible everywhere.** Reported from a world: a rank was
granted, the grant said so, the receipt said so, and the chat line still read
`[Owner] FireliteZGaming` with no sign of it. From the outside that looks like
the grant silently failed.

Ranks have stacked since 2.1.14, and `displayRanks` has returned all of them in
the right order ever since — staff first, then whatever order the holder chose.
But every surface that drew a tag called `primaryRank`, which is literally
`displayRanks()[0]`. The list was built correctly and then thrown away at the
last step, in all six places independently.

- `{TAG}` is now the whole badge — `[Owner][Elytra Mace]` — in chat, on the
  nametag above the head, in private messages, and in the panel's player lists.
- `{RANK}` still means the single primary rank's name, for anyone formatting
  without brackets.
- **Staff always leads**, whatever order the ranks were granted in. That rule
  already existed and this is the first thing able to show it.
- New setting **How many rank tags show**, default 3. `1` is exactly the old
  behaviour; `0` shows every rank they hold. The cap exists because "twenty
  cosmetic tags on a PvP ladder" is a real shape, and twenty of them in a chat
  line is unreadable.
- A rank whose name has been blanked still disappears (the 2.5.2 fix) without
  taking the tags beside it with it.

## 2.5.9 — 2026-09-12

**Nothing ever told anybody that `/info` existed.**

`/info` is written for the ten-year-old who joined a realm, saw a coloured tag
next to their name and wanted to know what was going on — and the only way to
find it was to already know it was there. Same hole `/eff` had in 2.5.7, one
level up: the help was fine, the pointer was missing.

- A newcomer now gets one line a few seconds after they join, **sent to them
  and nobody else** — broadcasting it would make every join cost everyone a
  line, which is how a good idea becomes spam.
- Three seconds late on purpose. The join line, the world's own messages and
  everything else that fires on spawn arrive together, and a line inside that
  burst is a line nobody reads.
- `Point newcomers at /info` switches it off; `Greeting line` rewrites it, with
  `{NAME}` and `{NICKNAME}` like the join and leave lines. Blanking the text
  also silences it, so a realm with its own welcome system does not have to go
  looking for the switch.

## 2.5.8 — 2026-09-12

**The orbital strike went off too high, and the reason was arithmetic.**
Reported from a world: it "only skins the surface".

A primed TNT's fuse is 80 ticks and Bedrock gives no way to set it, so the drop
height is not a look — it IS the timing, and it is the only say anyone has over
where a shell detonates. The height was 78 blocks. A falling entity accelerates
0.04 b/t against 0.98 drag, so 78 blocks takes **79 ticks**: the shells were
going off at the instant they arrived, or a shade before. That is a surface
burst.

- Drop height **78 → 68**, which lands them with about seven ticks of fuse
  left, so they are sitting ON the ground when they go.
- The fall is now modelled rather than guessed: `fallTicks(blocks)` and
  `TNT_FUSE` live in `core/orbital.js`, and the test asserts the MARGIN between
  them — that the shells land with fuse to spare, but not so much you could
  walk away — instead of pinning the number 68, which would only prove nobody
  had changed it.
- One constant, `DROP_HEIGHT`, behind both places that used to carry 78. The
  `Orbital strike: drop height` setting still overrides it, and its help now
  says where the airburst line is.

## 2.5.7 — 2026-09-12

**`/eff` told nobody how to use it.** The target box was blank, offered nothing,
and `<targets: string>` is not a hint. Now `me` works, and so do five other
words anybody would guess.

### The hole this fell through

Selectors stopped being offered as you type when the pack moved them to
`String`, and that was forced: a parameter registered as `EntitySelector` is
expanded **by the engine** at the command's declared permission level, and every
`@` form is refused at `Any` — which is where this pack registers, because the
whole point is power without operator. A picker that offers five selectors and
refuses all five is worse than one that offers none.

What it left behind was a blank box. The vocabulary went into the command
*description*, which is read while you are picking the command and gone by the
time you are filling it in. So for anybody who had never typed an `@`, `/eff`
was unusable and said nothing about why.

### Words, and each one is a selector written out

    /eff me speed
    /eff everyone night_vision
    /slay mobs

| word | is | means |
|---|---|---|
| `me` `self` `myself` | `@s` | you |
| `everyone` `all` `everybody` | `@a` | every player |
| `nearest` `closest` | `@p` | whoever is standing closest |
| `random` `anyone` | `@r` | one player, out of a hat |
| `mobs` `entities` `everything` | `@e` | every creature, players included |

No new capability: each word *is* one selector, so there is one behaviour to
explain and one to test, and somebody who learns `@s` later finds it already
works. Names and nicknames work as they always did, and `@e[type=cow,r=10]` with
every filter is untouched.

The words **beat** a player carrying one, deliberately: `me` has to mean me
every time or it is not worth teaching. `me` cannot collide at all — a gamertag
is at least three characters — and somebody actually named `Random` is still
reachable as `@a[name=Random]`.

### Three surfaces that can still say it

- **The parameter name**, which is the only thing on screen while you type the
  argument: `<targets_or_me: string>`. All 54 passthroughs and `/tp`.
- **The description**, reordered to lead with the plain words instead of
  `@s @p @r` — a description is cut off on the right, so whatever leads it is
  the part everybody sees.
- **A failed target**, which now points at the words rather than only refusing.
  Same in the creator console.

`/info ▸ Commands ▸ Who a command aims at` explains all of it in the same
plain-English register as the rest of that screen.

### The console stops leaking a registration detail

Bedrock links an Enum parameter to its values **by name**, so the parameter is
literally called `a:effect`. The console printed that at somebody who had just
typed a command wrong. The namespace comes off now.

### The test stub had never applied a single query option

`getPlayers` was `() => [...players]` — every `EntityQueryOptions` thrown away.
That is not a harmless simplification: `core/selector.js` exists to turn
`@e[type=cow,r=10]` into those options, so the stub agreed with any filter at
all and the whole translation went untested. `@a[name=Steve]` returned the
world. It now applies type, name, tags, gamemode, distance, `closest` and
`farthest`, and deliberately does **not** fake families — a test asking about a
family should fail to find one rather than be quietly told yes.

Two other tests were quietly passing for the wrong reason and are fixed: the
selector-to-`String` check read the source text rather than the registrations,
so rearranging the code broke it while the behaviour was fine; and the console's
"a name works too" used a stand-in named `Me`, which is a reserved word now.

40 suites, 2228 assertions.

## 2.5.6 — 2026-09-12

**The trident strikes mobs properly, and says what it did.** Plus a much bigger
orbital strike.

### Armour on mobs

The playtest said the trident did nothing to mobs. It turned out damage *was*
landing — only the armour break was missing — which makes it the commonest
possible cause: **most mobs are not wearing any.**

That is the real bug, and it is not in the breaking. It is that "nothing
happened" and "they had no armour" look identical from across a field, and so
does "they died before the three seconds were up". The strike now says which:

    Shattered 4 pieces of Zombie's armour.
    Zombie had no armour to break.
    Zombie didn't survive the three seconds.

### Three ways in, deduped

While chasing the wrong cause I moved the hit onto `entityHurt`. Keeping only
that would have been a **regression**: it needs damage to have been dealt, so an
invulnerable or creative-mode target would never storm.

So all three are subscribed — `projectileHitEntity`, `entityHurt`, and
`projectileHitBlock` for a trident that lands in the dirt — and whichever
arrives first wins. The others find the strike already spent, which is what the
`ap:spectral_spent` tag is for. It also stops a Loyalty trident starting a
second storm on its way back through somebody already at half a heart.

### A much bigger strike

| | was | now |
|---|---|---|
| TNT | 200 | **320** |
| spiral width | 22 | **48** blocks (96 across) |
| turns | 2.5 | **3** |
| drop height | 62 | **78** |
| aim range | 160 | **300** |

All still tunable in `< Code >` under Orbital strike. If 320 shells stutter the
realm, `nuke.tnt` is the dial.

### The stub was lying about addTag

`addTag` returned the Set it added to — always truthy — so "have I already done
this to you?" answered yes every time. That is exactly what a once-per-throw
guard asks, and it passed while guarding nothing. It returns true only for a new
tag now, the way the real API does.

## 2.5.5 — 2026-09-12

**The trident works, and the orbital strike is real TNT now.** Both from
playtest reports, and the first one was the more useful.

### The trident did nothing at all

Not a missing trail and a missing storm — **one failure**. If the tag never
lands on the thrown entity, the hit handler sees an ordinary trident and every
downstream thing is correctly skipped. No trail, no storm, no error.

It hung on **two events firing**: `itemReleaseUse` to notice the throw, and
`entitySpawn` to catch the entity it made. Which of the four use-events a
trident raises is undocumented — `itemReleaseUse` is the least used of them
across the 74 packs installed here, six against twenty-one for `itemStopUse` —
and whether `entitySpawn` fires for a projectile was a second guess stacked on
the first.

**Neither is used now.** The tick loop already ran every tick for the storms; it
also watches who is *holding* one, and adopts any thrown trident that turns up
beside somebody who was. Every step is a poll, so no event has to fire for any
of it.

The old test passed the whole time, because **it fired those events itself** —
testing that the handlers worked, never that anything would call them. The loop
body is exported and driven directly now, which is what would have caught this.

### The orbital strike drops TNT

The first version was a handful of `createExplosion` calls: an effect that
*looked* like a strike. The real thing is hundreds of primed TNT hanging in the
sky in a spiral, coming down together — and you can watch them fall. No number
of scripted blasts gets there.

Around two hundred shells, five arms, winding two and a half turns out to
twenty-two blocks, dropped from sixty-two up. **That height is the timing:**
nothing in Bedrock can set a TNT fuse, so the fall is what lines them up to
land as one detonation rather than a shower of airbursts.

Density is at the centre, which is what the reference looks like — `r` grows
linearly with the step so the inner and outer halves hold the same *number* of
shells while the inner half is a quarter of the area. Using `sqrt(t)` would even
that out and draw a flat disc instead of a galaxy.

Spawning is spread across ticks, because hundreds of entities in one tick is how
a server stutters. And the route is not assumed: `spawnEntity` is tried first
and `summon` second, with the winner logged — nothing installed here spawns
primed TNT from script, so it was not something to take on faith.

**Block damage still decides, but it now picks which strike you get.** TNT
cannot be told not to break things, so a server that wants the sound and the
fear without the hole keeps the scripted version.

Found while testing: `arms: 0` in config produced an empty spiral and therefore
**no TNT at all** — one mis-typed setting silently disarming the whole thing.
Clamped, so a bad number gives a plain strike and never none.

## 2.5.4 — 2026-09-12

**`/info`, and gating you can actually follow.**

### /info

Written for somebody who has never used a mod — the ten-year-old who joined a
realm, saw a coloured tag next to their name and wanted to know what was going
on. Three rules for every line of it:

- **Say what it does, not what it is.** Not "a permission node gating the
  teleport subsystem" — *"lets you go to people"*.
- **Show, don't describe.** Every command comes with a real example that works
  if you type it.
- **Only what they can use.** A member reading a list of staff commands learns
  nothing except that the mod is not for them. What staff *can do* gets its own
  page — including how to report one who is misusing it — and the detail appears
  only when you can actually use it.

Five pages: the commands you can use, what a rank is, how chat works, the staff
(either "here are yours" or "here is what to expect"), and what this mod is.

### Every lock, at once

The Orbital Strike has three, and it reported them **one per attempt**. You were
told it was not armed, armed it, and were then told about developer mode — a
second errand you could have run at the same time if anybody had said so.

Locked items now list everything outstanding, in the words the rank editor puts
on the button:

```
Orbital Strike
  Needs Ranks ▸ Staff tools ▸ troll
  Turn on developer mode — /mode developer
  Arm it — type toggle nuke in /menu ▸ Console
```

`whereToGrant()` derives that path from `nodeLabels`, the same function the
editor uses, so a message can never name a switch that does not exist under that
name. A test walks every node in every group and checks the two agree.

The Orbital stays the one thing an operator cannot casually reach — that is the
point of it — but the route in is now written down rather than discovered one
refusal at a time.

### Staff mode without vanish

`/mm` is three things at once: your things put away, your tools to hand, and you
out of sight. It demanded all three or nothing, so a rank holding
`admin.staffmode` but **not** `admin.vanish` went invisible anyway — and that is
the one part somebody might deliberately withhold, because a moderator you want
*visible* while they work is a real thing to want.

The first two happen regardless; the third is asked for. And it says so, because
silently not vanishing looks like a bug. Leaving still only un-vanishes people
staff mode vanished, which matters more now that some never were.

## 2.5.3 — 2026-09-12

**One switch for troll tools, and the chest stops hiding things.** Found by
opening `/items` as an operator and seeing three of seven, bunched in a clump.

### The world switch is gone

`feature.troll` was a second gate beside the rank node, and it was the wrong
shape twice over.

It confused exactly the person it was meant to protect. `has()` lets an operator
through any rank node, so the ladder half passed and the world half failed —
**silently**. The four missing items did not look switched off, they looked like
they did not exist, and the switch that would have brought them back was not in
that window.

And it asked a question the ranks already answer. *"Does this world have troll
tools"* is not separate from *"which ranks may use them"*: a world that wants
none gives the node to nobody. Same decision, made once, in the place people
already go to decide who may do what.

So there is one switch: **`admin.troll`**, in Settings ▸ Ranks ▸ the rank ▸ Staff
tools. No shipped preset grants it, so out of the box troll tools reach owners
and operators only — the same protection the old default-off switch gave.

`/sudo` came along too. It had **its own `admin.sudo` node** on the theory that
an owner might hand out troll tools while withholding that one — a distinction
nobody asked for, guarding a hypothetical, and a second thing to find and
understand for no gain. It answers to `admin.troll` now, and the dead node is
out of the node list, the bundles, and the two shipped ladders that granted it.
(That last one touches the presets, which are normally left alone — but a grant
for a node nothing checks is a lie in a list people read.)

### The chest shows everything, and says why

Leaving out what you cannot take read as *"there are three admin items"* — a
statement about the pack, and false. Locked rows now appear greyed with the
reason on them, and the reason names the switch rather than the symptom, because
the point of showing a locked row is that you can go and unlock it. The check is
re-asked when you tap, so a window left open is not a way in.

### And they are spread out

Seven in one nine-wide row had to sit shoulder to shoulder. They are on **two
rows** now, grouped by what the thing is and spaced two apart:

```
. . H . T . E . .      hammer · teleport · eye
. O . T . K . M .      orbital · trident · knockback · mirror
```

The layout test asks for the rule — on a row, evenly spaced, gaps of at least
two, centred — rather than for a list of numbers, so a new item fails it for a
real reason instead of for changing a constant.

## 2.5.2 — 2026-09-11

**Blanking a rank name now actually removes the tag.** Reported on CurseForge
against the released build:

> how can i disable the chat prefixes. Like the `General | [Member]` ones. I
> tried removing the names from settings but it still shows `| []:` in dark grey

They did the reasonable thing and the pack ignored them. `renderTag` built
`[` + name + `]` whether or not there was a name to decorate, so clearing a rank
left **`§8[]`** on every line — empty brackets in dark grey, and nothing in the
settings that would take them away.

A rank whose display says nothing now renders nothing. Whitespace and bare
colour codes count as nothing too, since a half-deleted `§8` is exactly what
gets left behind.

And an **empty token takes its gap with it**, so the line does not start adrift
where the tag used to be.

**The message is never touched.** A global space-collapse was tried here first
and turned `hello     there` into `hello there` — the pack quietly editing what
somebody said. Only gaps left by empty tokens close; what a player typed
survives exactly as typed, and a test pins that.

### What is still manual

The `|` in `General | [Member]` is a literal in `format.chatChannel`, not a
token, so blanking names cannot remove it. For a plain line, set `format.chat`
and `format.chatChannel` to `{NICKNAME}§7: §r{MSG}` in **Settings ▸ All
values** — or turn **Chat channels** off in Settings ▸ Configuration, which
switches from the channel format to the plain one.

## 2.5.1 — 2026-09-11

**A guard on the version number itself**, because the rule for it was ignored
four times in one day.

CLAUDE.md has said since 2.0.0 that a **minor is a whole new SECTION behind its
own toggle** — the troll section is the archetype — and that a major is a
milestone. Everything else, which is nearly everything, is a patch: a command, a
fix, a tweak.

Today the Orbital Strike took 2.2.0 while being one item *inside* the existing
troll section. A leak fix took 2.3.0. Automod changing its mind took 2.4.0. The
console parser took 2.5.0. Each one felt big while it was being written, and
**"felt big" is not the rule.**

Those numbers stand. Nothing is tagged or pushed, and renumbering six deployed
versions to correct a digit would cost more than the digit does. What changes is
that it cannot happen by habit again: `tools/setversion.py` refuses a minor
without `--section` and a major without `--milestone`, and the refusal names the
patch you probably meant:

```
refusing 2.6.0: a MINOR is a whole new SECTION behind its
  own toggle (the troll section is the archetype) — not a feature, not a fix,
  not a policy change. Nearly everything is a patch.
  Did you mean 2.5.1?
```

A flag is a sentence you have to be willing to write down. A rule in a file is
one you can drift past.

Same shape as the other three guards this project now runs on: `check_bumped()`
refusing an unbumped deploy, the stale-count test, and the verifier refusing a
test file that never runs. The pattern is consistent enough to state plainly —
**a rule I can forget should be a tool that refuses.**

## 2.5.0 — 2026-09-11

**The console runs Admin+'s own commands now**, not just vanilla ones.

```
gm creative @a
ban Steve griefing the spawn again
tp @p
```

No `a:` prefix needed, and the pack's commands are tried first — a line that
is not one of ours falls through to the vanilla whitelist exactly as before.

### Why it could not before

`runAsServer` hands a **string** to the dimension, which is the only thing the
dimension understands. A pack command is not a string: it is a handler the
engine calls with arguments it has already parsed. From a text box, nobody has
parsed anything — so the console could reach `/kill` and never `/gm`.

`core/dispatch.js` is that parser, and it is short because it does not invent
one. The registry already records every command's typed parameter list, and
`core/selector.js` already turns selector text into entities — the one genuinely
hard conversion, and the one that took two days to get right. Everything else is
a number, a boolean or a word.

**It loosens no permission.** Each command's own `perm` is checked exactly as
the engine checks it, so the console reaches precisely what the person at the
keyboard could have typed — it just saves them the `a:`. Every run is logged and
announced to online owners, same as before.

Two touches that make it feel like a command line: the **last string parameter
swallows the rest of the line**, so `ban Steve griefing the spawn again` keeps
every word without quotes; and a selector matching nobody is an **error** rather
than an empty list, because handlers written against the engine have never had
to consider one — the engine refuses the command before calling them.

### Two test files were never being run

And one of them had been wrong for six versions because of it.

`tests/orbital.test.js` sat on disk unregistered. It went stale the moment the
troll gate was consolidated into `core/trollgate.js` in 2.2.4 — the two messages
it asserted moved — and nothing said so, **because nothing ran it**. Thirty-seven
assertions quietly guarding nothing, while every report's count looked healthy
because it was only ever counting the files that did run.

`npm test` is a hand-written `&&` chain, which is exactly what makes this
possible: adding a test file is one edit and adding it to the chain is another,
and only the first one is obvious.

`tools/verify.py` now compares the files on disk against the ones the script
names, in both directions — a file that never runs is a **problem**, and so is a
name in the script with no file behind it. Proved by unregistering one and
watching the verifier refuse.

The real count was never 2079. It is **2149**, across **40** suites.

## 2.4.5 — 2026-09-11

**Four feature switches were on no screen at all.** Asking "where do I find
this?" about the troll section turned out to be the right question, because the
answer was: nowhere.

`feature.troll` gates `/smite` and three of the seven admin items — the
Knockback stick, the Spectral Trident and the Mirror Totem — and it ships OFF.
It was reachable only through **All values** or `< Code >`, one field among
hundreds. A switch nobody can find is a section nobody can turn on, which is
worse than not having the switch.

It is on **Settings ▸ Configuration** now, with the rest. And the guard written
to stop it happening again immediately found three more in the same state:
**Private messages**, **Emotes** and **Ender chests** — all shipped, all
toggleable, none of them on a screen. All four added.

The test compares the Configuration screen against every `feature.*` key in
DEFAULTS, in both directions: a key with no row fails, and a row naming a key
that does not exist fails too, so the list cannot rot from either end.

## 2.4.4 — 2026-09-11

**The Mirror Totem joins the Spectral Trident.** Both on the troll gate now:
the same category seen from both ends — one is what you throw, the other is
what you hold when somebody throws theirs. Splitting them would have meant a
rank that can hand out the attack but not the answer to it.

It was on ' + chr(96) + 'admin.staffmode' + chr(96) + ', which every staff member has.

### A comment that was answering a different question

The trident carried this, directly above its gate:

> **canActOn, not canTrollOn.**

That was true about the *hit* — which does ask the strict ladder, when it
lands — and false about the line it sat on, which is ' + chr(96) + 'trollAllowed' + chr(96) + '. Two gates
answer two different questions, and the comment only described one of them
while appearing to describe the other.

It now says both: **who may take it** is the troll section plus the ladder's
troll node, and **who you may hit with it** is asked again at impact and is
canActOn.

## 2.4.3 — 2026-09-11

**The Mirror Totem.** Everything that hits you hits whoever swung it instead,
and you take none of it. 165 charges — an unenchanted iron helmet's worth — and
when they run out it becomes an ordinary totem of undying.

Two problems, and the second is the interesting one.

### A totem has no durability

`minecraft:totem_of_undying` is not a tool, so there is no damage component to
decrement and no bar to draw. The count is written into the **lore** instead,
beside the serial, and the stack is re-minted on every hit.

That is better than the alternative rather than a workaround: the charge travels
with the **item**. Drop it, trade it, leave it in a chest — it is the same totem
with the same charges left. A count kept in world storage against a player id
would be none of those things, because an item has no identity to key on.

The serial and the count are separate lore lines on purpose, so re-minting
changes the number without ever touching the thing that proves it is ours. And
an absent count means *not one of ours* rather than "full", so a totem somebody
found in a chest never reads as a fresh mirror.

### Mirroring the hit that kills you is a question about order

Healing the damage back afterwards is too late. They are already dead, and a
corpse cannot be topped up. The only way to survive a lethal hit is for the
damage **never to land**.

So it refuses the hit in `beforeEvents.entityHurt` — the same two-tier shape
spawn protection has used in `features/warps.js` all along: cancel it where the
runtime allows, heal it back where it does not. On the preferred path *all*
damage is mirrored, lethal included, exactly as asked. On the fallback path
everything survivable is mirrored exactly and a killing blow still kills — and
the item is honest about that, because it is a real totem of undying and
vanilla's own mechanic catches that one.

### It never volleys

Applying the reflected damage raises the same event again. If the attacker is
holding a mirror too, the two would bounce the hit between them until something
gave — and what gives is the server. A reflection never reflects: one bounce,
then it stops. The guard clears even if the reflection throws, because a flag
stuck on would silently ignore every hit for the rest of the session.

It works from either hand, the way a totem does in vanilla.

### The chest

Seven items now, so the row is 10–16 — which is dead centre, one blank at each
end. The layout test wanted that within one slot and got it exactly.

## 2.4.2 — 2026-09-11

**The Spectral Trident does something now.** Three acts, eighty-four ticks.

| | | |
|---|---|---|
| **0–3s** | the grind | the dust closes in while their health drains |
| **3s** | the break | every piece of armour destroyed, health pinned at half a heart |
| **+0.5s** | the collapse | the swirls fall inward onto them |
| **+0.7s** | the shockwave | and back out, a red ring running across the ground |

Three seconds because that is long enough to be a thing *happening* to somebody
rather than a hit they read about afterwards. Everyone nearby gets those three
seconds to watch it and work out who is doing it.

### It cannot kill, by construction

Health is **set**, not damaged. `applyDamage` runs through armour, resistance
and absorption, so the same call lands differently on different people and can
finish somebody off — and a weapon whose whole description is *"drops them to
half a heart"* must not sometimes drop them to nothing. Setting the value makes
the floor exact and unkillable.

It only ever takes health away, so somebody already under the floor is left
there rather than healed up to it. And the starting health is read **once**: re-
reading it each tick would chase a moving number, so anything else hurting them
mid-grind would stretch the curve instead of leaving it on schedule.

The armour is **destroyed, not dropped** — armour on the floor is armour they
pick straight back up. The held item is left alone; this is about what protects
them, not about disarming them.

### It moved to the strict ladder

**`canActOn`, not `canTrollOn`.** It was a light show when it only drew
particles. It strips somebody's armour and pins them at half a heart now, and
the rule this pack settled on two versions ago is that a tool leaving a mark
somebody has to appeal belongs on the strict rule. Troll tools are for things
you laugh about afterwards.

And the ladder is asked **at the moment it lands**, not only when the chest was
drawn. Holding the trident is not permission to use it on somebody above you,
and the throw is the only other place the question could be put — by which point
it is already in the air. A strike on somebody who outranks you scatters, and
says so. Every strike on a player is logged.

### Drawing

The collapse reuses the swirl with a `squeeze` argument rather than a second
renderer, so the ten orbits keep their identities as they close in instead of
being replaced by a different effect.

The shockwave scales its point count with its radius. A fixed count spaced
evenly around a growing circle turns into separate dots racing apart, which
reads as debris; scaling keeps it a ring.

A storm on a *place* — a trident in the dirt — draws all three acts and harms
nobody, which is what makes it safe to start the visual before knowing what was
struck.

## 2.4.1 — 2026-09-11

**The Spectral Trident.** Throw it and red dust turns around it in the air;
whatever it strikes wears a storm of it. Loyalty III, so it always comes back.

### Why a trident and not an arrow

An arrow is **ammunition**, and that ruins it twice over. The bow picks a stack
out of your inventory, consumes it, and spawns a generic `minecraft:arrow` that
carries none of the item's name or lore — so you cannot tell which arrow was
fired. Worse, *you cannot choose which one the bow takes*, so somebody carrying
both normal and special arrows would fire them at random. "Reload with normal
arrows and nothing happens" cannot be built on that.

A trident **is** the item. You throw the one in your hand, so there is nothing
to pick and nothing to guess — and Loyalty proves the stack survives the flight,
because returning that exact trident with its enchantments is what Loyalty does.

No custom item was needed: it is a signed vanilla trident, like the Ban Hammer.

### How it knows

Three events, because a throw and its consequences are three facts the engine
never joins up:

1. **release** — the trident is still in their hand, the only moment its
   signature can be read at all
2. **spawn** — the thrown entity appears carrying nothing, so it is **tagged**
   here, off the back of the release just seen
3. **hit** — the tag says it was ours

Same trick `buildLine` uses to pin a selector's matches to what the engine
actually resolved.

### The dust

`minecraft:redstone_wire_dust_particle` — the id three Soulbound souls already
draw with, so it is proven on this engine and proven to render in open air.

The technique is Soulbound's too: a `phase` driven by the clock so the ring
genuinely **turns** rather than sitting still, points spaced evenly around the
circle, and every `spawnParticle` wrapped, because one in an unloaded chunk
throws and a lost frame must not take the effect with it.

**In flight**, six points a tick — enough to read as a ring at the speed a
trident moves, cheap enough to run on several at once.

**On impact**, ten swirls for about two seconds. Each gets its radius, height,
speed and *direction* fixed when the storm starts rather than re-rolled per
frame: re-rolling every tick is a fog of unrelated dots, while fixing them means
ten things that visibly **orbit**, at odds with each other — which is what reads
as erratic. A wobble on top stops them looking like clockwork, and the whole
thing tightens as it runs so it closes in rather than just stopping.

Ten particles a tick, inside the budget Soulbound's spiral works to. The storm
**follows the victim**, and falls back to where they were standing if they die
or log out mid-swirl rather than vanishing.

### Also

The `/items` chest holds six now, so the row moved to 11–16. Six items cannot
sit evenly *and* symmetrically in a nine-wide row, so the layout test asks for
centred **to within one slot** — otherwise it would fail on every even count
rather than on a real mistake. It caught the sixth item landing outside the row,
which is exactly what it was written for.

## 2.4.0 — 2026-09-11

**Automod stops watching and starts acting.** It mutes spammers on a ladder,
speaks in its own name, and everything it hands out expires.

A minor, because this reverses a rule this pack has stated since it was
written — *"nothing is ever punished automatically"* — and adds a whole class of
behaviour behind it.

### Why the reversal is narrow

That rule was right about **guesses**. An ore-vein alert or a break-rate flag is
inferred from behaviour that might be innocent, and a guess must never punish.
Those still only alert, and they stay staff's call.

Flooding chat is different. It is **counted, not inferred**, and the person
doing it knows they are doing it. Twitch has worked this way for a decade and
nobody finds it unjust, because the first thing that happens is being told and
the punishment is a minute.

### Typing fast is not spamming

One threshold had to be either chatty or strict, so it was set high enough not
to punish ordinary excitement and therefore high enough to miss real flooding.
There are two lines now:

| | default | what happens |
|---|---|---|
| `automod.spamRate` | above 6 in 10s | *"You are typing quickly."* Nothing else — no strike, nothing recorded, staff not told. |
| `automod.spamHard` | above 10 in 10s | a strike, and strikes escalate |

Three quick "yes" in an argument is the first one, and must never put anything
on somebody's record.

### The ladder

`automod.spamLadder`, seconds per strike, shipping as `0, 60, 300, 600`:

1. **told** — *"Stop spamming. Carry on and you will be muted."*
2. **1 minute**
3. **5 minutes**, and a warning goes on the record
4. **10 minutes** — and every time after that

The **last rung repeats**, so a four-entry ladder never quietly stops punishing
on the fifth offence. A mis-typed ladder falls back to the shipped one rather
than to no punishment, because the failure mode of a bad setting must not be
"automod stopped working".

Strikes are forgotten after `automod.spamForget` (30 minutes) and on leaving.
Without that the ladder is permanent for the session, and a second offence an
hour later lands on the ten-minute rung — which reads as broken rather than
strict.

### It speaks as [Automod]

Never as `[Admin+]`. The pack's prefix means *a person with a rank did this to
you*; a mute nobody chose has to say so, or the first thing the player does is
accuse whoever happens to be online. The warning it files is signed **Automod**
too, not "console".

### A timed mute now says when it is over

Nothing did. A mute with a length announced itself at the start, and the only
way to find out it had lifted was to try talking — so a one-minute mute was
indistinguishable from a permanent one until you guessed right. **A punishment
with a stated length has to say when the length is up, or the length is
decoration.**

The trick is that no new state was needed: a record whose `until` has passed is
already inactive, but the mirror **tag** is still on them, and that pairing means
exactly one thing — this expired and nobody has been told. It works for mutes
laid down before the sweep existed, and survives a reload. This covers every
timed mute, not just automod's, and it ends in the voice that started it.

### Warnings expire

**48 hours** by default (`warnings.expire`), because a warning is a nudge with a
memory rather than a mark for life — somebody told off on Tuesday should not
still be one step from a ban on Friday.

**Severe ones never expire**, which is the whole reason the flag exists: the
things worth remembering past the week are exactly the ones somebody chose to
mark. The toggle ships **off**, so permanence is a decision rather than an
accident. `0` keeps everything forever.

Staff can still see the lot — `warningHistory()` keeps expired entries, because
"clean now" and "never warned" are different facts and only one of them is
reassuring.

## 2.3.1 — 2026-09-11

**The whole observe class, swept.** The audit two versions ago looked for
commands that *target* a player and had no idea a command could *watch* one.
Watching was where everything left was hiding.

### The action log remembered what the notice refused to say

`core/audit.js` has refused since 2.1.x to tell a moderator that an operator
opened somebody's ender chest. **The stored log then remembered it and showed
them anyway**, off a screen asking only for `admin.logs`. The leak was never
closed — it was delayed.

Both ends of an entry are checked now, the way the live notice checks both ends
of an action: the **actor** — whose action it was, the half the notice was
missing in 2.1.x and the log was missing entirely — and the **target**. Filtered
inside `listScreen`, which all five doors funnel through (Recent, a branch, a
search, and both halves of one person's history), because a funnel is only a
funnel if nothing goes round it. The People screen's *counts* are filtered too:
a count is smaller than a line and leaks the same fact.

Anything you were part of stays yours to read, whichever end you were on. An
entry about you is how an appeal starts.

### Reports needed a category, and a rule about who hears

Reporting upward is the point — **being told about it is not.** A report about
an owner alerted every moderator: upward gossip they could not act on, and the
queue kept showing it to them.

But that rule alone was too blunt, because **staff misconduct is not the same
report.** The other four categories are about a player and go to staff; this one
is about staff and has to go over their head. So there is an `abuse` category
now, and the picker spells out what it is for:

> **Staff abuse** · a staff member misusing their tools

"Abuse" on its own would not tell a member that this is where you report a staff
member — they would file it under Other, and it would read as a complaint about
a player. Every category has its own written line for the same reason.

**And the person reported never sees the report.** `canSeeActionsOf` answers
*true* when the viewer is the subject — right for reading your own audit trail,
catastrophic here: the reported staff member would have been shown the report
against them, with the reporter's name on it. An `abuse` report is exactly the
case where being tipped off *is* the harm. The target is refused before the
seeing rule is consulted, and a test pins that order.

### A guard that knows about watching

The old one counted commands that target a player. The new one asks which files
**read one player's history and show it to another** — chat, the action log,
warnings, reports, spy — and fails unless each consults the ladder or is named
with a reason. The stores themselves are exempt and say why: they hand back rows
and have no viewer to check against.

It was tested by deleting the check from the action log and watching it fail.

## 2.3.0 — 2026-09-11

**Two ways a moderator could read upward, both closed.** The question that found
them: *can a mod see a prchat between an owner and a member?* The answer was
yes.

A minor rather than a patch because the chat log now records a field it did not
have, and reading it back is gated where it never was.

### Social spy looked in every direction

`spy()` checked `chat.spy` and nothing else, so a moderator holding it read an
**owner's** private messages and `/prchat` sessions, live. Same leak the staff
notices had before 2.1.x — except carrying the actual conversation rather than a
notification about one.

**A conversation has two ends, and both must be visible to the watcher.** An
owner messaging a member is not readable by a moderator just because the member
is beneath them: the line contains what the owner said. So both participants go
through `canSeeActionsOf` — the seeing rule, equal-or-below, so peers still
watch each other and only what is above you closes.

This is why the audit in 2.2.9 let `/prchat` and `/pm` through with "a message
is not something done *to* somebody". That was true about **sending** one. It
said nothing about **watching** one, and watching was the hole.

### The chat log gave back rooms you cannot enter

Channels are not all public. `core/channels.js` says it outright — a channel
made later gates on its own node, *"which is what lets a manager run a room most
staff cannot read"*. Those lines went into the log all the same, and the log
asked only for `admin.logs`. So a moderator read back a manager-only room, off a
screen captioned **"Public chat only"**.

You can read back what you could have heard. Every one of the three doors into
the stored chat filters now — Recent, Search, and one person's own history —
because a single unfiltered door is the whole leak.

Entries record the channel's **id** as well as its display name, since a display
name is a label an owner can rename while the id is what `canUse()` answers on.
Lines written before this version have no id, so their display name is matched
against the live channels instead — and a line from a room that no longer exists
is treated as **restricted**, because the one thing that must not happen is
defaulting an unknown room to readable.

The caption now says what is true: private messages are never recorded, and you
only see rooms you can enter.

## 2.2.9 — 2026-09-11

**Every command audited against the hierarchy rules.** All 55 pack commands
read from source — not from memory — and sorted into three boxes: checks the
ladder, deliberately does not, or was a gap.

### One real leak, in two places

**Reading somebody's warnings did not consult the ladder.** `/warnings <player>`
needed `admin.warn` and nothing else, and the panel's **Warnings** button was
the same — so a moderator could read an owner's disciplinary record. That is
the same leak the staff notices had before 2.1.x, arriving by a different door.

Both now use **`canSeeActionsOf`** — the *seeing* rule, equal-or-below — rather
than `canActOn`. Reading a record is not acting on somebody, and the strict rule
would also have shut out your peers, which is not the complaint.

### Nine commands target a player and check nothing, on purpose

Each now carries a written reason, and the reasons are tested:

| | |
|---|---|
| `/msg` `/pm` `/prchat` `/praccept` `/prdeny` | a message is not something done *to* somebody — a moderator may PM an owner |
| `/report` | reporting upward is the entire point; a member must be able to report staff |
| `/tpa` `/tpahere` | a request, not an act — the other person accepts or declines |
| `/unmute` | **un-gated on purpose.** A mute that came apart must be fixable by whoever is there, or the player stays stuck until the right rank logs in. This is a fix, not a philosophy. |

### Everything else was already right

`/ban` `/mute` `/kick` `/warn` `/nick` `/sudo` `/vanish` `/tp` `/mm` check
directly; `/gm` `/gmc` `/gms` `/gma` `/gmsp` `/grant` `/invsee` `/ec`
`/enderchest` check inside the screen or helper they call — which is why the
audit had to read the file rather than the command block, and why the test that
pins it does both.

`/smite` and the Knockback stick use `canTrollOn`, the equals-allowed rule. The
54 vanilla passthroughs are filtered centrally where the selector resolves. The
Ban Hammer went onto the ladder in 2.2.5.

### The guard

A test walks every `command({ … })` in the pack — found by matching braces, not
a regex that truncates at the first `}` inside a handler — and fails if a
player-targeting command neither checks nor has a reason. The reason list is
checked from both ends: a name for a command that no longer targets anybody, or
one that has since grown a check, fails rather than sitting there excusing
nothing.

It distinguishes the **file** from the **block**, because one file holds both
kinds: `modcommands.js` has `/ban`, which checks, next to `/unmute`, which
deliberately does not.

### Still open, deliberately not changed

**Viewing an inventory or ender chest is not gated on the ladder.** The code
says why: looking is not an action against somebody, and the screen already
refuses to let you *take* from someone above you. By the same reasoning the
warnings fix just used, viewing arguably wants `canSeeActionsOf` too — but that
rationale was written down deliberately, so it is being raised rather than
overturned.

## 2.2.8 — 2026-09-11

**Logs read as text now, grouped by day.**

They were a wall of buttons — one per entry, its text in `§8`, which is dark
grey on a grey button face. **The thing you were trying to read was the least
legible part of the screen.** Buttons are for doing things; a log is for
reading.

So the entries live in the form's *body* now, the way the Credits screen puts
its text, under a day heading:

```
Today
20:32 Banned Steve
  Alex · griefing · permanent
20:22 Muted Kai
  Alex · 10m

Yesterday
20:20 Gave Kai Moderator (undone)
  Alex
```

"Today" and "Yesterday" are named rather than dated, and the clock is **local**
— the person reading is standing in the world, so yesterday should mean their
yesterday, not UTC's. Anything older gets a day and a month.

The palette is the actual fix. `§8` is fine for a timestamp because a timestamp
is a label, but the sentence is `§f` and the actor is `§7` — that second one is
what had vanished into the button.

Buttons are down to what buttons are for: **▲ Newer**, **▼ Older**, and **Open
an entry** for when you want the detail or an undo. Tapping an entry is not
lost, just moved behind one button instead of being the only way to see
anything.

### Chat especially

The action log says who did what *to* somebody; the chat log says what was
actually said — and a conversation split one-line-per-button is the one thing
you cannot follow. Run together under a day heading it reads the way it was
said:

```
Today
19:41 [global] Kai: who broke the bridge
19:41 [global] Steve: not me
```

Both screens share one reading view, so they cannot drift into two
different-looking answers to the same question.

## 2.2.7 — 2026-09-11

**The Ender Eye has a menu now, not a list.** Two doors:

- **Players** — everyone online, with how far away they are or which dimension
- **Location** — the world dropdown and coordinates, as before

and **Where I'm looking** kept beside them, because it answers neither question
and needs no argument at all: it is the only one that reaches a place nobody is
standing and you cannot name.

### Picking a player gives you four things

| | |
|---|---|
| **Go to** | jump to them |
| **Bring here** | move them to you |
| **Teleport** | send *them* to coordinates |
| **Swap places** | trade positions |

**Going to somebody is not something done to them, so it needs no rank check.
Moving them is.** Go to is always there; the other three appear greyed with
"outranks you" for anybody above you, because a missing button reads as a broken
menu while a greyed one reads as a rule.

The coordinate form is the same form either way — one box, one set of refusals,
one place to get the height rule right. It opens on the **subject's** position
rather than yours: sending somebody ten blocks up means ten above where *they*
stand, and a box pre-filled with your coordinates would quietly mean somewhere
else. The rank is checked again after the form closes, because it was open for
as long as they took to type.

A swap reads **both** positions before moving anybody. Teleporting one and then
asking where the other is would send the second to where the first no longer
stands.

### `bring` came off the dropped list

It was removed on purpose in an earlier life, alongside homes and fly, and
CLAUDE.md said not to build it unasked. It was asked for. That note now records
the reversal so the rule does not quietly delete it again — and it is a menu
entry rather than a command, which is what the standing "no command sprawl"
decision wants anyway. The audit log already had a phrase for it.

## 2.2.6 — 2026-09-11

**A peer cannot ban a peer.** 2.2.5 made one rule out of two different
questions, and this splits them again.

The reasoning that went wrong is worth writing down: the Knockback stick
obviously should work between equals, so `canActOn` was loosened to
equal-or-below — and that quietly meant a moderator could ban another
moderator. One example, generalised into a rule that covered punishments.

The difference is not how much a thing hurts. It is whether it is an exercise of
authority or a bit of noise between peers:

- **`canActOn` is strictly below you again.** Bans, kicks, mutes, warns,
  freezes, rank changes, the Ban Hammer, and all 54 vanilla passthroughs. Two
  moderators are not each other's moderators — that is what the rank above them
  is for, and a punishment one equal hands another has no authority behind it.
- **`canTrollOn` is equal-or-below**, and only the Knockback stick and `/smite`
  use it. Nothing punitive does, and nothing punitive should: if a tool leaves a
  mark somebody has to appeal, it belongs on the strict rule.

Both keep the same two exemptions — a config owner acts on anyone and is acted
on by nobody, an operator acts on anyone but a config owner — and a test pins
that the equal case is the **only** place the two rules disagree.

### The coverage guard learned two things

It accepts `canTrollOn` as asking the ladder, which it is. And it strips
**block** comments as well as line comments before looking: a `/** … */`
paragraph explaining why `canActOn` is the wrong question somewhere would
otherwise have read as the check itself. That is the third time a test here has
been at risk of agreeing with its own prose instead of with the code.
## 2.2.5 — 2026-09-11

**Nothing reaches above you.** The ladder is now asked by everything that acts
on a player, and it answers the same way everywhere: **your equals and everyone
below you, yes. Anyone above you, never. Operators, anyone.**

### The rule changed: equals are in

`canActOn` was strictly-above, so two moderators could not moderate each other
and a mod could not knock a peer about. It is equal-or-below now.

The consequence is worth stating plainly rather than discovering: **a peer can
ban a peer.** That is the stated rule, and the ladder is how you change it — give
the people who should be untouchable a heavier rank, not an equal one. A config
owner is still immune to everyone, online or not, and an operator still acts on
anyone but a config owner.

Nothing failed when this changed, because **no test pinned the equal case** —
which is how a rule can be inverted without anything noticing. It is pinned now,
both directions, plus the operator bypass.

### The 54 vanilla passthroughs had no rank protection at all

This is the real hole. Every command in the panel and every pack command checked
`canActOn`. The passthroughs checked **nothing** — so a moderator could `/slay`
an owner, `/eff` them poison, `/dmg` them, `/label` them or `/move` them into
the void. The permission node said who may use `/slay`; nothing said who they
may use it *on*.

One filter, at the point the selector is resolved, covers all 54. Mobs are
untouched — a zombie has no rank — so `/slay @e[family=monster]` behaves exactly
as before. When a selector matches people you may not touch:

- **all of them outrank you** — refused outright, so the command cannot report a
  cheerful "0 affected" for what was a permission failure
- **some of them do** — the rest go through and you are told who was skipped.
  Silently trimming the set would make `/slay @a` look like it worked on
  everybody.

### The Ban Hammer was protecting the wrong people

It had one guard, and it was not the ladder: anybody who *also* held
permanent-ban permission was immune. Two things were wrong with that. It let a
moderator strike an **owner** who happened not to hold that node, because it
never asked who outranked whom — and it was a rule nothing else used, so the
hammer protected a different set of people from every other way of banning
somebody. It asks the ladder now, like everything else.

### A guard, so this cannot come back

A test walks every feature file. Anything that takes a player as a command
argument must either call `canActOn` or be named in a short list with the reason
it does not:

| exempt | why |
|---|---|
| `privatechat.js` | a message is not something done *to* somebody — a moderator may PM an owner |
| `reports.js` | reporting upward is the entire point; a member must be able to report staff |
| `tpa.js` | a request, not an act — the other person accepts or declines |

Adding a command that targets somebody and forgetting the check fails the suite.
The list is checked too: a name on it for a file that no longer exists, or one
that has since grown the check, is flagged rather than left to rot.

## 2.2.4 — 2026-09-11

**Every admin item answers to your rank, and `/mm` hands you the same set
`/items` offers.** Four gates were checked; two were wrong and one door was
locked against the people meant to come through it.

| item | answers to |
|---|---|
| Ban Hammer | permanent-ban |
| Teleport compass | teleport |
| Ender Eye | teleport |
| Knockback stick | **troll tools** — was staff mode |
| Orbital Strike | troll tools, armed, operator + Dev |

**The Knockback stick was on `admin.staffmode`.** Every staff member got it
whatever the ladder said about troll tools, and switching the whole troll
section off did not take it away. It answers to troll now — and troll means
*both* switches: the owner's `feature.troll` and the rank's `admin.troll`,
which sits in Settings ▸ Ranks ▸ Staff tools as **troll**.

It was asked in **two** places — when the chest is drawn and again when the
stick is swung — so fixing one would have handed somebody an item that did
nothing when they hit with it. `core/trollgate.js` is now the single answer, and
`/smite` and the Orbital Strike use it too. Three troll tools had three
different answers to one question.

### `/mm` carries the whole catalogue

The staff-mode bar was a fixed list of two, plus the hammer if you could ban
forever; nothing else in it consulted your rank at all. It is built from the
same catalogue `/items` offers now, through the same gates, so the two can never
disagree and turning a permission off takes the tool from both.

That surfaced a **duplicate**: the bar carried its own Teleport compass, same
type and same name as the `/items` one, with no permission gate. It is gone —
the catalogue's version replaces it, gated. What is left in the bar's own list
is the Leave clock, which is the only thing that exists solely inside staff
mode.

### The bug that duplicate was hiding

`toolFor()` decided whether an item was a staff tool by looking for the world
serial — which **both** signatures carry. The two sigils exist precisely so the
two item sets cannot trigger each other's handlers, and this was the check not
reading them. An `/items` compass held in staff mode matched here as well, so
one right-click fired both handlers and teleported you twice, to two different
people. It checks the sigil now.

### `/items` refuses instead of opening empty

It demanded `admin.staffmode` to open, which locked out a rank holding only
teleport — somebody entitled to the compass and the eye could not reach the
chest they were sitting in. The command has no permission of its own now; the
items decide. Hold one and it opens, hold none and it says so:

> You don't have permission to use any admin items.

An empty chest reads as "there are no items", which is a statement about the
pack. The true statement is about the rank. (An operator passes every gate
regardless — that is `has()` keeping a fresh world's host from locking
themselves out.)

## 2.2.3 — 2026-09-11

**A verification pass, and what the engine had been saying all along.**

Minecraft's own content log has been printing this at every load for months:

    Custom Command alias [tp]  already in use. Required to use full name [a:tp].
    Custom Command alias [msg] already in use.
    Custom Command alias [me]  already in use.

Three of the pack's own command names are owned by the game. The 54 passthroughs
were renamed precisely to avoid that; the pack's own commands were never put
through the same check. **The audience holds a rank and not operator**, and that
is what decides how much each one costs:

- **`tp`** — vanilla's needs operator, so for a ranked non-op `/tp` does nothing
  at all. The answer is the **Ender Eye**: `/port` hands one over and the eye
  opens a menu of who to jump to, so the person who cannot type `/tp` never
  needed a name to type. Both doors — `/port` and `/items` — are now pinned as
  names the game does not own, because a collision there would send them to
  vanilla exactly as `/tp` does.
- **`msg`** — vanilla's works for everybody, so it silently *succeeds* while
  bypassing this pack's version: no socialspy, no chat log, and a muted player
  still gets their message out. `/pm` is the way through, and `/msg`'s own
  description has said so all along.
- **`me`** — same shape, lower stakes. `/emote` works bare.

A test pins the three, so a fourth cannot appear unnoticed.

### tools/state.py was hiding the thing it exists to show

Two faults, both of the kind that made the storage bug invisible for six
versions:

- It read the newest content log, which is not the newest log that *ran* Admin+.
  A world opened without the pack buried the session that mattered, and the
  report claimed there was no Admin+ startup line about a build that had run
  fine hours earlier. It now walks back to the newest log that actually loaded
  the pack, and says how many it skipped.
- It counted the 28 early-execution storage warnings as problems. They are
  expected — a Table is built while modules evaluate, and each one retries on
  the first tick — and the log says so two lines later. Twenty-eight lines of
  noise is where a real error hides. They are now reported as retries **only
  when the recovery line is actually present**; without it they are called out
  as the first thing to read.

### Checked against the game rather than against the tests

Every script call the last three versions added was verified against the 74
behaviour packs installed on this machine — `beforeEvents.itemUse` with
`event.cancel`, `system.runTimeout`, `createExplosion(location, radius, opts)`,
`getPlayers({location, maxDistance})`, `setItem(selectedSlotIndex, undefined)`
and the bare-name `addEffect("darkness", …)` form. All six are in packs the game
already runs.

That is still **Tested**, not **Proven** — none of it has been seen working in
this world. But it is no longer only Node's opinion.

## 2.2.2 — 2026-09-11

**`/tp @p` works, and a name now means the name you can see.** Two fixes in the
three commands that get typed hardest — kill, effect, teleport.

### `/a:tp` was still asking the parser

It was the pack's own teleport, and it still declared its arguments as
`PlayerSelector`, which is the shape the 54 passthroughs were moved off in
2.1.21. The engine expands a selector parameter at the command's declared
permission level — `core/registry.js` declares `Any` for everything — and every
`@` form is refused there, before the handler runs. A literal name got through,
which is exactly why the breakage looked random: `/tp Steve` worked and
`/tp @p` did not.

Both arguments are plain text now and `core/selector.js` resolves them through
the script API, the same route everything else takes. `@s @p @r @a` all work,
with filters. The cost is the one the passthroughs already pay: the game no
longer offers the selector list as you type, so the vocabulary rides in the
command's description instead.

### A name now includes a nickname

`core/selector.js` matched the gamertag and nothing else, so `/eff Starlight
speed` answered *"nobody here is called Starlight"* about somebody standing in
front of you wearing exactly that name. Admin+ shows a nicknamed player as their
nickname in every list, nametag and chat line — that is the name staff read off
the screen and type back in.

The **gamertag wins** when both could match. It is the name that cannot be
changed by the person answering to it, so a moderator typing a gamertag they
looked up in the ban list can never be redirected onto somebody who nicknamed
themselves that. Nicknames are compared with their formatting codes stripped,
because the codes are not something anybody can type.

Several matches come back as several — a shared nickname is a real situation,
and silently picking one of two people is the worse answer.

### And the thing that turned up while fixing it

`/slay` and `/eff` were traced end to end and are sound: both take the direct
script-API route — `entity.kill()`, `entity.addEffect()` — with no command text
and no parser anywhere, which is the route `/gm` has always taken.

But **`/a:tp` was not the only one left.** Roughly two dozen of the pack's own
commands still declare `PlayerSelector` — `/ban`, `/mute`, `/warn`, `/nick`,
`/invsee`, `/smite`, `/sudo`, `/tpa`, `/vanish`, `/ec`, `/gm`, `/msg` and the
rest — and every one of them refuses `@p` today, for exactly the same reason.
Nobody noticed because people type a name or leave the argument off, and those
are the two cases that work.

They are not fixed in this version. They are **counted** in
`tests/vanillacmds.test.js`, file by file, so the number goes down as they are
converted and nobody has to hold the list in their head. Lowering it means a fix
landed; raising it means somebody wrote a new command with the broken shape.

## 2.2.1 — 2026-09-11

**The Ender Eye's Location screen picks a world too.** A dropdown above the
coordinates — Overworld, Nether, The End — opening on the one you are standing
in, so a jump within it still needs nothing but a number.

That was the half of the question coordinates alone could never answer, and it
brings a footgun the rest of the eye never had. **Every other teleport here
stays in the world you are already in, so the height you type is always a height
that exists.** Pick the Nether with `~` still in the Y box while standing at 200
in the Overworld and you arrive inside the bedrock roof — which is not somewhere
you walk out of.

So the range is checked, and the refusal **names the world and the limit**:
"Nether only goes from 0 to 127 — 200 is outside it." Refused, never clamped;
silently moving somebody 73 blocks from where they asked is worse than telling
them the number was wrong. The ceiling itself is out as well, because the top of
the range is where blocks stop rather than a place to stand.

The heights are read from the engine where it will say, falling back to the
known table. The Overworld's floor has already moved once, in 1.18, and a
hardcoded number that disagreed with the game would refuse real heights.

The confirmation only mentions the world when you actually changed it.

## 2.2.0 — 2026-09-11

**The Orbital Strike.** A fishing rod in `/items`. Aim at something across the
map, use it once, and it is gone — then the sky goes dark, a warden heartbeat
starts up and gets faster, and about eight seconds later that place stops
existing.

A minor rather than a patch because it arrives behind its own switch, with its
own settings group and its own console verb, which is what a section means here.

### Where it comes from, and what was actually worth taking

Reimplemented from **lllTango_lll's** Orbital command-block build. None of their
files ship — the pack's standing rule — and it turned out almost none of their
machinery was needed either, because the hard half of theirs is a problem a
script does not have.

Theirs aims by summoning an `xp_orb` at the player's eye, rotating it to face
where they look, then nesting `execute as @e[c=2]` **ten deep** — 2¹⁰ = 1024
runs in one tick — each stepping the orb `^^^0.1` forward with `checkForBlocks`,
so it stops dead at the first solid block. A hundred-block raycast built out of
redstone, where the refusal to teleport into a block *is* the collision test.
`getBlockFromViewDirection()` is that, in one call.

What they got right, and what is copied on purpose, is the **drama**: darkness
over everyone nearby and a heartbeat that accelerates. A steady beat is a timer;
a quickening one is a warning. Theirs runs 56, 50, 46, 36, 30, 26, 20 ticks
apart — same shape here, shortened, because thirteen seconds is a long time to
stand still. You hear it coming and you have time to run, which is the whole
feature. The explosion is just the end of it.

### The locks, and which of them actually lock

Four things are checked, when the chest is drawn and again when the rod is used:

1. the **troll section** is on
2. somebody typed **`toggle nuke`** in the console, in this world
3. **operator and the Dev tag**, both
4. no rank the holder has **denies `admin.troll`**

**The fourth is weaker than it looks and the code says so rather than implying
otherwise.** `has()` lets an operator through any node no rank has an opinion
about — deliberately, so a fresh world cannot lock out its own host — and this
gate already demands operator. So the node cannot *add* anybody; it can only
subtract, honouring an explicit `-admin.troll`. That is still worth having — it
is how a realm carves this out of one admin rank without touching the other
three — it is just not a fourth key, and a test says that out loud.

Disarming at the console makes **every rod already handed out inert**, which is
what a switch has to mean or it is decoration.

### Settings, under a new "Orbital strike" heading

- `nuke.radius` — 12 by default; the central blast. The ring around it is
  smaller. 12 flattens a house.
- `nuke.breaksBlocks` — **true**. False keeps the sound, the darkness and the
  damage and leaves the ground alone. On by default because it is behind the
  locks above and a nuke that leaves the ground flat is a joke rather than a
  weapon — but a realm that wants the fear without the hole should not have to
  choose between that and nothing.
- `nuke.range` — 160. Looking at the sky fires at maximum range rather than
  refusing; a strike that needed a roof in the way would be a strange weapon.

One rod, one strike, and it is taken **by slot** rather than by type — somebody
holding two is left holding one, where `clear <player> fishing_rod` would have
taken both.

### Permission switches are labelled, not spelled out

The rank editor showed the raw node on every switch — `cmd.kill`, `admin.tp`,
`warp.use`. Inside a group the prefix is the same word on every row, so
fifty-four of them reading `cmd.` down the left is harder to scan than `kill`,
`give`, `clear`.

Stripping the prefix blindly is a trap, and two real groups spring it. Every
node in **Player basics** *ends* in `.use`, so the prefix is the meaningful half
and dropping it would have left five switches all labelled "use". **Management**
holds both `ranks.manage` and `warp.manage`, which collapse onto each other.

So the shared word is dropped, whichever end it is on, and a group that shares
nothing keeps both halves:

| | | |
|---|---|---|
| every node shares a first segment | drop it | `cmd.kill` → **kill** |
| every node shares a last segment | drop it | `warp.use` → **warp** |
| the short forms are unique anyway | drop the first | `chat.spy` → **spy** |
| otherwise | keep both | `ranks.manage` → **ranks · manage** |

The last case applies to the whole group rather than per row, because a list
spelled two ways reads as a mistake. A test walks every shipped group and fails
if two switches would end up with the same words on them.

### Also

- **`tools/nbtread.py`** — a reader for `.mcstructure`, which is uncompressed
  little-endian NBT and not a zip, which is why nothing generic opens one.
- The test stub gained a real `runTimeout` that **queues rather than fires**, so
  a sequence spread over eight seconds can be tested as a sequence instead of
  collapsing into one tick, plus `createExplosion`, so what the strike does is
  checked rather than described.

## 2.1.25 — 2026-09-11

**A name can no longer repaint the line it sits in.**

`§` plus one character is Minecraft's formatting escape, and in *Bedrock* a
colour code does not clear the style codes — only `§r` does. So a nickname
carrying `§k` obfuscated everything printed after it, `§l` bolded the rest of
the line, and neither stopped at the end of the name. Every Admin+ message is a
coloured sentence with a name in the middle of it, so one nickname could
scramble the whole thing:

    [Admin+] §f§kSteve§a was muted for 10m by Alex
             ^^ from here on, everything is obfuscated

Anybody who can set a nickname could do it, which is anybody staff have given
`/nick` to — and it would read as Admin+ being broken rather than as somebody
having done it.

The fix splits by **audience**, not by caller:

- **What Admin+ says in its own sentences is now plain.** `displayName()`
  strips the codes, so all 116 places that print a name are fixed by one
  function rather than by remembering at each one. Moderation output should not
  be styled by the person being moderated anyway.
- **The templated lines keep their colour.** Chat, the nametag, join and leave
  run through `format.*` strings where an owner put the colours there on
  purpose, so a coloured nickname still renders — it just cannot escape, because
  `{NICKNAME}` now ends with `§r`. Only where a code was actually used: adding a
  reset to every plain gamertag would cancel the colour the template just set.
  `{NAME}`, the gamertag, is plain by definition.

The stored nickname is untouched either way, so nothing anybody set is rewritten
and turning a colour back on is just clearing and re-setting it.

**A nickname made only of formatting codes is now refused**, the same as a blank
one. It rendered as nothing at all — an invisible player in every list, chat
line and nametag, which is a hiding place rather than a name.

### One place decides what a `§` means

`chat.js` and `chatcommands.js` each carried their own private `stripCodes`,
byte-identical to the other and to the one this work added to `identity.js`, and
nothing knew about the others. A rule about `§` living in three files is three
rules, and the bug above was fixed in none of them. They now import the one
function, and a test walks the source tree and fails if a second definition ever
appears.

### Known, and deliberately left

A **ban or mute reason** can still carry codes into a broadcast. It is the same
class of bug, but only staff can write one, where anybody with `/nick` could set
a nickname — so it is a much smaller hole, and stripping colour out of text
staff typed on purpose is a different decision from stopping a name repainting a
sentence. Say the word and it goes the same way.

## 2.1.24 — 2026-09-11

**The Ender Eye takes a location.** A second entry below the player list: type
X, Y and Z and go there.

That completes the set, and each of the three reaches somewhere the other two
cannot. A name gets you to a person. Looking gets you to a place you can see. A
coordinate gets you to a place that is neither — the spot a member reported, a
height above a build, somewhere in the dark you have written down.

The three fields open holding **where you are standing**, so the format is shown
rather than explained and changing only the height is a one-character edit. They
read vanilla's own grammar: `~` is where you are, `~10` is ten further along, a
bare number is absolute. Anybody who has typed a `/tp` already knows it.

A field that cannot be read is **refused by name** — "Y is not a number" —
rather than quietly becoming 0. That is the whole reason the parsing is its own
function with its own tests: a typo'd height read as zero drops you into
bedrock, and it would look like the eye simply misbehaved. `Infinity` is
refused for the same reason, since it survives `Number()` and throws only when
the teleport runs.

X and Z past 30 million are refused too. That is the world border; a teleport
past it does nothing at all, and saying so beats pressing the button and
appearing not to have moved.

The eye's entries are in the order you reach for them: people first, then a
location, then where you are looking.

## 2.1.23 — 2026-09-11

**The Ender Eye picks a person.** `/port` no longer teleports — it hands you the
eye, and using the eye opens a list of who is online. Click a name, you are
there.

2.1.22 shipped the eye as look-and-blink, which solved half the problem. The
other half is that most of the time you want to reach a *player*, not a roof —
and reaching a player is exactly what no command here can do, because a
destination means a selector and the engine refuses to expand one at the
permission level these commands hold. A menu has nothing to expand. It also
suits who actually plays here: a list of names you recognise beats `@p` even
where `@p` works, and nobody has to be taught that `@p` exists.

Looking somewhere and jumping there is still in the eye — as the first entry
below the names, so everything it does is in one place instead of split across
two gestures nobody would find.

**It can no longer be thrown.** A vanilla ender eye that is merely *handled* is
still thrown: it flies off toward a stronghold and is gone, taking your teleport
with it. Using it is now cancelled outright, which is the only thing that stops
that. A cancelled use means the after-event never fires, so the eye moved to the
before-event entirely — and the cancel happens before the permission check, so
even an eye whose holder has lost `admin.tp` stays in the inventory rather than
flying away. An ender eye somebody crafted is untouched; only ours is caught,
by the per-world serial in its lore.

The list leaves out vanished players unless you are allowed to see vanish, the
same rule `/vanished` and the People screen follow — an eye that listed a hidden
moderator would give them away without their having done anything. Rank does not
filter it: going to somebody is not something you do *to* them. Each entry says
how many blocks away they are, or which dimension they are in.

`/port` says so rather than handing you a second one if you already have an eye.

### The command table: 55 vanilla passthroughs become 54

`tp` is gone. Bedrock ships `tp` and `teleport` as two names for the same
command, and this table carried both, splitting the overloads between them —
`/port` took coordinates, `/move` took an entity destination. Registering the
same command twice to buy one extra overload was always a thin trade, and it
cost the name `port`.

So `/move` now carries the whole grammar that is worth having:

    /move <target> <x y z> [yRot] [xRot] [checkForBlocks]

Coordinates are the form neither the eye nor the pack's own `/a:tp` can express,
which makes it the one worth keeping. The entity destination is the eye's job
now, and it does it better than the command did.

The game still owns `/tp` — dropping the passthrough does not free the name — so
it moves onto the explicit owned list rather than being inferred from the table.

### Smaller

- A test now checks every command count written in a source comment against the
  actual table. Three files said "56" for the whole life of a 55-row table, and
  when `tp` was dropped the stale number was read back as if it were true and
  the correction landed one short. A wrong comment is worse than no comment,
  because it gets quoted.
- The test stub gained a real `itemUse`, before and after, with the engine's own
  rule that a cancelled before-event suppresses the after-event. The throw-cancel
  is tested by firing a use and reading the flag, not by looking for the word
  `cancel` in the source.

## 2.1.22 — 2026-09-11

**The Ender Eye.** A new admin item in `/items`: look somewhere, use it, be
there.

It exists because of what the selector work turned up. Every other way to
teleport needs a TARGET, and a target means a selector — and a custom command's
selector parameter is expanded by the engine at a permission level these
commands cannot have, so `@p` is refused before any of this pack's code runs.
**An item has no arguments to refuse.** You point at a roof and you are on it.

That suits who actually plays here better than the command ever did. Nobody has
to know `@p` exists, or that it would not have worked.

It lands on the UPPER face of whatever block the ray strikes, which is the one
place guaranteed not to be inside something — look at a wall and you are on the
wall, not embedded in it. Liquids and passable blocks are skipped, so looking
across water puts you on the far bank rather than dropping you in, and a ray
through tall grass does not stop at the grass. Your rotation is kept, because
you are already facing the thing you wanted to reach.

Range is `items.eyeRange` in Settings, 160 blocks by default; beyond it the eye
says nothing is in range rather than dropping you somewhere arbitrary. It needs
`admin.tp`, checked when you USE it and not only when you took it, so an item
that outlives its holder's permission goes inert rather than becoming a way
round the ranks.

The chest row now reads `[Hammer] [Teleport] [Eye] [Knockback]`, evenly spread,
because these are picked by eye rather than by name.

## 2.1.21 — 2026-09-11

**Selectors are resolved by the mod, not by the command parser.** This is the
answer to the whole hunt, and the user got there first: *"how can we forget it's
a mod? this isn't some command block thing."*

The decisive evidence was one detail — the error was **bare**. No `[Admin+]`
prefix:

    <insufficient permissions for selector expansion>

Every message this pack prints is prefixed. An unprefixed one means the failure
happened **before the handler ran**. A parameter registered as `EntitySelector`
or `PlayerSelector` is expanded BY THE ENGINE at the command's declared
permission level — `Any`, because the entire point is handing power to people
who do not hold operator — and every `@` form is refused there.
`/slay @e[family=monster]`, `/gift @p iron_leggings` and `/ench @p` all died
that way, while `/exp 100 Steve` worked, because a literal name is not a
selector and needs no expansion.

Which means everything built on the day before — `@a` versus `@e`, running per
entity with `@s`, the direct script-API routes — was correct and *unreachable*.
The handler never started.

So the selector comes in as text and `core/selector.js` resolves it through
`dimension.getEntities()`, the script API's own query. No parser, no permission,
nothing to refuse. `@e[family=monster,r=20,c=5]` becomes
`{ families: ["monster"], maxDistance: 20, closest: 5, location: … }`. Supported:
`@s @p @r @a @e` with `type` `family` `tag` `name` `r` `rm` `c` `m` `l` `lm`
`x y z` `dx dy dz`, and `!` to negate any of them.

**A filter that cannot be honoured is refused, never ignored.** `scores=` has no
equivalent, so `/slay @e[scores={kills=1..}]` reports that rather than quietly
dropping the filter — the difference between killing the mobs beside you and
killing every mob loaded.

**The cost, and it is the same one as 2.1.13:** the game no longer offers
`@a @e @p @r @s` as you type. It has to go, because the alternative is a picker
that suggests five selectors and refuses all five, which is worse than one that
suggests none. The vocabulary now rides in the description of every command that
takes a selector, which is the only surface left that can carry it. Locations
still suggest `~`, items and blocks still complete, enums still offer their
words — 165 parameters keep their real type; only the 36 selectors changed.

## 2.1.20 — 2026-09-11

**Two enums were being registered with Bedrock and offered to nobody.** Found by
asking a simple question — "did we have a `/time`?" — and checking rather than
answering from memory.

`riderule` went dead in 2.1.19 when `/mount`'s optional pair was corrected to
the ones vanilla actually takes. `timeset` never worked at all: `/time set`
accepts a NUMBER or a word, one parameter cannot be both, so the value is a
String and a day/noon/sunset vocabulary could only ever be registered and never
reached.

Both are gone, with a note where they sat saying why. This is the same rule the
rest of the pack follows — *a node exists only if the code checks it* — and
`tests/vanillacmds.test.js` now fails if an enum is defined without a parameter
naming it, so it cannot happen again quietly.

## 2.1.19 — 2026-09-10

**All 55 vanilla commands have now been read against Microsoft's reference.**
`python tools/commands.py` says 55 of 55; it said 4 this morning. Not one row is
guesswork any more.

The hit rate is the part worth knowing: **sixteen of the fifty-five were wrong**,
and nine of those could never have worked at all.

**Could not have worked — the command text they built was invalid:**

- **`/exp`** demanded a mandatory `levels|points` unit. That is *Java's*
  grammar; Bedrock is `/xp <amount> [player]`.
- **`/port`** declared `facing` as a position when it is a literal keyword.
- **`/sum`** had `nameTag` in position three, where vanilla expects `yRot`, so
  `/sum zombie ~ ~ ~ Bob` handed a name to a rotation. `spawnEvent` was
  unreachable, so no baby zombies and no charged creepers.
- **`/spread`** declared x and z as a single three-value Location. Every
  argument after it landed one place along. `maxHeight` was missing, and the
  target was entity-typed when the command wants a player.
- **`/input`** had no `set` verb at all — `inputpermission @a[…] camera enabled`
  is not a command. Nine of its eleven permissions were also missing, which is
  most of what makes it useful: you could not freeze someone's jump or their
  sneak, only camera and movement.
- **`/shake`** had no `add` verb.
- **`/controls`** had no `set` verb.
- **`/trigger`** was missing the literal `entity` that `/event` requires.
- **`/mount`** had the wrong pair of optional enums, in the wrong order, and
  `teleportRules` did not exist in the table at all.

**Vocabularies that were short**, which shows up as the game refusing a value it
actually accepts: `/eff` was seven effects light (the whole 1.21 trial-chamber
batch), `/ench` two (`breach`, `lunge`), `/diff` was missing `p e n h`, `/sky`
was missing `query`, `/gmode` was missing `s c a d`, and `/dmg` carried a
`suicide` cause that does not exist while missing `mace_smash`. `/overlay`
listed a `vehicle_health` element that is not one.

**Vocabularies that existed but were never offered.** `/rule` took a bare String
for the rule name — 38 names, none of them completing, and nobody remembers
whether it is `dodaylightcycle` or `doDaylightCycle`. Same for the verbs on
`/struct`, `/ticking`, `/mist`, `/dialog`, `/feature`, `/drops`, `/score`,
`/cam`, and the repeat mode on `/mus`.

**Four are as good as they can be, and that is now written down rather than
left looking like laziness.** `/cam` has 35 overloads built from keyword
literals in mid-line; `/drops` has 20; `/score` has 11 branches and one of them
takes a bare `+=` as an argument. A parameter list cannot describe a grammar
made of keywords, so those take a typed verb and loose words after it — a
decision, with the reason in the row.

**Also fixed:** `/find` was missing `useNewChunksOnly`, `/checkblock` its
optional block states, `/rawtitle` the two extra slots its `times` form needs,
and `/loot`, `/structure`, `/tickingarea` and `/place` all had a bare String
where a real enum existed.

## 2.1.18 — 2026-09-10

**An entity argument is run ON each entity with `@s`, not handed to the
dimension.** `/slay @e[family=monster]` was refused with *insufficient
permissions for selector expansion*, and with that the picture from a live world
finally resolves:

    /exp 100                    worked    no selector in the rebuilt line
    execute at @a[tag=…,c=1]    worked    that wrapper is in every command
    kill @e[tag=…]              refused
    /slay @e[family=monster]    refused

`dimension.runCommand` can expand **`@a`** and cannot expand **`@e`**. No
amount of care writing the line gets round that, because the problem is the
asking.

So it stops asking. The engine has already resolved the argument by the time
this code runs, so the slot becomes `@s` and the command runs once on each
entity through `Entity.runCommand`. `@s` names the executor and expands
nothing — there is no broad selector left for anything to refuse.

One dead mob in a list of forty is not a reason to abandon the other
thirty-nine, so failures are counted rather than thrown, and the reply now says
how many were actually affected: *Ran /kill — 12 affected.*

**The limit, stated rather than discovered:** only the FIRST entity argument can
be `@s`, because there is one executor. The three commands taking two —
`/move`, `/mount`, `/dialog` — still hand the second to the dimension and remain
subject to the same restriction.

## 2.1.17 — 2026-09-10

**One player is written as a NAME, not a selector at all.** This is the fix that
matters, and a live world handed us the clue: `/exp 100` worked, `/exp 100
<name>` did not. The only difference between them is that the second puts a
selector in the rebuilt line — so it is *expansion* that gets refused, not the
command, not the route, not the permission level.

The engine has already resolved the argument by the time this code runs, so for
a single player there is nothing to gain by handing a selector back. A name is
not a selector; the parser never expands it, and it reaches exactly the same
person. `/exp 100 Steve` now becomes `xp 100 "Steve"`. Quoted, because a
gamertag can contain spaces.

Several players still need a selector, and entities always do — which is where
the rest of this applies.

**A player argument gets `@a`, an entity argument gets `@e`.** Found in the same
world: `/gift FireliteZGaming chainmail_boots` came back with

    Error occurred with parsing command params: Selector must be player-type

Resolved selectors are handed back to the game as a tag, and the rebuilt line
always used `@e[tag=…]` — every entity. But vanilla checks a selector's TYPE
**syntactically**, not what it happens to resolve to, so a player-typed argument
handed `@e` is refused outright even when every tagged entity is a player. The
parameter table has always known which is which; the code just was not asking.
**Twenty-one player parameters were all emitting `@e`**, which is exactly why
some of these worked and some did not.

`@e` is also the most permission-restricted selector the game has, so this is
the likely cause of `insufficient permissions for selector expansion` on
commands that take a player — `/ench` among them.

**The pack no longer claims success it did not have.** A command the game
REFUSES does not throw: it returns `successCount: 0` and writes its own
complaint into chat. So `runAsServer` printed a cheerful green *"Ran /enchant
…"* directly above the game's red *"insufficient permissions for selector
expansion"*, with nothing to say which of the two was telling the truth.

Zero is not always failure — `/slay @e[type=cow]` with no cows nearby
legitimately affects nobody — so it is now reported as what it is, the command
ran and changed nothing, and the game's own message is pointed at rather than
contradicted.

**`tools/deploy.py` now refuses to deploy changed content under a version that
is already installed.** CLAUDE.md has said "bump before deploying" from the
start, and it was broken anyway: 2.1.15 went out, four more changes were made on
top, and all of them deployed still stamped 2.1.15. The pack list is the only
place the version is visible in game, so one number meaning two builds makes it
a liar — and the symptom is reloading the world, seeing the same number, and
reasonably concluding nothing deployed.

A rule in a document did not stop that. A tool that refuses does, which is the
same shape as `release.py` refusing a build the engine has never run. It stores
a fingerprint of everything that ships in `.deployed.json`; re-deploying the
same build is still fine, changing one byte without bumping is not.

## 2.1.16 — 2026-09-10

**The selector picker is back.** Typing `/slay ` offers `@a @e @p @r @s` and
every filter again, the way vanilla does, and a Location argument suggests `~`
or the coordinates of the block you are looking at.

2.1.13 had downgraded every selector parameter to a plain String to dodge
"insufficient permissions for selector expansion", and that cure was worse than
the disease: it turned the argument into a blank text box. A blank text box is
no use at all to somebody who does not already know selector syntax — which is
most of the audience for a command set whose entire purpose is handing power to
people who are not operators. It was a real cost and it should have been a
decision, not a comment.

`/gm` has always used a real `PlayerSelector` and has always worked, which was
sitting there the whole time as evidence the blanket downgrade was unnecessary.
`render()` now handles both shapes, so if the refusal ever comes back for a
non-operator the way back is one line, written out in the file.

**Two selectors in one command no longer collide.** Found by a second pass
before this shipped, not after. Every selector in a line was sharing one tag,
so `/move <cow> <steve>` came out as

    teleport @e[tag=T] @e[tag=T]

— both sides resolving to the same set, teleporting everything to itself. Hits
`/move`, `/mount` and `/dialog`. Each selector parameter now gets its own tag,
and the tag travels with the entity into cleanup so the right one comes off.

**Vanish no longer leaks upward either.** It announces itself rather than going
through the audit system, which meant it also skipped the rank rule 2.1.15 added
everywhere else — a moderator was watching an admin disappear, which rather
defeats the point of disappearing. `/vanished` was the same leak by another
door: it listed everyone hidden with no rank filter at all, so anyone who could
not be told could simply look it up. Both use the same predicate as the audit
announcer now. It also lists LIVE players rather than stored names, because
somebody who logged off while vanished is not vanished, they are offline.

### Eleven more commands read against Microsoft's reference

`python tools/commands.py` prints the table with the verified column. **15 of 55
now**, up from 4. Four were genuinely broken:

- **`/exp` could never have worked.** It demanded a mandatory `levels|points`
  unit, which is *Java's* grammar — Bedrock is `/xp <amount> [player]`. So
  `/exp 30 levels @s` emitted `xp 30 levels @s` and was rejected every time.
- **`/sum` had `nameTag` in position three, where vanilla expects `yRot`**, so
  `/sum zombie ~ ~ ~ Bob` handed a name to a rotation. `spawnEvent` was
  unreachable entirely — no baby zombies, no charged creepers.
- **`/eff` was seven effects short**: the whole 1.21 batch, six of them from
  trial chambers.
- **`/ench` was missing `breach` and `lunge`**, the mace enchantments.

Two more had the right shape and an incomplete vocabulary: **`/sky query`** and
**`/diff p`** are both things vanilla accepts and this pack was refusing.

Correct as they stood, now confirmed rather than assumed: `/slay`, `/gift`,
`/wipe`, `/region`, `/block`.

## 2.1.15 — 2026-09-10

**Staff notices no longer leak upward: you cannot watch your seniors work.**

Reported from a live world — a moderator could see an operator opening a
player's inventory and ender chest. The audience rule had only ever checked one
thing, that the viewer outranked the **target**, and never looked at who was
**acting**. A moderator does outrank an ordinary player, so an operator's every
move on that player was announced straight to them.

It is now two rank lines: above the target, **and** not below the actor.

They are deliberately different strengths. *Acting* on somebody requires rank
strictly above them, so two peers cannot punish each other. *Seeing* an action
only requires being level, because peers reviewing each other's moderation is
the entire point of having an audit trail — two moderators still see each
other's kicks.

**The honest consequence, stated rather than discovered later:** the top of the
ladder now answers to nobody. An owner acting on a moderator is announced to no
one at all, because every remaining candidate is below them. The action is
still written to the log — this rule governs the chat line, not the record, and
the log has always stored the real gamertag.

**A mute now carries a tag, `ap:muted`, so the state is visible from inside the
game.**

The record in storage is still what blocks chat — it holds the reason and the
expiry, and a tag holds neither. The tag exists because storage is *invisible*:
when somebody said "I am still muted" and the panel said they were not, there
was no way to tell who was wrong without reading a dynamic property nobody can
read in game. `/tag <player> list` answers it now.

**Either half is enough to act on.** `/unmute` clears the record *and* the tag,
whichever is present, so a mute that has come apart can always be lifted by the
ordinary command instead of the player being stuck while staff work out which
half is lying. `syncMuteTag` also runs from the chat gate — the exact place a
stuck mute surfaces, because somebody tries to talk and cannot — and puts the
two back in step, writing only when they actually disagree. The common drift is
a *timed* mute running out: a record carries an expiry and a tag cannot, so the
tag outlives it.

**And the commands say what happened.** `/mute` on somebody already muted
reports "Already muted" rather than silently re-applying, which would have reset
a running timer without a word. `/unmute` on somebody who is not muted reports
"Not muted" — and says it every time now, not only when nothing else in the
selector succeeded, because swallowing it whenever some *other* player got
unmuted is how a real mute hides behind a successful one. A leftover tag with no
record reports itself distinctly: "cleared a leftover mute tag — they were not
actually muted."

**This is also the likely cause of the reported symptom.** The panel's button
chose its label from `isMuted()` alone, so a player carrying a stuck tag was
offered **Mute** rather than Unmute — and somebody trying to free themselves
muted themselves instead, with the button still reading Mute afterwards. Both
the label and what the button does now consider the tag.

**Unmuting is no longer rank-gated, and a mass mute is survivable again.**

`/mute @a` silences every peer — and because lifting a mute ALSO required
`canActOn`, none of them could unmute each other. A moderator could not free
another moderator, so the only way out of a room-wide mute was the one person
who cast it. Reported from a live world.

Muting stays ranked, because it is punitive and a junior must not be able to
silence a senior. **Unmuting is restorative and the risk runs the other way:**
the worst case without a rank check is that somebody speaks who should not,
which any staff member can undo in one command. The worst case with it is a
room full of staff who cannot talk and cannot help each other. `admin.mute` is
still required, so this is open to everyone already trusted to mute — nobody
else. The panel makes the same split: the Mute button still needs rank over the
target, the Unmute button appears whenever they are actually muted.

**`{NAME}` is the gamertag. `{NICKNAME}` is what they call themselves.**

Before this, every one of the nine places that fills a name token filled
`{NAME}` with `displayName()` — the nickname when one was set. There was no
token at all for the real account name, which is the name you ban under and the
one the audit log stores, so a format string simply could not ask for it.

Both are now always offered and the template chooses. `{NICKNAME}` falls back to
the gamertag rather than rendering empty, because these strings are edited by
hand and a token that silently disappears leaves a chat line reading
"  joined the game" with nobody in it.

**Nothing looks different.** The shipped formats were switched to `{NICKNAME}`
in the same change, so a nicknamed player still joins, chats and emotes under
the name everyone watched them wear. What changed is that `{NAME}` now means
something, and the Settings help text says which is which.

One helper — `nameTokens()` in `core/identity.js` — fills both everywhere, so
the nine sites cannot drift apart the way they did to get here.

**The `z` prefix is gone. `/a:zfill` is now `/a:fill`.**

The prefix existed for one reason: the in-game command list is sorted
alphabetically, and a pack gets exactly one namespace, so "z" was the only
thing that would push all 56 vanilla passthroughs below the pack's own, whose
names run from admin to warps. That is a real convenience, and it has been
traded away. It was not worth a leading letter of noise on every single name —
`/a:zfill` reads as a typo — and the standing decision in CLAUDE.md was already
"bare command names". The prefix was the thing out of step.

Checked before doing it: of the 56 vanilla names, exactly **one** actually
collided with a command this pack already owns, and that is `tp`.

**All 56 got a new name, and none of them may be a name the game owns.** That
second part is the whole point, and the first attempt at this got it wrong by
leaving 27 commands on their vanilla name on the grounds that `kill` and `fill`
were already short enough. The pack's own verifier had the answer written down:

> a custom command registers namespaced, and the bare form only reaches the
> player if nothing else claims it

So `/kill` never reaches `/a:kill`. It reaches the **game's** kill, and this
pack's version stays stranded behind the full `/a:kill`, colon and all. That is
slower to type, and worse than slow — the people this entire command set exists
for hold a rank and **no operator**, and vanilla's kill refuses them. A
colliding name does not merely cost them keystrokes; it puts the command out of
reach by the short path entirely.

`tests/vanillacmds.test.js` now fails the suite if any codename appears in
`GAME_OWNED`, so this cannot come back.

**The naming rule.** A name is shortened only where shortening leaves something
a person can still read at a glance. `/gm` works as an abbreviation because
everybody already types it in Minecraft; `/fl` would not, because nobody does.

- Long names took the shortening people already say out loud — `camera` →
  **`cam`**, `difficulty` → **`diff`**, `damage` → **`dmg`**, `effect` →
  **`eff`**, `enchant` → **`ench`**, `structure` → **`struct`**,
  `playanimation` → **`anim`**, `inputpermission` → **`input`**,
  `controlscheme` → **`controls`**, `spreadplayers` → **`spread`**,
  `tickingarea` → **`ticking`**, `dialogue` → **`dialog`**.
- Names that could not shrink without turning into initials got a real WORD,
  taken from what the command actually does — `testfor` → **`count`** (it
  counts entities; the help text says so), `camerashake` → **`shake`**,
  `setblock` → **`block`**, `replaceitem` → **`slot`** (it writes an item into
  a slot), `toggledownfall` → **`rain`**, `gamerule` → **`rule`**, `playsound`
  → **`sound`**, `stopsound` → **`soundoff`**, `scoreboard` → **`score`**,
  `testforblock` → **`checkblock`**, `testforblocks` → **`checkarea`**,
  `spawnpoint` → **`setspawn`**, `clearspawnpoint` → **`unspawn`**,
  `setworldspawn` → **`worldspawn`**, `kill` → **`slay`**, `give` →
  **`gift`**, `clear` → **`wipe`**, `fill` → **`region`**, `clone` →
  **`copy`**, `locate` → **`find`**, `loot` → **`drops`**, `time` →
  **`clock`**, `weather` → **`sky`**, `tag` → **`label`**, `ride` →
  **`mount`**, `event` → **`trigger`**, `recipe` → **`unlock`**, `place` →
  **`feature`**, `fog` → **`mist`**, `daylock` → **`lockday`**, `mobevent` →
  **`mobs`**, `say` → **`announce`**, `tellraw` → **`rawtell`**, `title` →
  **`showtitle`**, `titleraw` → **`rawtitle`**, `hud` → **`overlay`**,
  `particle` → **`fx`**.
- And where a plain shortening was enough, it was used — `music` → **`mus`**,
  `xp` → **`exp`**.

Teleport was the awkward one. Bedrock ships `tp` and `teleport` as the same
command under two names and the table carries both, so both need one. Splitting
them into a `/bring` and a `/goto` was considered and dropped: those read
beautifully for a player target and cannot express `~ ~10 ~` at all, which is
most of what teleport is for. So they keep vanilla's own shape, one short and
one long — **`port`** and **`move`**, the latter chosen because it reads as a
sentence with any destination: `/move @p ~ ~10 ~`, `/move @s @e[c=1]`.

`gamemode` is **`gmode`**, because it would otherwise sit next to this pack's
own `/a:gm` — which does the same job through the script API and is the one to
reach for — with the two reading as the same command with a typo between them.

**`say` is gone entirely, so there are 55 passthroughs now, not 56.**
`/broadcast` is the same act done better: it picks an audience (everyone, or one
chat channel), it writes an audit record, and it tells you how many people it
reached. Keeping a `say` beside it would have been two ways to do one thing with
the worse one unlogged — and "never punish or announce without a record" is why
the log exists. Removed from the parameter table, from the op-command allowlist,
and from the codename map together, so nothing is left registering a command the
settings screen cannot switch on.

Where a registration is not called what the vanilla command is called, the
description now says so — `/a:count` describes itself as `(vanilla /testfor)`,
so nobody has to read the source to find out.

**Permissions are untouched.** `commandNode()` builds `cmd.<vanilla name>` from
the command text at run time, so a rank holding `cmd.fill` never knew or cared
what the registration was called. This rename is cosmetic all the way down,
which is why it was safe to do in one pass.

**This renames commands that shipped.** The z-prefixed names went out in 2.0.4
and are in the tagged v2.0.5, so anyone already typing `/a:zkill` will find it
gone. That is five days of exposure and the names were never advertised
anywhere; keeping them alive as hidden aliases would have meant 167
registrations, a count Bedrock has never been tested at here, to preserve
muscle memory that has barely had time to form.

**A test that had been agreeing with itself now actually checks.** The old
block built its expectation with `COMMANDS.map(c => \`z${c.name}\`)` — it wrote
down the naming rule and then confirmed its own arithmetic, so when the prefix
was removed every assertion still passed while testing nothing. It now calls
the real `codenameFor` and pins what matters: no two commands register the same
name, none collides with one the pack already owns, and none is a name the game
owns.

**`tools/verify.py` was blind to all 56 for one build, and is not now.** It
finds commands by matching `name: "literal"`, and the passthroughs register in
a loop as `name: registered` — a variable. So the moment the prefix came out,
the verifier stopped seeing them: it reported "53 commands" while 56 more went
unchecked for duplicates and unchecked against the eight-parameter limit, and
said nothing was wrong. It now reads them out of the table and resolves them
through the same `CODENAME` map the pack registers with, and refuses to
continue if it does not find exactly 56.

---

## 2.1.14 — 2026-09-07

**Ranks stack. The only thing a grant takes away is Member.**

A rank is something a player HOLDS, not a slot they occupy. Granting Admin to
somebody who is also a Builder now leaves them both — the grant adds, it does
not evict. Admin simply goes in front, because staff ranks take the nametag.

The one rank any grant replaces is the **default** one, Member. That is what
everybody has for want of anything else, so holding it beside a real rank means
nothing, and every ladder's ranks inherit it anyway.

**It goes whatever the new rank weighs.** This is the part that was wrong: the
old rule dropped ranks *weaker* than the one being granted, and a newly created
rank lands at the BOTTOM of the ladder — below Member. So Member outweighed it
and survived, and every fresh rank left the player sitting as
Member-and-that-rank. A rank below Member on the ladder now replaces Member just
as a rank above it does.

**"Replaces lower ranks when granted" is gone** from both the create and the
basics screen. Ranks always stack now, so the switch had nothing left to
control, and a switch that does nothing is worse than no switch.

A rank created from the panel now **inherits the default rank**, so replacing
Member cannot quietly cost somebody the basics everybody starts with. Ranks in
the shipped presets already did this.

Nothing needs re-applying, and nobody loses a rank they hold.

---

## 2.1.13 — 2026-09-07

**Two bugs that stopped 2.1.12 working at all. Both found in a playtest.**

**`limit=1` is Java.** Bedrock counts with `c=1`, and it does not fail quietly —
the selector 2.1.12 built to name you came back as
`Syntax error: Unexpected "limit"` on every single command. `/zfill`, `/zkill`,
all of them. It is `@a[tag=…,c=1]` now.

**Selectors are taken as text, not resolved by the engine.** `/a:zkill @p` was
refused with *insufficient permissions for selector expansion* before any of
this pack's code ran, because the game expands a custom command's selector
argument at the **caller's** permission level — and a caller with a rank and no
op is precisely who `/a:z*` exists for. The selector is now passed straight
through and the dimension expands it when the command runs, at operator level,
which is the same mechanism everything else here already uses.

The cost, said plainly: the game's selector auto-completion is gone for those
arguments, and the set resolves when the command runs rather than when it was
typed. A selector carrying spaces has to be quoted — `"@e[type=cow, r=5]"` — and
the quotes come back off before it runs. Item names, block names, enums and
coordinates all still complete as they did.

---

## 2.1.12 — 2026-09-07

**Commands run as you now, properly. Nothing defaults to the server any more.**

2.1.11 fixed the permission half of this: `execute as` was replacing the
executor with the player, so the command ran at *their* level and being handed
to the dimension bought nothing. It became `execute at`, which keeps the server
as the executor.

That left a second half, and it is the one that broke the commands people
actually type. `execute as` did not only decide what `@s` meant — it decided
what a **left-out target** meant. `/gamemode creative` names nobody, so there is
no `@s` for the rewrite to catch; it just quietly meant "the executor", which is
now the server.

Every target is written in explicitly before the command runs. These all mean
you again:

| you type | it runs |
|---|---|
| `/gamemode creative` | on you |
| `/kill` | on you, not on everything |
| `/clear` | your inventory |
| `/spawnpoint`, `/spawnpoint 10 64 30` | yours |
| `/clearspawnpoint` | yours |
| `/xp 30`, `/xp 30 levels` | to you |
| `/playsound note.harp` | to you |
| `/tp 10 64 30`, `/tp ~ ~10 ~`, `/tp Steve` | moves **you** |

and `/tp Steve Alex` still moves Steve, because naming two people has always
meant that. `~ ~ ~` is still where you are standing.

It is a curated list, and deliberately so. A command whose target is required
has nothing to default to and is never touched — `/give`, `/effect`, `/enchant`,
`/tag` and the rest go through exactly as typed. Where a command could honestly
be read either way it is left alone and the game answers, because guessing wrong
would not fail, it would silently act on somebody else.

Arguments are counted the way the game counts them, so a selector carrying
spaces — `@e[type=cow, r=5]` — is one argument and not three, and a second
target is never written into a command that already had one.

Applies everywhere commands run: `/cmd`, all of `/a:z*`, and the creator
console.

---

## 2.1.11 — 2026-09-07

**"Insufficient permission" is fixed. It was one word in one line.**

2.1.10 collapsed three permission gates into one, and `/a:tp` still answered
*insufficient permission* for anybody without operator. The gates were never the
problem.

Every vanilla command this pack runs is handed to the DIMENSION, because a
command run from a dimension executes at operator level whatever the person who
asked for it holds. That is the whole mechanism. But it was wrapped in

    execute as "<player>" at @s run <command>

and `execute as` **replaces the executor with that player** — so the inner
command was dispatched at *their* permission level, and handing it to the
dimension bought exactly nothing. It only ever worked for people who already had
op, which is why it looked like a ranks bug and was not one.

It is now

    execute at <that player> run <command>

`at` moves position, rotation and dimension only; the executor stays the server.
`~ ~ ~` still means where you are standing.

`@s` no longer means you under `at` — it would mean the server — so it is
rewritten to a selector naming exactly you. A temporary tag, not your name, so
two players with the same name cannot both be hit; `@s[r=5]` keeps its own
arguments, merged rather than trailing; the tag is removed the moment the
command returns.

Fixes `/a:tp` and the rest of `/a:z*`, `/cmd`, and the creator console for
everybody whose rank was supposed to grant them.

---

## 2.1.10 — 2026-09-06

**One gate for vanilla commands, and they are on by default.**

`/a:tp` could be refused by three separate checks: the world whitelist, an
`admin.commands` node absent from every shipped ladder, and the per-command
node. Three answers to one question, and "insufficient permission" never said
which had refused. Two are gone.

What is left is one per-rank switch, and it is **allow by default** — the
question is no longer "were you granted this" but "did somebody take it away".
Switch a command off for a rank in **Ranks ▸ the rank ▸ Permissions ▸
Operator**; wildcards and inheritance work as they do everywhere else.

Nothing needs turning on, and no ladder needs re-applying.

**`op` and `deop` can never be run this way**, along with the wrappers that
carry anything behind them (`execute`, `function`, `scriptevent`, `schedule`),
`kick`, and the dedicated-server admin commands. That list is not a setting,
because a setting that can grant `op` is `op`.

## 2.1.9 — 2026-09-06

**A chat log — /admin ▸ Logs ▸ Chat.**

The action log says who did what TO somebody. This says what was actually said,
which is the other half of most moderation calls: an argument gets reported
twenty minutes late, and without it the only honest answer is "I wasn't there."

Recent, a search over words or names, and — on any player in Logs ▸ Players —
a third view beside *Received* and *Did*: **Said**.

**Private messages are never in here.** That is a boundary, not an oversight.
This hangs off the channel funnel that public chat uses; `/pm` and private chat
send straight to the players involved and never pass through it, so they cannot
be recorded by accident. Players can switch those off in their own settings, and
a log that kept them anyway would make that preference a lie. `/sudo` **is**
recorded, because it goes through the same funnel — a line somebody was *made*
to say is the one most worth having a record of.

**Its own table and its own cap** (`logs.chatCap`, 200 lines). Chat outruns
staff actions by orders of magnitude, so sharing the audit log's ring buffer
would have pushed every ban and mute out of Recent within minutes — chat would
have destroyed the record it is meant to support.

It stores what was typed, not the decorated line: no colour codes, no rank
prefix. `logs.chat` switches the whole thing off.

## 2.1.8 — 2026-09-06

**A permission per vanilla command — Ranks ▸ the rank ▸ Permissions ▸ Operator.**

Fifty-six new nodes, one per command, so a rank can hold `/a:zkill` and be
refused `/a:zgamemode`. That matters most where a vanilla command **duplicates
something this pack already does better**: `/gm` makes `cmd.gamemode` redundant,
and the pack's own `/tp` outranks `cmd.teleport`.

**Two layers, and both have to agree.** `commands.allowed` is the world asking
*does this command exist here at all*; the `cmd.<name>` node is the ladder
asking *who may use it*. A node can never widen the whitelist — turning one on
for a command the world has switched off still runs nothing.

**They are ordinary nodes**, which is the whole point of making them nodes
rather than a second list: `cmd.*` grants the set, a rank **inherits** them from
the rank below, and `-cmd.gamemode` carves a hole in an inherited wildcard.
Nothing about them is special-cased, so everything you already know about
permissions applies.

The Operator group is **paged, fourteen at a time**. Fifty-six switches in one
form is the shape that has now bitten this pack twice, and on *this* screen a
short response would quietly strip permissions from a rank rather than merely
lose a setting.

The rule that every declared node must actually be checked still holds. These
are checked dynamically, so no literal `"cmd.kill"` exists for it to find — so
the test now pins the single line in `execute.js` that enforces them instead.
Delete that line and the suite fails.

## 2.1.7 — 2026-09-06

**`/ec` and `/enderchest` are one screen now — invsee, for ender chests.**

Open it and you get the chest grid: their ender chest on top, their inventory
below. Tap a stack to lift it, tap anywhere to set it down, swapping with
whatever was there. On somebody else's, a tap takes the item off them — looking
needs `admin.invsee`, taking needs to outrank them, and both are logged.

**Both attempts at real dragging are gone.** A container cannot be opened from
script, so one has to exist somewhere you can touch — and every arrangement of
that was worse than the grid:

- the **entity marker** needed a tap and could not be aimed past;
- **riding** one took the player's input away instead of giving them the chest;
- the **real ender chest block** matched the vanilla screen exactly and then left
  ender chests lying around, which is not a trade worth making.

The setting that chose between them is gone too, rather than left switching
nothing.

**The break row is empty again.** The held stack and the drag button were drawn
into it, which rendered as items floating in what is meant to read as a gap. The
stack you are carrying is named in the title instead.

**Ships OFF.** `feature.enderchest` is `false` — a world that wants it turns it
on, and nobody inherits it in an update.

## 2.1.6 — 2026-09-06

**The ender chest's hotbar row was bound to nothing.**

Caught in the content log rather than by eye, which is the only place it showed:
nine `Unknown property [collection_index]` errors, one per cell.

The hotbar had been lifted out of the grid and placed cell by cell, so the gap
above it could be six pixels — the thickness of the panel's own edge, the way the
game separates it — rather than a whole 18px row. **`collection_index` does not
exist in this JSON-UI version.** Those nine cells bound to no data at all, and
nothing about that is visible from inside the game; the row simply draws empty.

Nothing else can address a collection by index, and a grid always starts at zero
with uniform rows. So a break can be a whole row or nothing, at any price. The
one under the chest earns its row. The one above the hotbar does not, so the
hotbar now sits directly under the pack, and every cell comes from the grid
again. A test pins that no cell is ever placed outside it.

## 2.1.5 — 2026-09-06

**Permissions showed as off for things a rank plainly had.**

Reported from a world, and real: the rank editor read a rank's own `perms` list
literally, so anything reaching that rank by **inheritance** or through a
**wildcard** rendered as off. An Admin inherits most of Mod and holds `chat.*`,
so row after row read off while the holder obviously had the thing.

The switch still means "what this rank states itself", because that is what it
writes — flipping it on writes the node, flipping it off does not write a
denial. What is new is the line beneath it: **"has it already, inherited"**, or
**"denied further up the ladder"**. The control answers one question and the
note answers the other, instead of one control appearing to answer both and
getting it wrong.

It resolves through the same path `has()` uses rather than a second copy of the
inheritance rules, because a second copy drifts and the screen starts lying
again somewhere nobody looks.

## 2.1.4 — 2026-09-06

**Two screens that quietly contained other screens.**

**Settings had eight doors, and one of them was all the others.** Automod,
Configuration, Teleport tuning and Op commands each edit settings that **All
values** also edited — two routes to the same value, looking nothing alike, with
the catch-all being the sixty-field form that had just been corrupting toggles.

All values is now **one group at a time**: a list of the twenty groups, each
opening its own small screen. The largest is fourteen fields. Editing one group
can no longer touch another, and the form that made a short response dangerous
does not exist any more — which removes the bug class rather than the symptom
2.1.3 patched.

**"Permission bundles" and "Permissions" looked like the same thing, and one of
them was lying.** Permissions are the real switches — every one is a node the
code checks. Bundles were never stored; they only ever wrote permissions. Two
screens of identical toggles, and nothing said which was the state and which the
shortcut.

They were also **quietly destructive**. Every node in *Moderation — light* sits
inside *Moderation — full*, and a bundle showed as ON once you held all of it —
so ticking the full one lit the light one too, untouched, and unticking that
stripped eight permissions back out of the bundle you actually wanted. Same trap
across the three chat bundles, which all contain `chat.staff`.

Bundles are now **Quick fill**, inside the Permissions screen: press one and it
*adds* that set, then you fine-tune with the switches. Nothing there can take a
permission away, and a rank's permissions live in exactly one place.

## 2.1.3 — 2026-09-06

**Op commands ship OFF, and there is a screen for them.**

`commands.allowed` used to arrive with **fifty-six vanilla commands already
enabled** — `give`, `gamemode`, `effect`, `summon`, `fill`, `enchant`, `tp` and
the rest. The setting's own notes had argued the opposite the whole time: that
an empty list "makes turning `/cmd` on a deliberate act rather than a default".
The comment was right and the value disagreed with it. Now nothing is on until
somebody turns it on.

**Settings ▸ Op commands** is the new door: every command with a switch beside
it, rather than a comma-separated string you had to type without a typo. It is
the same `commands.allowed` underneath — one list, one gate — just one you can
read. Anything you added by hand that the screen does not list is kept rather
than quietly dropped.

It is **paged, fourteen at a time**, and that is not tidiness. Fifty-six toggles
in one form is exactly the shape that produced the bug below.

**Worlds that already set their own list keep it** — only worlds still on the
default are affected, which is the point. Note that the `/a:` commands are all
still registered: registration happens at startup, before world storage can be
read, so every command the screen *can* enable has to exist up front and refuse
until it is switched on.

---

**A setting you changed could come back unchanged — and worse.**

Reported from a world: Troll commands was switched on, submitted, and was still
off. **All values** is a sixty-field form, and answers are paired to fields by
index, so if a response ever comes back short every key past the cut arrives as
nothing at all. Nothing was being read as an answer:

- a **toggle** became `false`, so settings nobody touched turned themselves off;
- a **text field** became empty — and empty *differs from the default*, so it
  was written. A short form could have blanked `commands.allowed`, which would
  have taken `/cmd` out of the world entirely.

A key with no answer now keeps the value it already had. Not skipped, either:
submitting replaces the whole override table, so leaving a key out would revert
it to the shipped default — the same bug in different clothing.

**Picking up and putting down.** Tap a stack in `/ec` and it lifts; tap any
other slot and it goes there, swapping with whatever was in the way, exactly as
dropping onto an occupied slot would. Tap where it came from to put it back. It
is dragging's outcome without the drag, which a form cannot do: a form's only
message back is "button N was pressed", so nothing could carry "slot 3 was
dropped onto slot 17" — no resource pack can add that, however much JSON-UI can
restyle a screen.

The block that 2.1.2 put in front of you is gone from the command. It matched
the vanilla screen and then added something the original never had: a chest
appearing in your world. It is still there as a button for anyone who wants
literal dragging and will spend a tap on it.

## 2.1.2 — 2026-09-06

**`/ec` gives you the real ender chest screen.**

Not a copy of it, not a grid drawn to resemble one — the genuine vanilla
container, because what you open is a genuine ender chest. It puts one in front
of you and takes it away again when you close it. Drag, shift-click,
double-click-to-fill: every behaviour anyone has ever learned in a chest, with
nothing reimplemented and nothing to keep in sync, because it is not a mirror of
your ender chest, it *is* your ender chest.

**Why it has to be a block.** A Java server's `/enderchest` opens instantly
because Bukkit has `player.openInventory(...)` — a method that opens a container
*for* a player. Bedrock has no equivalent, anywhere: not on `Player`, not on
`Container`, not in the new DDUI forms, and not as a command. Input cannot be
synthesised either — the input API can read and block, never inject. So the
engine only ever opens a container in response to a real interaction, and every
Bedrock addon that needs one does the same thing this now does: puts it in the
world and lets you open it. Riding an entity with a container was tried and is
worse — it takes your input away instead of giving you the chest.

**It is careful about your world**, since placing blocks in somebody else's
world is not a small thing:

- **it only ever replaces air**, so nothing you have built is overwritten — it
  tries the space in front of you, then above it, then over your head;
- **it cannot be mined.** An ender chest breaks into eight obsidian, so a placed
  one would be an obsidian generator: open, break, repeat. Ours refuses to break;
- **it disappears the moment you close it**, not on a timer — the engine cannot
  open a container for us but it does say when one closes;
- **it is only removed if it is still ours.** Break it or build over the spot and
  nothing gets punched out;
- **every placement is written to world storage**, so a crash cannot strand one.
  Anything left over is swept on the next load.

`/enderchest` still uses the entity marker, which is the route that also works
on *somebody else's* chest — a placed ender chest always shows whoever opens it
their own, so staff can never use one to look inside another player's.

## 2.1.1 — 2026-09-06

**The ender chest opens the moment you type the command.**

2.1.0 put a step in the way: `/ec` spawned something you had to tap before
anything appeared, which made the command feel broken. Now the screen opens
straight away and the draggable container is a button inside it, taken when you
actually want to move things about rather than every single time.

**Why it cannot simply open a draggable chest instantly**, since it is the
obvious question: a container cannot be opened from script at all. Checked
against the real type definitions for `@minecraft/server` and
`@minecraft/server-ui`, beta and stable — `Container` has thirteen methods and
every one is data, `Player` has nothing, the new DDUI `CustomForm` has no slot
control, and no vanilla command does it either. The engine only ever *observes*
a container opening. Forms are the mirror image: openable on demand, and
structurally unable to hold slots, because the only thing a form sends back is
"button N was pressed" — which is why the chest screen this pack has always
drawn is a form wearing a chest's clothes, and why no resource pack can add
dragging to it.

So a real container always costs one interaction, and the only open question is
which interaction costs least. **`/ec` and `/enderchest` are temporarily
different so the two candidates can be compared side by side** — one puts an
ender chest in front of you to tap, the other seats you so your own inventory
button opens it. They go back to being one command once one of them wins.

The marker is an actual ender chest now, rather than an invisible entity wearing
a floating "tap to open" label. That was a debug artifact and it looked like one.

## 2.1.0 — 2026-09-05

**`/menu` — the other half of panel-first.**

`/admin` exists so staff never have to memorise commands. Members had no such
thing: everything they were allowed to do was a command somebody had to tell
them about once, and they had to remember forever. `/menu` is the same idea
pointed the other way, and anybody can open it.

It is not a small `/admin`. The verbs are different — staff *act on* players,
members *reach* them — so the section is called **People**, and nothing in it
does anything to anybody without their say-so.

**Your stats sit above the buttons**, and they are answers rather than
statistics. Your name and rank, when you first joined, and then only what
applies: how many warnings you have, and — the one that earns its place —
**whether you are muted, why, and how long is left.** A muted player used to
type, watch nothing happen, and have to find a moderator to ask.

**Settings, which are yours alone.** Three switches to start:

- **Teleport requests** — turn them off and nobody can `/tpa` to you.
- **Private chat invites** — turn them off and nobody can open one with you.
- **Private messages** — turn them off and nobody can `/pm` you. **Staff always
  get through**, deliberately: a setting that let a player mute the moderators
  would be a hole rather than a preference. Teleports have no such exception,
  because staff who genuinely need you have `/a:tp`, which does not ask.

All three ship **on**, so anyone who never opens the menu is reachable exactly
as they are today. Turning something off is an act, not a starting state — and
only your differences from the default are stored, so changing a default later
still reaches everybody who never disagreed with it.

Vanished staff do not appear in the People list. A member seeing a hidden
moderator there would undo vanish entirely, and it would be this screen that
gave them away.

---

**`/enderchest` and `/ec` — and yes, you can drag in it.**

`/enderchest` opens your ender chest from anywhere. `/ec` is the same command
with less typing. `/enderchest <player>` opens somebody else's, for staff who
hold `admin.invsee` — taking anything out of it also needs you to outrank them,
and both looking and taking are written to the log.

This is worth having because **the ender chest is where contraband actually
sits.** It is the one container a search could never reach, and it survives
death. A player empties their pack before they get caught; they do not empty
this.

**It is a real container screen, not a menu.** Drag works. Shift-click works.
You are looking at the game's own container UI, so everything you already know
how to do in a chest works without anybody having implemented it.

When staff open somebody's chest while that player is standing at their own,
**the owner wins every disagreement.** The alternative was worse than untidy: a
view that wrote itself back each tick would put a diamond straight back after
the owner had taken it out, and now there would be two. So the owner takes
something and the watching admin sees it leave, live, rather than the two
screens fighting. Nothing is ever emptied to make this work, which is also why
a marker left behind by a crash can simply be deleted — it holds a copy and
never the only one.

Under it sits a chest screen laid out the way the game lays one out: the chest
on top, your pack below, the hotbar on its own row under a thin gap. It is the
fallback if the drag view cannot open, and it is what `enderchest.dragUI false`
gives you deliberately.

**This was twice written off as impossible here.** The script API documents no
ender chest on a player, and of every add-on installed on this machine — a full
essentials pack among them — not one touches it. All true, and the conclusion
was still wrong: `minecraft:ender_inventory` gives back an ordinary container.
The way that was settled was reading a pack that already did it, rather than
reasoning about documentation. Same for dragging, which forms genuinely cannot
do and a container entity genuinely can.

---

**A console, for the pack's own creator and developers.**

`/menu` shows a **Console** to the pack's Creator and to anyone wearing the new
`[Admin+ Dev]` badge — a command line that runs at operator level. A regular
member never sees it, and that is the entire point.

An add-on that handed its author authority inside a stranger's world would be a
backdoor. This is not one, and it is worth being specific about why:

- **It is a setting you can see.** `creator.console` ships on and sits in the
  config with everything else. Turn it off and it is shut, creator included.
- **It can only run your own whitelist.** It goes through the same gate `/cmd`
  does, so it can do nothing you have not already allowed — and it cannot `/op`,
  because op is not on that list and never can be.
- **It is watched.** Every command is logged *and* announced to online owners by
  name as it runs.

**`[Admin+ Dev]`** is the second badge, alongside `[Admin+ Creator]`, for
developers working on the pack. Same colours, same rules: no permissions, no
weight, not staff, outside the rank table, and gone the moment a world gives
that person a rank of its own. Who holds it is a list in the source, so adding
somebody is a release you can read in this file rather than something a running
world can do.

**A fix worth naming**, because it went the wrong way: the console originally
asked only for the `Dev` tag. Any staff member with `/tag` can hand that out, so
the gate between a member and a command line was one command wide. It now asks
for the tag **and** operator — the same gate `< Code >` has always used, which
grants an operator nothing they could not already type.

Also: the small chest screen has been drawn one pixel taller than its own
texture since the day it shipped. A new test that pins the resource pack and the
script to the same numbers found it immediately.

## 2.0.5 — 2026-09-05

**`/grant` — a rank that gives itself back.**

Ranks could always be handed out. They could never be handed *back* on their
own, so "Mod for the weekend" was something a person had to remember to undo.
Now the rank remembers.

`/grant <player>` opens one screen with the two questions: which rank, and for
how long. The length is a dropdown — permanent, an hour, six, twelve, a day,
three, seven, fourteen, thirty — because "how long" has about eight sensible
answers and typing 259200 is not one of them.

**Permanent is the first option and means no timer at all**, so the default
answer leaves ranks behaving exactly as they always have. A clock is something
you opt into, and re-granting a timed rank permanently really does stop the
clock rather than leaving one behind to fire later.

Expired ranks are taken back on a timer *and* when their holder joins, because
neither alone is enough: a world can run for a week without reloading, and a
grant that runs out while nobody is online has to be gone by the time its holder
walks back in.

Two things it is careful about. If a timed rank replaces lower ones, it says so
before it does it — **and warns that those do not come back** when the timer
ends. And a grant whose rank was later revoked by hand leaves a record pointing
at nothing; that is cleaned up quietly rather than resurrecting the rank.

## 2.0.4 — 2026-09-05

**The 56 vanilla commands actually exist now.** They are `/a:zkill`,
`/a:zgive`, `/a:zsetblock` — z-prefixed, at the bottom of the list.

2.0.2 and 2.0.3 both shipped them broken, and neither said so in game: every
registration was refused at startup and the commands simply were not there.

The cause, which took both attempts to pin down: **an add-on gets exactly one
command namespace.** They were meant to be `/cmd:kill`, and that is not
reachable. Registering the value lists under a second namespace is refused
outright, and commands carrying no arguments at all are refused with the same
complaint — so it is not about any one command, it is the whole pack.

Which leaves them sharing one alphabetical list with the pack's own 49
commands. The `z` is what keeps that list usable: our commands run from `admin`
to `warps`, so a `z` puts all 56 below every one of them in one block rather
than scattered between them. It settles a collision too — this pack already has
its own `/a:tp`, and vanilla's is now `/a:ztp`.

The command you type after the prefix is the real one: `/a:zkill @e[` opens the
game's own selector completion, with every filter it supports.

## 2.0.2 — 2026-09-05

**The vanilla commands complete their own arguments now.**

`/cmd` could offer you a command name and nothing after it. Type
`/cmd:kill @e[` and the game opens its own selector completion — every filter it
supports, because it is the engine doing the parsing rather than anything here.
Item and block names complete the same way, and a bad argument is refused before
the pack sees it.

Each of the 56 allowed commands is its own command now, under `cmd:`, carrying
the parameters it really takes: `kill` an entity selector, `give` a player, an
item and a count, `setblock` a position and a block, `summon` an entity type.

The reason it is 56 commands rather than one is worth stating, because it is not
a style choice: a command can only declare **one** set of parameters. A single
`/cmd` could never be an entity selector for `kill` and a position-and-block for
`setblock` at the same time. `/cmd` itself is gone; `/cmd:` replaces it.

This was previously called impossible here. It was not — the parameter types had
simply never been looked up. There are eleven of them, and this project's own
test stand-in declared four, which is what the claim had been resting on.

**Removed: Operator blocks.** `/give` already does it. Its permission node went
with it, because a permission that nothing checks is worse than none at all.

**The About screen writes its own command list.** The hand-typed one had drifted
to naming 19 of 51 commands and still advertised two that had been renamed. A
list of what exists should be read from what exists.

## 2.0.1 — 2026-09-05

**The first version anybody actually played, and what that found.**

2.0.0 was the milestone; this is the one that survived contact. Eighteen
versions had passed their tests and none had ever run in a world. One
playthrough found two real faults, and neither was reachable by any test that
could have been written for it.

### `< Code >` opens the config, not a menu

The section used to be four buttons standing between you and the file. It opens
the file: the whole config, multi-line, scrolled and edited like any `.txt`.

Multi-line form fields were believed impossible here — that belief is why the
config had been unrolled into some forty single-line boxes. It was wrong, and
the proof had shipped in this pack since v1.1.0: the resource pack's
`server_form.json` carries a control chain ending at Minecraft's own
`multiline_text_edit_control`, the one the NPC dialogue editor uses. Nothing had
ever triggered it, because the trigger was a *printable* string. It is now an
invisible sentinel, and the original is kept working alongside it so packs
speaking the older protocol still render.

The other three buttons moved to **Settings** rather than disappearing:

- **All values** — the field-at-a-time editor. Built as a workaround for the
  belief above, kept because typed controls validate and explain in a way raw
  text does not. Both doors write the same store.
- **Config presets** — named baselines, unchanged.
- **Factory Reset** — now **operator-only**, and it checks on the way in rather
  than trusting the button that opened it.

Submitting the text replaces the whole config with what you typed, so an empty
box would quietly discard every changed value — a factory reset without the
question. A real editor makes that a single mis-stroke, so it is refused. A
*shorter* config still saves normally: deleting a line is how you set that key
back to its default.

### Fixed by playing it

- **Staff mode left you invisible after a world reload.** "Staff mode is what
  vanished you" was remembered in memory, and a reload forgets. Coming back, the
  restore never un-vanished you: infinite invisibility, night vision, still
  hidden, with only `/vanish` twice to get out. It is stored with the inventory
  snapshot now, for the same reason that snapshot exists — staff mode has to
  survive the world going away.
- **`/cmd` did not work with arguments — at all.** A Bedrock command's text
  parameter stops at the first space, so `/cmd kill @e[type=cow]` was read as a
  command plus an argument nobody asked for, and came back a syntax error. Only
  a bare one-word command ever ran.

  The command name is now a proper list the game completes for you, the way a
  vanilla command does, and arguments follow it as separate words. One
  consequence worth knowing: the list is what can be *typed* now, so the
  deliberate omissions — `op`, `kick`, `execute`, `function`, `schedule` — are
  no longer merely refused, they cannot be entered.

**Also from that session**

- **The config box types faster.** Two thirds of what you were editing was
  comments explaining each key — 7,467 characters to hold 2,065 of config. One
  heading per group is kept; the rest moved out, and Settings ▸ All values shows
  each key's explanation beside its field anyway.
- **The knockback stick is at full scale**, and is two config values rather than
  a number in the source, so you can tune it by feel. Turn it far enough and you
  will throw somebody into unloaded chunks; that is your call to make now.
- **The Locked down preset is gone.** Its ladder went in 1.19.0 because a
  lockdown is a mode a server enters, not a shape it has — the preset goes for
  the same reason. Everything it set is ordinary config, so tightening up during
  an incident is a few settings, reversibly, without renaming what your server
  is.
- **Credits lists where the pack officially lives** — CurseForge, MCPEDL and
  GitHub. The person who needs that is standing in a world somebody else
  installed this into, and a reuploaded copy cannot answer "where do updates
  come from".

## 1.26.0 — 2026-09-04

**`/items`** — grab an admin item without vanishing or opening `/admin`. It opens
the same chest-grid window `/invsee` uses, but as a picker: click a slot and the
item lands in your inventory. Three items, each shown only to a rank that may
take it:

- **Ban Hammer** — for permanent-ban holders, same as the `/mm` bar.
- **Teleport compass** — jump to a random player. Works on its own, without
  entering staff mode.
- **Knockback stick** — hit somebody and send them flying the way you're facing.

Everything is signed with the per-world serial the Ban Hammer uses, so a compass
or stick renamed on an anvil is inert. The sigil differs from the staff-mode
tools', so a `/mm` compass and an `/items` compass never trigger each other.

The knockback is *very strong*, not literally infinite — infinite throws
somebody into unloaded chunks and loses them. It applies through whichever of
three shapes the runtime supports: `applyKnockback(VectorXZ, vertical)`, the
older four-argument `applyKnockback`, or `applyImpulse` as the fallback. The
stick checks permission and rank at the moment of the hit, like the hammer, so
it goes inert if the holder loses the node.

## 1.25.0 — 2026-09-04

**`/sudo` is a troll command now, and answers to `feature.troll`.** Putting words
in somebody's mouth is a prank by definition, so it sits behind the same switch
as `/smite` — which ships **off**. It keeps its own `admin.sudo` node, so once
the troll section is on an owner still chooses who may use it.

Note for anyone updating: on a world that used `/sudo` before, it will stop
working until troll commands are turned on in Settings ▸ Troll commands. The
node did not change — the master switch over it did.

**Fixed:** a ban-hammer swing could reject silently. `swing()` became async when
`ban()` and `kick()` did, and the `system.run` that fires it was not catching
the promise — a silent failure on the one path built to log every outcome. Now
caught and traced. An audit confirmed every other `ban()`/`kick()` call site was
already awaited correctly; this was the only gap.

## 1.24.0 — 2026-09-04

**`/mode <default|developer>`** — a door onto `< Code >` with a name on it.

Developer mode was reachable only by typing `/tag @s add Dev`, which is a thing
you have to be told once and remember forever. This is the same switch, with an
enum the game tab-completes.

It grants nothing new. Any operator could already give themselves that tag —
`/tag` is vanilla and answers to operator — so `/mode` asks for operator and
then writes the tag. The gate is still "operator, deliberately", exactly as it
was: a non-op holding the Dev tag is still refused, because operator is the
other half of the lock.

It is a set, not a toggle: `/mode developer` twice leaves you in developer mode
and says so, rather than quietly dropping you out. `/mode default` is the way
back, and having an explicit word for off is why a toggle would be worse.

## 1.23.0 — 2026-09-04

**A ban now matches by id OR by name.** Admin+ keyed bans by player id alone.
Every other pack read for this — Minecraft Essentials, SafeGuard, AdminUtils —
keys them by name, and that difference is a silent failure waiting to happen:
the id is documented only as *"intended to be consistent across loads of a world
instance"*, and if it ever is not, the id lookup misses on every rejoin and the
ban quietly does nothing at all.

The id is tried first, because it is exact and survives a rename. The name is
the safety net. `unban` clears **both**, which matters more than it sounds — a
record stored under an old id would otherwise keep matching on name after being
"unbanned", turning somebody away forever with nothing in the panel to lift.

The known cost is the one every other pack accepts: somebody who takes a banned
player's name inherits their ban. That is the right way round — a ban that
over-reaches is visible and appealable; one that silently stops working is
neither.

**`/mm` is down to three items.** The bar carried six, four of them finding
their target by ray cast. Freeze, Examine, Punish and the block Inspector are
gone: each already had a command and a panel button, and a tool that duplicates
a button is one people have to learn twice. What is left has no equivalent
elsewhere:

- **Ban Hammer** — only for people allowed to ban permanently
- **Leave** — get your things back without typing
- **Teleport** — jump to somebody without picking them off a list

**`/smite` — the first troll command.** Lightning on a player, and the most
recognisable troll command there is.

The whole section answers to `feature.troll`, and it **ships off**. A pack that
arrives with troll commands live hands a new owner a way to annoy people before
they have decided they want one.

`troll.smiteFire` decides what a strike actually is. On, it spawns a real
lightning bolt — which **sets fires**. Off, it is the sound, the flash and the
damage with no bolt at all, so nothing burns and nobody's build is part of the
joke. It ships on, because that is what smite means; turn it off on a world
where the buildings matter.

## 1.22.0 — 2026-09-04

**Kicking now tries three routes, and SafeGuard's goes first.**

There is exactly one mechanism for removing a player on Bedrock — the `/kick`
command. That was established by reading four shipped addons and all 46
installed packs that import `@minecraft/server`: nobody uses anything else,
because `@minecraft/server-admin` holds the only real disconnect and exists on
dedicated servers alone. The only thing that varies between packs is **who
issues the command**, and that turns out to matter.

| | Route | Who removes whom |
|---|---|---|
| 1 | `victim.runCommand("kick @s …")` | **the player removes themselves** |
| 2 | `Player.kick(reason)` | the API method → /kick underneath |
| 3 | `dimension.runCommand('kick "name" …')` | the server removes them |

**The self-kick is first because it is the only one that changes the
relationship rather than the syntax.** As far as the command is concerned the
executor and the target are the same person — no operator is removing anybody.
That is what SafeGuard does, and it is the standing candidate for why an
admin-issued kick can leave somebody locked out until the world is relaunched
while SafeGuard's does not.

`Player.kick()` is second: it is the route confirmed on this project to leave a
player unable to rejoin *after being unbanned*. The dimension route is last
because it is the bluntest — closest to somebody simply typing the command — so
nothing reaches it until the other two have actually failed.

A route counts as working only if it neither throws nor returns
`successCount: 0`. Every attempt is logged with the route that worked and the
ones that did not, so the next playtest says plainly which mechanism removed
somebody instead of leaving it to be guessed at.

This reverses a standing rule in this project. "Never run the /kick command" was
unachievable — `Player.kick()` is that command — and it had steered the pack
onto the single route nobody else uses.

## 1.21.1 — 2026-09-04

**A ban said "removed" whether or not anybody moved.** `Player.kick()` returns a
`CommandResult` — sometimes wrapped in a promise — and the old code took that
value, attached a rejection logger, and returned `true` immediately. It never
looked at what came back. So `kicked: true` was a value the pack reported
without ever measuring it, and "banned and removed" in the log proved only that
the method existed and had not thrown.

`kick()` and `ban()` await the result now and read `successCount`. Zero means
the command ran and removed nobody, which is how a refusal actually arrives —
no throw, no rejection, just a count. A rejected promise is a failure too,
where it used to be reported as success.

**And the mechanism is now named correctly.** `Player.kick()` is undocumented —
absent from Microsoft's reference and the community mirror — so this pack had
been asserting it was a gentler, separate thing from the `/kick` command. That
was an assumption written up as a finding, and it was wrong: the CommandResult
return type says plainly that `/kick` is what runs underneath. It inherits
everything `/kick` does, lockouts included. Every comment claiming otherwise is
corrected, in `moderation.js`, `CLAUDE.md` and the tests.

Nothing here makes a kick work where it did not before. What changes is that
the pack stops claiming it did.

## 1.21.0 — 2026-09-04

**`/version`** — what this world is running, and whether it is healthy. The pack
version, the ladder shape and rank count, whether Beta APIs is on, and the one
worth having in game: **whether storage actually came back**.

That last line answers a question that was previously only answerable by opening
the content log on the host's machine — `all 24 tables read from this world`,
or `this world has no Admin+ data yet`, or a red line saying nothing will save.

**`/credits`** — the same screen as `/admin ▸ About ▸ Credits`: who built it,
what code is included and under which licence, and which techniques were learned
from whom.

Neither takes a permission node. For `/version`, the person standing in front of
a bug is often not the person who can open the panel, and "what version are you
on" is the first question anybody asks. For `/credits` the reason is stronger:
that screen is where the pack keeps its word about whose work is in it, and an
attribution nobody can reach is not an attribution.

## 1.20.0 — 2026-09-04

**`/exec` is now `/cmd`.** "exec" was a programmer's word for it. The thing on
the other side is a *command*: the list is a list of commands, the setting is
`commands.allowed`, the node is `admin.commands`. One word for one idea.

**The allowlist is the real Bedrock command set now — 56 commands, up from 26.**
Taken from the official command reference rather than from memory, which matters
in both directions: Java has commands Bedrock does not (`advancement`, `data`,
`bossbar`, `worldborder`, `team`, `item`), and a Java name sitting on this list
would look like a working entry while being a word that can never match.

Everything at Game Directors level is on it, including the ones you actually
reach for — `kill`, `clear`, `give`, `effect`, `enchant`, `gamemode`, `summon`,
`xp`, `tp` and `teleport` both, `fill`, `setblock`, `clone`, `structure`,
`tickingarea`, `damage`, `loot`, `ride`, `hud`, `fog`, `camera`, `dialogue`,
`spreadplayers`, `testfor` and the rest.

**What is deliberately off it, because the gaps are the design:**

- `kick` — the standing rule. It locks somebody out until the *host* restarts.
- `op`, `deop` — the entire point of a whitelist.
- `execute`, `function`, `scriptevent`, **`schedule`** — wrappers. Only the first
  word of a line is checked, so each of these allows anything at all behind it.
  `schedule` is new to that list: it takes a function name as an argument, which
  makes it the same hole as `function` wearing a different hat.
- `allowlist`, `changesetting`, `permission`, `reload`, `save`, `stop`,
  `transfer`, `setmaxplayers`, `wsserver`, `script`, `gametest` — dedicated-server
  administration and debug tooling.
- `help`, `list`, `me`, `tell` — anybody can already run these, so routing them
  through an operator-level door buys nothing.

Those exclusions are pinned by tests now rather than remembered, along with
"every entry is one lowercase word" and "no duplicates".

## 1.19.0 — 2026-09-04

**Banning is two tiers now, and they sit a rung apart.** In server terms: a
**temp ban is Admin and up**, a **permanent ban is Manager and up**. An Admin can
put somebody away for a week; ending an account for good belongs higher.

`admin.banperm` was on Admin in 1.18.0 — one rung too low. It is now reached only
through the `admin.*` that manager-tier ranks carry, so on every ladder it lands
exactly on Manager and above. `admin.ban` did not move.

A test walks all six ladders and asks the real permission resolver, because
these grants are mostly implicit — a Manager gets permanent bans through a
wildcard, not by naming the node. It checks the rules rather than a list of rank
ids, so a ladder added later is covered the day it is added: nobody may ban
forever without also being allowed a week, permanent ban's floor never sits
below temp ban's, and no non-staff rank has either.

**Removed: the Lockdown *ladder*.** It sat in the list of server shapes — Server,
Realm, SMP — and a lockdown is a mode a server goes into, not a shape it has.

The **Locked down server preset stays**; it now borrows the SMP ladder, which is
the same owner/staff/member shape it always installed. The old ladder expressed
"members cannot TPA" as a permission denial buried in a rank; the preset now
sets `feature.tpa` to false instead, which says it out loud and says it for
everybody — what a lockdown should mean anyway.

Worlds already running that ladder keep every rank and every holder; storage
holds the rank table itself, not a preset name. The panel will simply call it
Custom.

**Removed: `/function spear-mace`.** Applying a preset had two names for one
thing, and the function was the worse of them — one line that fired the event
anyway, and a `.mcfunction` with a single unparseable line is dropped whole and
silently. The event is the interface:

```
/scriptevent adminplus:preset <id>
```

## 1.18.0 — 2026-09-04

**The staff tools work now.** In 1.17.0 four of the six did nothing. The compass
and the clock — the two bound to `itemUse` — worked; the four bound to
`playerInteractWithEntity` and `playerInteractWithBlock` never fired. Both of
those events exist and both are stable, which is what the API reference says.
Right-clicking a *player* simply does not raise one, because a player is not an
interactable entity the way a villager is.

So every tool now hangs off `itemUse`, the event that demonstrably fires, and
finds its target by **ray cast** from where you are looking. That is better than
the original: the tools work at range, so freezing somebody no longer means
walking into them. Look at them and use it.

The block inspector keeps a second path through `playerInteractWithBlock`,
because a right-click a chest or a door swallows may never reach `itemUse` — and
those are the blocks most worth reading. Whichever fires first wins.

**The Ban Hammer moved out of the Dev screen and into staff mode.** It used to
be minted behind the Dev tag plus operator, which meant the thing that bans
people forever answered to a different question than banning people forever
does. Now it appears in the `/mm` tool bar for anybody holding the new
`admin.banperm` node, and the permission and the tool say the same thing. The
swing checks the same node — at swing time, so a hammer left in a chest goes
inert the moment the permission does.

**New node: `admin.banperm` — permanent bans.** It gates two things:

- The last notch on the ban slider. The world setting `ban.allowPermanent` is
  the *place's* policy; this node is whether *this person* may. A Mod can ban for
  a week on a world that allows permanent bans — the 8th notch just is not on
  their slider, and the label says which of the two is stopping them.
- Whether the Ban Hammer is in your bar at all.

On Admin and up by default.

## 1.17.0 — 2026-09-04

**`/mm` — staff mode.** One toggle: your inventory is put away, a tool bar takes
its place, and you vanish. `/mm` again gives everything back.

The tools, and what each one is pointed at:

| Slot | Tool | Does |
|---|---|---|
| 1 | Compass | jump to a random non-staff player |
| 2 | Packed ice | right-click a player to freeze or release them |
| 3 | Book | right-click a player to read their inventory |
| 4 | Blaze rod | right-click a player for everything you can do to them |
| 5 | Stick | right-click a block to read its type and every block state |
| 9 | Clock | leave staff mode |

They are signed the way the Ban Hammer is — vanilla items carrying this world's
serial in their lore, which players cannot set. A renamed stick does nothing.

**On not losing anybody's items.** Entering staff mode empties an inventory, so
two copies are kept and they are not the same kind of thing. The real
`ItemStack` objects are held in memory, and putting those back is lossless —
shulker contents, book pages and map data all survive because it is the same
object. A serialised description also goes into world storage as a safety net.
The snapshot is written and confirmed **before a single slot is cleared**: if
the inventory cannot be read or the copy cannot be saved, `/mm` refuses and
touches nothing.

If the world reloads while somebody is in staff mode the originals are gone, so
the fallback rebuilds from the snapshot — and it **says so** rather than handing
back a reconstruction quietly. Coming back after leaving mid-staff-mode restores
automatically on spawn.

`/mm <player>` takes somebody else *out* of staff mode — a rescue. It will not
put them in; their items would be stowed under their own name with no way for
them to know.

**Also**

- New node `admin.staffmode`, on Mod and up.
- The block inspector reads states but does not change them. Cycling them — a
  real debug stick — is possible on Bedrock via `BlockPermutation.resolve` and
  is not built yet.

## 1.16.0 — 2026-09-04

**Banning is one screen, and the length is a slider.** It used to be two: a menu
of six preset lengths, then a box for the reason. Now it asks the three
questions together — a dropdown of reasons, a box for what actually happened,
and a single slider for how long.

The slider runs 1 to 7 days, and the 8th notch is **permanent** — the longest
length rather than a separate switch, so you cannot set "3 days" and "forever"
at the same time and leave the code to pick a winner. Bedrock draws a slider as
a bare number with no way to label a notch, so the field label names the last
one.

**Added**

- **`/ban <player>`** — opens the same screen, and tab-completes the name, which
  the panel's player list cannot. It deliberately takes no length argument:
  "/ban Steve 30" is thirty of something.
- **Permanent bans toggle** (`ban.allowPermanent`, in Code ▸ Bans). Switched off,
  the slider stops at 7 days and no value sent to it can produce a permanent ban
  — not the 8th notch, not a number past it.

## 1.15.0 — 2026-09-03

**Vanilla commands are a whitelist now.** `commands.allowed` is the single list;
anything not on it does not run through `/exec`, so `/op` cannot be reached even
by an owner. An empty list means nothing runs. `execute` and `function` are
deliberately off it — only the first word of a line is checked, so either one
would smuggle anything through behind it.

**Added**

- `/guestlist` — off means anyone may join; on means only listed names may. The
  removal is `Player.kick()`, never the `/kick` command.
- `/maintenance` — closes the world with a reason, staff excepted, so the people
  fixing it stay inside.
- One door: both checks run through a single `doorCheck()` so they can never
  disagree about who gets in.

## 1.14.0 — 2026-09-03

- Vanilla commands moved from a blocklist to an allowlist. A blocklist is a
  promise you have thought of every dangerous command; an allowlist is not.

## 1.13.1 — 2026-09-03

- **Nothing runs the `/kick` command any more.** On a local world `/kick` does
  not merely disconnect somebody — it locks them out until the *host* restarts
  the world. Moderation uses `Player.kick()` with no fallback, and `kick` is off
  the `/exec` whitelist. A kick that quietly fails is the smaller problem.

## 1.13.0 — 2026-09-03

- `/exec` — run whitelisted vanilla commands at operator level without holding
  operator. `dimension.runCommand()` is operator-level regardless of who asked,
  which is the whole mechanism.
- Staff read every room. Any staff rank sees General and Staff at once;
  switching changes where you *type*, not what you read.

## 1.12.0 — 2026-09-03

- **Idle worlds do nothing.** Hologram sync was scanning entities across every
  dimension every two seconds even with zero holograms placed; vanish ran a
  per-tick loop with nobody vanished; nametags were rewritten unconditionally.
  All of it is now conditional. No behaviour changed.

## 1.11.2 — 2026-09-03

- Leaderboards showed `commands.scoreboard.players.offlinePlayerName` instead of
  a name. A scoreboard participant's `displayName` is only a name while they are
  online, so names are cached while players are present.

## 1.11.1 — 2026-09-03

- Confirmed the storage cause in the content log: `world.getDynamicProperty`
  cannot be used during early execution, which is exactly when tables are
  constructed. Every table's first read had always failed.

## 1.11.0 — 2026-09-03

- **Never write defaults over storage that could not be read.** A read that
  *threw* is not an empty world. Treating it as one had been flushing default
  tables over real ones — warps, ranks, bans and settings reset on rejoin, for
  six versions, silently. Reads now report `{ok, value}`, and a seed is only
  committed once a read has actually succeeded.

## 1.10.3 — 2026-09-03

- The startup line reports the whole storage layer, not just ranks, so "did the
  world remember" is answerable without guessing.

## 1.10.2 — 2026-09-03

- A table that started from its seed re-reads on the first tick and adopts
  whatever storage really holds. This closed the common case of the reset bug;
  the remaining one — a second read that also failed — was closed in 1.11.0.

## 1.10.1 — 2026-09-03

- Switching server preset no longer erases ranks the new ladder does not define.
  Ids the incoming preset lacks are kept dormant and come back when you switch
  back.

## 1.10.0 — 2026-09-03

- Operator-only blocks, without operator. Nothing can exempt anyone from a
  vanilla Deny block — `beforeEvents` can only add restrictions, never remove
  them — so this is script-side protection instead.

## 1.9.0 — 2026-09-03

- Mod-tier ranks can set game modes.

## 1.8.1 — 2026-09-03

- Staff ranks always take the nametag; cosmetic ranks sit after them.
- Two fixes to the chat line added in 1.8.0.

## 1.8.0 — 2026-09-03

- `/praccept` and `/prdeny` for private chat invitations.
- A private chat's header says who it is between.

## 1.7.4 — 2026-09-03

- **Holograms and leaderboards were never renderable.** The resource pack had no
  client entity, so Bedrock drew nothing at all — no model, no nametag — while
  every script call reported success. They had been invisible since the day they
  were written.

## 1.7.3 — 2026-09-03

- Plainer error messages throughout. "You can't warn yourself" instead of
  something written to be charming.

## 1.7.2 — 2026-09-03

- Verification pass: private chat was imported but never installed, so `/prchat`
  did not exist. A permission node nobody could hold was removed. `verify.py`
  now fails on both shapes of that mistake.

## 1.7.1 — 2026-09-03

- Two TPA requests arriving at once no longer make it impossible to accept one
  and deny the other — you are asked which.

## 1.7.0 — 2026-09-03

- `/pm` and `/r` for private messages, `/socialspy` for staff, and `/prchat`
  two-person private sessions with `/prexit`.

## 1.6.0 — 2026-09-03

- `/mutechat` per channel or across all of them, announced by name.
- `/emote` — vanilla owns `/me`, so the name had to differ.

## 1.5.0 — 2026-09-03

- `/warn` with add and remove.
- `/report` rebuilt form-first: pick a player, pick a reason, say what happened.
- `/nick` for admins.

## 1.4.0 — 2026-09-03

- A Creator badge for the pack's author, shown until a real rank replaces it —
  so you can tell at a glance whether the person who wrote this just joined your
  world.
- Preset ladder ordering: development tiers sit above management.

## 1.3.0 — 2026-09-03

- Preset ladders gained an extra development tier.

## 1.2.0 — 2026-09-03

- Audit covers every operator-style act, not only the panel button for it. Using
  a command instead of the panel is no longer a way to act unlogged.

## 1.1.2 — 2026-09-02

- Staff action lines read as sentences — "Set Steve's game mode to creative" —
  instead of one template applied to everything.

## 1.1.1 — 2026-09-02

- The in-game credits no longer claim nothing was included.

## 1.1.0 — 2026-09-02

First public release. Ranks and permissions, the `/admin` panel, chat channels,
warps, moderation with a ban hammer, vanish, freeze, `/invsee`, `/sudo`, TPA,
holograms and leaderboards, automod alerts, and an audit log.
