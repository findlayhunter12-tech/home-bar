# Home Bar changelog

The working file is always `Home Bar.html` in the folder above. Before each change the previous version is copied here as `Home Bar v{N} {date} {note}.html`, so each archived file is the final state of that version. Those archived copies stay on the owner's PC and are not in the Git repository, because versions up to v18 carry a personal starting list; from v19 the Git history holds every version.

## v39, 2026-12-30: Safer sharing
Fixes from a code review of v38, before first real use:
- A second tab left open with an older copy of the bar now reloads instead of saving over the newer one, which could have wiped a shared bar.
- A change by the other person that arrives while this phone is sending is kept, and undoing something straight away stays undone.
- Renaming a bottle or essential no longer leaves a duplicate when the other phone changed it at the same time.
- A recipe or note being written is not lost if the other person deletes that entry meanwhile, and a Gemini answer is not lost if they clear the questions.
- Restore this version always removes the version shown; ingredients for Make now always belong to the recipe text that was kept.
- If the phone's storage is full the app says so, and never mistakes what it could not save for deletions.
- The bar from before sharing is never overwritten by joining again; a second copy is kept instead.
- Sharing reconnects by itself after an error or the daily limit, and moving from one shared bar to another disconnects cleanly first.

## v38, 2026-12-30: Shared bar
- Settings, Shared bar: two or more people can use and change the same bar, live, through a private Firebase project the owner sets up (steps in the README). Off by default; without it nothing of Firebase loads and the app works as before.
- Connect with an invite link or the firebaseConfig block, then sign in with Google. The first phone starts the shared bar with its own data; a phone that joins switches to the shared bar after its own is kept aside, and that copy can be exported.
- Shared: stock, essentials, recipes, ratings and comments, notes, icons and cached Gemini answers. Not shared: the Gemini key, theme and folded sections.
- Changes merge entry by entry and field by field. If both rewrite the same recipe, the other text goes under Versions. Changes made offline are sent later. A change from the other phone never redraws the screen while you are typing.
- Shared entries go through the same checks as a restored backup. Reset everything says so when it would change the shared bar for everyone, and restoring a backup first lists what would be removed, changed back and added, with a chance to export the current bar or cancel.
- Fix: restoring a backup now also brings back the "Draw a picture for each new saved recipe" switch.

## v37, 2026-12-30: Tidier Cocktails tab, shopping on the Bar
- Running low and Buy next (with Share and Copy shopping list) moved from the Cocktails tab to the top of the Bar tab, where you mark what you have. Buy next updates as soon as you switch a bottle on or off.
- Cocktails tab order is now Make now, My recipes, One ingredient away, Further away, so what you can make tonight comes first.
- Every section heading on both tabs folds like the bottle categories (tap it, or Enter or Space), and the app remembers. "Open in My recipes" unfolds My recipes and scrolls to the recipe.

## v36, 2026-12-30: Drawn pictures for your own recipes
- A saved recipe can get its own picture that looks like the drink: Gemini picks the glass, liquid colour, ice, top (foam, espresso crema or bubbles) and up to two garnishes from the icon pack, and the app assembles them the same way as the 57 built-in cocktails. Only listed parts and #rrggbb colours are accepted, so nothing else from Gemini reaches the page.
- Draw it (or Redraw) on an opened recipe shows the picture in light and dark first, with Use this picture, Try again and Cancel.
- My recipes has "Draw pictures (N)" for every recipe without one, on the large free allowance model, with progress and Stop.
- Settings switch "Draw a picture for each new saved recipe" (off by default, one Gemini call per recipe).
- When a recipe with a drawn picture is edited or regenerated, it offers Redraw picture or Keep picture. Picking a picture by hand still works: in Picture the drawn picture is the first tile, under the recipe's name and highlighted while in use, so you can switch to a built-in cocktail and back.
- The picture picker is split into sections: Cocktails and Glassware for recipes; Bar, Glassware and Equipment for categories and kit.
- Drawn pictures are kept in backups and checked on restore.
- Bar tab: "+ Add" next to Edit at the top jumps to Add an item and puts the cursor in the name box, so you no longer scroll past the whole list.

## v35, 2026-12-30: Notes for every item
- Settings, Notes for every item: "Get notes for every item without notes" fetches tasting notes for everything on the Bar list that has none yet, in stock or not, so you can read up on a bottle before deciding to buy it. It works like the Bar tab's in-stock button: one item at a time on the large free allowance model, with progress and Stop.
- Notes for an item you do not have now end with a line on whether it is worth buying, and Gemini is told which of the recipes it would complete for you (for example Campari completes a Negroni when you have gin and sweet vermouth). This applies to a single item's notes from its sheet too.
- Fix: when the Gemini model list could not be loaded (wrong key, offline), Settings tried again on every redraw. The automatic weekly check now runs at most once per opening of the app; Refresh list still checks on demand.

## v34, 2026-12-30: Bulk notes spare the small quotas
- "Get notes for everything in stock" now uses only the best free model allowing more than 20 requests a day (Gemini 3.5 Flash Lite, 500 a day, then 3.1 Flash Lite), so your usual model keeps its 20 a day for ideas, recipes, questions and photos. When both are busy it pauses and tries again, as before. The Bar tab says which model it uses. A single bottle's notes still use your usual model.
- A model that has used its free requests for the day is now skipped until the free quota resets (midnight Pacific time, about 8 am in Ireland), instead of being tried again every 5 minutes. A per-minute limit still waits 5 minutes. The note under a stand-in answer says which it was.

## v33, 2026-12-30: Pick the Gemini model from a list
- Settings: the model is now a dropdown instead of a typed name. It lists the models Google offers your key that can write text; speech, image, embedding and live models are left out, as the app cannot use them.
- Free tier models come first, each with its free requests per day, then "Other models (may need billing)".
- The list loads from Google when you save a key, again by itself when Settings is opened and the list is over a week old, or with Refresh list. It is kept on the device, so the dropdown works offline. After a check, any new model is named ("New since the check before: ...").
- The free tier list was updated from the AI Studio rate limit page on 2026-12-30: Gemini 3.8 Flash, 3.6 Flash and 3 Flash (20 a day each), 3.5 Flash Lite and 3.1 Flash Lite (500 a day each), 2.5 Flash Lite (20 a day). Gemini 3.7 Flash and 3.5 Flash are no longer free and were dropped. These are also the stand-ins tried when your model is busy or out of quota.
- Google's list does not say which models are free, so a new free model shows under Other models until the built-in list is updated.

## v32, 2026-12-30: Ask about a recipe, regenerate, versions
- Ideas: under the two suggestions, "Ask about these drinks" takes follow-up questions, such as "can I make it without egg white?". The About chips (Both, or either drink by name) say which drink you mean, so you do not have to type it. Gemini sees both drinks, what you have in stock, your kit and the questions so far.
- An answer that includes a recipe gets a "Save: name" chip, so an adjusted drink can be kept like the others. A new Surprise me starts a fresh set of questions. Clear questions empties them (tap twice).
- Saved recipes: the same Ask box sits on every opened saved recipe ("how far ahead can I batch this?"). A recipe in an answer can be taken as the recipe with "Use as new version".
- Regenerate on a saved recipe asks Gemini to rework it for the bottles and kit you have now, with an optional note on what changed. You see the new version first, with a line on what is different, and choose Use this version or Discard.
- Versions: replacing a saved recipe's text, by Regenerate, Edit, a question or a restore, keeps the old text under Versions with its date and where it came from. Open any version to read it or restore it; restoring also keeps the current text, so nothing is lost.
- A recipe in Make now stays there when its text changes: Gemini reads the ingredients again. Before, editing the text took it out.
- Rating and comments stay with the recipe across versions. Versions and questions go into backups; older backups restore as before.

## v31, 2026-12-30: Install from Chrome
- The app can be installed from Chrome (menu, Add to home screen or Install app) when opened at its web address. It then opens in its own window with a Dry Martini icon, like a normal app.
- An installed app shares its data with the same web address in Chrome. A copy opened from a file on the phone keeps its own separate data, so export a backup there and restore it in the installed app.
- It still needs a connection to open; working fully offline is not built.

## v30, 2026-12-30: Icons and drink pictures
- Drawn icons replace the emojis on the bottom tabs, and every built-in Bar and Essentials category has its own icon in its heading.
- Each of the 21 built-in Essentials items has a picture, and so do the Mood and Style chips on Ideas.
- Each of the 57 built-in cocktails has a small picture of the drink: its glass, its colour, its ice and its garnish. Saved recipes show a plain glass.
- Pick your own: in Edit mode on the Bar or Essentials tab, the Icon button on a category heading picks its icon (handy for categories you made). An Essentials item's sheet has Change picture, and an opened saved recipe has Picture, which offers any of the 57 drinks or a glass.
- Icons follow light and dark mode. Your picks go into backups. Older backups restore as before, with the default icons.
- Not built yet: having Gemini draw an icon for your own items.

## v29, 2026-12-14: Sheets fit the screen, Back closes them
- Fix: after a Chrome for Android update, a long bottle or Essentials sheet could run past the top of the screen, hiding its Close button. Sheets are now capped to the part of the screen you can actually see, and the title row with Close stays pinned at the top while you scroll inside the sheet.
- The phone's Back button or gesture now closes whatever is open (a bottle or Essentials sheet, the Copy by hand box, or an opened cocktail card) one at a time, instead of leaving the app. With nothing open, Back works as before.

## v28, 2026-10-30: Limes and lemons linked to their juice
- Limes and Lime juice, and Lemons and Lemon juice, now switch together: turn one in or out of stock and the other follows, on the Bar list and the bottle sheet. Both entries stay, and recipes take either as before.
- Only these exact names are linked; a custom entry such as "Amalfi lemons" switches on its own.

## v27, 2026-10-30: Photo adds the actual bottle
- Add from photo: a bottle that Gemini matches to a generic starting-list entry (Johnnie Walker Black Label to Scotch whisky) is now added as its own entry and the generic is ticked too, so recipes still find it. Before, only the generic was ticked and the bottle itself never reached the list.
- The review shows "New item, and ticks Scotch whisky" (or "counts as" when the generic is already in stock) and an "Own entry" chip; turn it off to only tick the generic, for example for a photo of limes.
- A bottle already on the list by its own name is updated as before, never added twice, even if you edit the name in the review to one that exists.
- An alcohol-free bottle never ticks the regular generic, or the reverse.

## v26, 2026-10-16: Write your own recipes
- Cocktails tab, My recipes: "Write your own recipe" opens a name and recipe box. Saved, it sits with the other saved recipes, marked "Your own recipe", with Copy, Share, rating and comments, Add to Make now and Delete.
- Every saved recipe, your own or from Gemini, now has Edit for its name and text. Changing the text of one that is in Make now takes it out, since the ingredients Gemini read may no longer match; add it again afterwards.
- Backups keep your own recipes as such.

## v25, 2026-10-16: Build around a drink or bottle
- Ideas: a Build around box above Something to use up. Typing suggests your in-stock bottles and the cocktail names; anything else is passed on as typed.
- A cocktail name gives one faithful version made with your bottles and one creative twist on it. A bottle you have makes it the star of both drinks. Mood, style and something to use up still apply on top.
- The last-ideas line shows what they were built around, and a backup keeps it.

## v24, 2026-10-16: Rate drinks and add comments
- Every cocktail card, built-in or saved, has a Your rating row of five stars and a comments box when opened. Tap a star to rate; tap the same star again to clear it.
- A closed card shows the rating, and "your comments" when there are some, under its name. My recipes show them on the source line.
- Ratings and comments go into backups and come back on restore. Older backups restore as before, with no ratings. Reset everything clears them.
- Built-in recipes are rated by name, so a recipe renamed in a later version would lose its rating.

## v23, 2026-10-09: Easy extras, Champagne flute, two Amaretto Sours
- The six recipes dropped in v22 are back as easy extras: Cuba Libre, Screwdriver, White Russian, Black Russian, Tequila Sunrise and Pimm's Cup. 57 recipes in all.
- Amaretto Sour checked online. The 1974 original is amaretto, lemon and sugar; the version on the essentials list (amaretto, cask-proof bourbon, lemon, rich syrup, egg white) is Jeffrey Morgenthaler's from 2012. "Amaretto Sour" is now the original and "Amaretto Sour (Morgenthaler)" the bourbon and egg white one.
- Essentials: Champagne flute under Glassware, for French 75, Champagne Cocktail and Bellini. An existing Essentials list gets it once, not ticked, when the app opens or a backup is restored; delete it and it stays deleted.

## v22, 2026-10-09: 50 essential cocktails
- The built-in list is now 50 essential cocktails in seven groups: spirit-forward (Old Fashioned to Godfather), sours and daisies (Daiquiri to White Lady), highballs and fizzes (Tom Collins to Whiskey Highball), equal-parts and bitter (Last Word to Black Manhattan), sparkling (French 75 to Bellini), tiki (Mai Tai to Painkiller) and modern classics (Espresso Martini to Brandy Alexander). Martini is now Dry Martini.
- Dropped from the old list: Cuba Libre, Screwdriver, White Russian, Black Russian, Tequila Sunrise and Pimm's Cup.
- Matching is generous where it is safe: sugar counts as simple syrup, fresh limes and lemons count as their juice, any sparkling wine counts as Prosecco, Cointreau or curaçao as triple sec, aquafaba as egg white, cognac as brandy, pastis or Pernod as absinthe. Optional garnishes (nutmeg, an Islay float) are left out.
- Starting list: new categories Amari & herbal and Store cupboard, and new generic items Overproof rum, Mezcal, Pisco, Maraschino liqueur, Crème de violette, Crème de cacao, Drambuie, Falernum, Green and Yellow Chartreuse, Bénédictine, Absinthe, Averna, Amaro Nonino, Lillet Blanc, Prosecco, Peychaud's bitters, Grapefruit soda, Cranberry, Grapefruit, Pineapple and Tomato juice, Cream of coconut, Peach purée, Double cream, Orgeat, Raspberry syrup, Cinnamon syrup, Espresso, Worcestershire sauce, Hot sauce and Orange flower water. Every one of the 50 can be made from the starting list.
- An existing bar list is untouched. "Restore missing defaults" in Settings adds the new generic names.
- Essentials: glassware descriptions updated for the new drinks.

## v21, 2026-10-09: Alcohol-free versions count in cocktails
- The separate Non-alcoholic spirits category is gone. An alcohol-free product now sits in the category of the drink it replaces (an alcohol-free gin under Gin) and carries an alcohol-free flag, shown as a green 0% tag on the Bar tab. It counts towards Make now, One ingredient away and Buy next like the regular version.
- On first opening, and when restoring an older backup, anything in a Non-alcoholic spirits category is flagged and moved to its drink's category when the name says what it is (gin, whisky, rum, vodka, tequila, brandy, aperitif, liqueur, bitters). Anything the name does not give away stays where it is, flagged, to move by hand with the Category picker.
- Bottle sheet: an Alcohol-free (0%) switch. Bar tab: a 0% filter.
- Names with "0.0", "0%", "alcohol-free", "non-alcoholic" or "zero proof" are flagged automatically when added by hand, from a photo or from Ideas. Photo scan asks Gemini whether each product is alcohol-free and offers a 0% chip on new items to correct it.
- Prompts: tasting notes, How to make and Surprise me name alcohol-free products as such. How to make gives the regular recipe plus a swap line when you have both versions, and says whether the drink ends up alcohol-free when you only have the alcohol-free one.
- Starting list: Alcohol-free gin is now under Gin.

## v20, 2026-10-09: Change category
- Bottle sheet and Essentials sheet: a Category picker under the stock switch moves the item to another category, or to a new one via "New category…". Notes, link, tasting notes and stock state stay with it. An emptied custom category disappears from the list.
- Moving a bottle into or out of Non-alcoholic spirits changes whether it counts towards cocktails, as before for items added there.

## v19, 2026-10-09: Generic starting list
- A new install starts with generic names (London dry gin, Scotch whisky, Coffee liqueur, Aromatic bitters and so on), all marked as not in stock, the same way the Essentials list starts. Every built-in recipe can still be matched from them. An existing list is untouched; restore a backup to bring back a specific bar.
- Eggs added to the fresh list.
- Note: "Restore missing defaults" in Settings now adds the generic names, so after restoring a personal backup it would add generic entries alongside your own bottles.

## v18, 2026-10-09: Bar kit in the prompts
- Surprise me and How to make now tell Gemini which Essentials you have ticked and which you do not. Drinks are picked to suit the kit; where a usual tool is missing Gemini gives a workaround with your kit or ordinary kitchen things, or picks another drink, and serves it in a glass you own.
- Surprise me's closing line can now name one missing piece of kit instead of a bottle, when that would unlock more drinks.
- With nothing ticked on the Essentials tab the prompts are unchanged, so an untouched checklist does not rule out shaken drinks.

## v17, 2026-10-08: Automatic model fallover
- Every Gemini call starts with the model chosen in Settings. If Google answers with quota reached (429), busy (503), another server error or model not found (404), the app tries the other free-tier text models in turn and stops at the first that answers: 3.8 Flash, 3.7 Flash, 3.6 Flash, 3.5 Flash, 3.5 Flash-Lite, 3.1 Flash-Lite, 3 Flash Preview, 2.5 Flash-Lite (Google's pricing page, 2026-10-08; free quotas are counted per model). Connection failures, timeouts and key errors do not fall over.
- A model that was busy or out of quota is skipped for five minutes; one that was not found is skipped until the page is reopened. If everything is skipped the preferred model is tried anyway.
- While falling over the answer box says "Thinking… trying 3.7 Flash". An answer from a stand-in gets a grey line underneath naming the model and why the usual one was passed over. The Settings Test does the same. If every model fails the message says so, with the Copy prompt / Open Gemini fallback as before.
- Settings lists the stand-in order under the model box.

## v16, 2026-10-08: Copy works at content:// addresses
- Bug: every Copy chip failed on the phone with "Could not copy on this device". Cause: opening the file from a file manager gives Chrome a content:// address, which is not a secure context, so the modern clipboard API does not exist there (and neither does the share sheet). Copy now falls back to the old selection-based copy, and if that is refused too it opens a "Copy by hand" sheet with the text preselected.
- Settings: the backup text no longer promises the share sheet; where sharing is unavailable it explains the content:// cause and how opening the file at a file:/// address in Chrome brings sharing and the clipboard back (export first, restore there, since Chrome keeps data per address).

## v15, 2026-10-08: Saved recipes in Make now, Essentials detail sheet
- My recipes: "Add to Make now" asks Gemini once to read a saved recipe's ingredients as generic keys. The recipe then appears (marked ★) in Make now / One ingredient away / Further away, feeds Buy next, and is listed on the bottle sheets of what it uses. "Remove from Make now" undoes it. Backups carry the ingredient keys.
- Essentials: tap a name for a detail sheet with the Have toggle, an editable "what it is for" line, Gemini "How to use it" tips (cached on the device, Share/Copy), and your own notes. Tips follow renames and are pruned on delete; Reset everything clears them; backups include them.
- Bottle sheet: saved recipes that are in Make now now arrive via the ingredient match, the rest by text match (looser, see v14), without double counting.

## v14, 2026-10-08: Backup reminder, share, robustness
- Backup reminder on the Bar tab when something changed since the last backup and it is 30+ days old, or 25+ saves have piled up, or there has never been one. "Later" snoozes it for a week. Settings shows the last backup date. Restoring a backup counts as being backed up.
- Share chips (Android share sheet) beside every Copy: recipes, saved recipes, tasting notes, ideas, shopping list. Falls back to Copy where sharing is unavailable or fails; a cancelled share is reported as such.
- Gemini calls time out after 60 seconds with their own message instead of hanging on "Thinking…".
- Buttons that call Gemini (How to make, Surprise me, tasting notes, Test) are disabled while the call runs, so a second tap cannot start a second request. Photo scan ignores a second photo while one is being read.
- Fixes: a bulk notes run finishing on another tab no longer redraws that tab; folded categories still show their hits under the Low / In stock / Out filters; Reset everything also clears cached Gemini answers and saved recipes (wording updated); Clear key keeps a custom model name; Edit mode switches off when changing tabs; restored links must be http(s).
- Bottle sheet matches saved recipes more loosely: full name, first two words, or a brand-like first word ("Johnnie Walker Black Label 12 Year Old..." is found from "Johnnie Walker").

## v13, 2026-10-08: Rename, share export, add ingredient, housekeeping
- Edit mode on the Bar and Essentials tabs: tap a name to rename it inline. Tasting notes follow the new name. Duplicate names are refused.
- Export backup uses the Android share sheet when the browser supports sharing files, so the backup can go straight to OneDrive. Falls back to a download elsewhere.
- Ideas tab: after a Surprise me run that used a free-text ingredient, one chip adds that ingredient to the bar list (with a category picker).
- Deleting a bottle also removes its cached tasting notes.
- Bulk tasting notes update the progress line in place instead of redrawing the whole Bar tab after every bottle.
- This changelog added.

## v12, 2026-10-08: Full backup, saved recipes, tailored recipes
- Backup export now includes items, essentials, saved recipes, cached Gemini answers (tasting notes, recipes, last ideas) and preferences. The API key is never included. Restore accepts both the new format and the old item-only format.
- Saved recipes: Save chips on each Surprise me drink and on How to make answers. A "My recipes" section on the Cocktails tab lists them with Copy and two-tap Delete. The bottle detail sheet lists saved recipes that mention the bottle.
- How to make passes the actual bottles in stock so Gemini tailors the recipe to them.

## v11, 2026-10-08: Mood and Style rows
- Surprise me returns exactly two recipes and gains a Style row (Long, Short, Bittersweet, Dry, Fizzy, Creamy, Fruity) alongside Mood.

## v10, 2026-10-08: Copy prompt fallback
- Any Gemini failure (including 503 high demand) or missing key shows the exact prompt with Copy prompt and Open Gemini, so it can be pasted into the Gemini app.

## v9, 2026-10-08: ml recipe layout
- Recipes and ideas are laid out as Ingredients then Method, with all liquids in ml.

## v8, 2026-10-08: Surprise me free text
- Free-text box on the Ideas tab for an odd ingredient the AI should work into the drinks.

## v7, 2026-10-08: Bulk tasting notes
- "Get notes for everything in stock" button, one bottle at a time, with Stop and automatic pauses on quota errors.

## v6, 2026-10-08: Running low, tasting notes
- Running low flag per bottle, Low filter, Running low list and shopping list copy on the Cocktails tab.
- Bottle detail sheet: cocktails using it, Gemini tasting notes, your own notes, a link.

## v5, 2026-10-08: Essentials tab
- Equipment and glassware checklist with a line on what each is for.

## v4, 2026-10-08: Settings tab, Buy next, photo, search, dark
- Settings tab (appearance, Gemini key and model with Test, backup, defaults).
- Buy next suggestions, photo scan with review sheet, word-start search, collapsible categories, dark mode.

## v3, 2026-10-08: Gemini 3.8 default
- Default model changed to gemini-3.8-flash.

## v2, 2026-10-08: Gemini API
- Claude artifact calls replaced by the Gemini REST API with the user's own key kept in browser storage.

## v1, 2026-10-08: Original Claude artifact
- Starting point exported from Claude.ai: Bar, Cocktails and Ideas tabs.
