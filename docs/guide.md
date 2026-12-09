# Orbit user guide

The full guide to everything in Orbit. If you've just downloaded it, start with the README, which covers installing and your first few minutes.

**Contents:** [Updates](#updates) · [Syncing with Google Drive](#syncing-with-google-drive) · [Google Calendar](#your-google-calendar-in-orbit) · [Email](#email-gmail) · [Inbox cleaner](#inbox-cleaner-add-on) · [Free up Google storage](#free-up-google-storage-add-on) · [Account finder](#account-finder-add-on) · [Steam refund window](#steam-refund-window-add-on) · [Is it down?](#is-it-down-add-on) · [Product key finder](#product-key-finder-add-on) · [DLSS upgrader](#dlss-upgrader-add-on) · [Best game settings](#best-settings-for-your-games-add-on) · [Weather](#weather) · [Streamer mode](#streamer-mode) · [Music](#music) · [AI helper](#ai-helper-optional) · [Claude Desktop](#claude-desktop-optional) · [Themes](#themes-from-a-file) · [Send to phone](#send-to-phone) · [Your phone](#your-phone-and-orbit) · [Two computers](#one-mouse-two-computers) · [Big file sender](#big-file-sender) · [Files tab](#files-tab-whole-pc-search-colour-tags-and-favourites) · [Security centre](#security-centre) · [Comics](#comic-books) · [Spreadsheets](#spreadsheets) · [Writing notes and more](#writing-notes-and-more) · [Web browser](#web-browser) · [Keyboard shortcuts](#keyboard-shortcuts) · [Where your settings live](#where-your-settings-live)

## Updates

Orbit checks the Releases page every few hours (Settings → About shows the result and has *Check now*).

A new version downloads in the background; a card in the corner offers **Restart**, or it installs the next time you quit.

- **Mac:** Orbit isn't signed with a paid Apple certificate, so macOS's own updater won't install updates for it. Orbit does it itself: it downloads the zip for your kind of Mac, checks it against the checksum the release publishes, and swaps itself for the new copy as it quits. The first time, macOS may say Orbit was prevented from modifying apps: allow it under **System Settings → Privacy & Security → App Management** and check again. If Orbit can't replace itself (for example it's running from the disk image), it opens the download page instead. Because the app isn't signed with a paid certificate, macOS sees each new version as a different app: the first time a new version opens, the Keychain asks for your Mac password so Orbit can read its saved sign-ins (type it and press **Always Allow**), and permissions such as the microphone or Accessibility may need allowing again.

## Syncing with Google Drive

Install [Google Drive for Desktop](https://www.google.com/drive/download/), create a folder such as `G:\My Drive\Notes`, and choose it as your notes folder (on first launch, or via the folder name at the top left → *Switch notes folder…*). Drive syncs the files; the app picks up changes from other devices as they arrive.

To rename the notes folder itself, use the folder name at the top left → *Rename folder…* (or *Rename notes folder…* in the command menu). Orbit saves everything, restarts, and renames the folder before anything has it open, so your tabs, colour tags, favourite folders, locked folders and settings come with it. If another app has something in the folder open, nothing is changed and Orbit says why. On your other computers, choose the renamed folder once. A test copy started from a terminal (`npm run dev`) can't restart itself, so it closes instead: start it again and the folder is renamed as it opens.

## Your Google Calendar in Orbit

There are two ways. Both are in **Settings → Calendar**. A calendar link only lets Orbit *show* your events; signing in with Google also lets you add, move and edit them from Orbit.

**Easiest: a calendar link (no sign-in, never expires).** In Google Calendar on the web, open *Settings → (your calendar) → Integrate calendar* and copy the **Secret address in iCal format**. Paste it under *Calendar links* with a name. Repeat for each calendar you want. Outlook and Apple calendar links work too.

**Or sign in with Google.** This needs a free Google Cloud project of your own (about 5 minutes, once):

1. Open [Google Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials) and create a project.
2. In *APIs & Services → Library*, enable the **Google Calendar API**.
3. In *OAuth consent screen*, pick **External**, give the app a name, and add your own Google account under **Test users**.
4. In *Credentials*, choose *Create credentials → OAuth client ID → Desktop app*. Copy the **client ID** and **client secret** into Orbit and click **Connect Google Calendar**.
5. Your browser opens Google's sign-in page; approve access (tick the calendar box). Pick which calendars to show.

Orbit asks to read your calendars and change their *events*, never the calendars themselves or who they're shared with. If you connected before Orbit could change events, Settings → Calendar shows **Allow editing**: press it and sign in again once. Then:

- When you add an event, choose **Google: (calendar)** under the repeat menu instead of *Orbit (daily note)*. Orbit remembers your choice.
- Click a Google event and press **Edit** to change its name, day, times or place, or **Delete**. For a repeating Google event this changes just that day; open it in Google Calendar to change every one.
- Drag Google events to move them and drag their bottom edge to change how long they are, like your own events.

Calendars someone shared with you as view-only, and calendar links, stay read-only.

While the project is in Google's "Testing" mode, Google ends the sign-in after 7 days and Orbit will ask you to reconnect. The calendar link method above doesn't have that limit.

Your sign-in, client secret and calendar links are stored encrypted with the system's own protection (Windows' data protection, or the Mac Keychain) in `calendars.json` in the settings folder ([see the end of this guide](#where-your-settings-live)). Events are refreshed every 10 minutes and when you come back to the app; the last copy is kept so they still show when you're offline.

## Countdowns and World clocks

Countdowns and World clocks are parts of the Calendar page. Open Calendar and use the switch at the top (Calendar, Countdowns, World clocks) to move between them. Each one only shows there if its add-on is added, and adding either one adds Calendar too. Searching the launcher for "countdown" or "time zone" finds Calendar, and the Countdowns and World clocks commands in Ctrl+K open Calendar straight on that part.

## Email (Gmail)

The **Email** page (Ctrl+Shift+A, or the envelope at the top) shows your Gmail inbox inside Orbit. It uses the same Google sign-in as the calendar, so set that up first (above). Then, once:

1. Open the [Gmail API page](https://console.cloud.google.com/apis/library/gmail.googleapis.com) in the same Google Cloud project and press **Enable**.
2. On the [Audience page](https://console.cloud.google.com/auth/audience), make sure your Gmail address is listed under **Test users** (*Add users* if not). Without it, Google says "Access blocked: Notes has not completed the Google verification process".
3. On the Email page, press **Connect Gmail**. Google says it hasn't verified the app (it's your own project, so that's expected): press **Continue**, tick the Gmail box, and continue.

What you can do:

- Read your Inbox, Unread, Starred, Sent or All mail, and search everything with Gmail's own search words (`from:sam invoice`, `has:attachment`…).
- **Reply**, **Reply all**, **Forward** and **Write** new emails (Ctrl+Enter sends).
- **Formatting:** the buttons above the text do **bold** (Ctrl+B), *italics* (Ctrl+I), underline (Ctrl+U), crossed out, links (Ctrl+K: type a web or email address; with no words picked, it asks for the words to show too), bullet points (Ctrl+Shift+8), numbered lists (Ctrl+Shift+7), quotes and clear formatting. Ctrl+click a link to open it. Text pasted from a web page or Google Docs keeps its bold, links and lists but not its fonts and colours. Every email also goes with a plain-text version for apps that don't show formatting.
- **Attachments:** press **Attach**, drag files onto the writing box, or paste a screenshot. Each file shows under the text with its size; the × takes it off. Gmail sends up to 25 MB of files in one email (use the Big file sender for bigger ones). **Forward** sends the email's files on too, like Gmail does; take any off before sending.
- **Unsubscribe:** emails from mailing lists that say how to stop have an **Unsubscribe** button next to who sent them. It uses the list's one-click unsubscribe where it has one, otherwise sends the unsubscribe email from the account it came to, otherwise opens their unsubscribe page in your browser. It asks first, and doesn't touch the emails they already sent.
- Star, mark unread, archive, or move to Gmail's Bin.
- **Save as note** makes a note in the `Emails` folder with who sent it, when, a link back to it in Gmail, and the message.
- **Add to calendar** puts it in that day's note under Schedule. Orbit fills in the date and time when the email mentions one ("Friday at 7pm"); change them before you add it.
- Unread emails also show on the **Home** page.

**Several Gmail accounts.** Press the account button next to **Write** and choose **Add another Gmail account**. Add the new address under **Test users** on the [Audience page](https://console.cloud.google.com/auth/audience) first, then pick that account on Google's page and tick the Gmail box. From then on the Email page shows **All accounts** together, newest first, with a coloured dot and name on each email saying which account it came to; pick one account in the same menu to see just that one. Replies go from the account the email came to, and a new email has a **From** box. The first account stays your main one (it's also your calendar sign-in); added ones can be taken out with the × in the menu, which doesn't delete anything from Gmail. If an added account's sign-in ends (after 7 days while your Google project is in Testing), it says so in the menu: press the ↻ next to it and pick that account again. The Inbox cleaner, Ask everything and the Notification centre still use the main account only.

Emails are fetched from Google while you look at them and aren't saved on your computer. Pictures in emails are hidden until you choose to show them, so senders can't tell when you've opened one. Orbit can't delete email for good: the Bin is emptied by Gmail after 30 days.

## Inbox cleaner (add-on)

The **Inbox cleaner** is a tab along the top of the Email page and uses its Gmail connection (connect Gmail there first). It has three parts:

- **Today:** one summary a day of the emails that need you: people writing to you, bills, deadlines, sign-in codes, appointments, travel and parcels, with a count of everything that can wait. It's made at the time you choose (08:00 to start with) and a notification tells you if anything needs you. **Add to today's note** puts it in your daily note as a checklist. It also shows on the Home page.
- **Unsubscribe:** lists every newsletter, shop and app that emails you, busiest first, with how many you never opened. Pick them and press **Unsubscribe**: Orbit uses the list's one-click unsubscribe where it has one, otherwise sends the unsubscribe email from your Gmail, otherwise opens their unsubscribe page. It can archive or bin what they already sent, and it marks anyone who keeps emailing after you unsubscribed, so you can make a rule to bin them.
- **Sort rules:** rules like *from amazon → label Shopping, skip the inbox*, or *Promotions older than 30 days → Bin*. The editor shows which emails a rule would pick before you save it. Rules marked **Automatic** run every 30 minutes while Orbit is open.

It only ever reads who sent each email, the subject and Gmail's short preview, never the text. Nothing is deleted for good: the most it does is move email to Gmail's Bin, and starred emails are never binned. Your rules and the last summary are kept encrypted in `inbox-cleaner.bin` in the settings folder.

## Free up Google storage (add-on)

**Free up Google storage** (Add-ons → Files and downloads) is a tab along the top of the Email page. It finds what's filling your Google account. It uses your Google sign-in from **Settings → Calendar**. The first time, switch on the [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com) in the same Google project, press **Allow**, and tick the Drive box (and the Gmail box, to include email) on Google's page. Then press **Scan my Google storage**.

- **Overview:** how full the account is, split into Drive, the Drive bin, and Gmail with Photos (Google doesn't tell other apps how those two split), plus where you could save the most.
- **Gmail:** emails over 5 MB (over 2 MB if there are few), biggest first, with their attachments. **By sender** adds them up by who sent them, and **Older than a year** hides recent ones.
- **Drive:** your biggest files, **Duplicate copies** (files with exactly the same contents; Orbit keeps the original and ticks the extras with one button), **Videos**, and big files not changed in two years. Google Docs, Sheets and Slides take no space, so they aren't listed.
- **Photos:** since March 2025 Google doesn't let other apps look through Google Photos, so this opens Google's own clean-up page and the Google One storage manager, with tips.

Tick what goes and press **Move to bin**. Emails go to Gmail's bin and files to the Drive bin, and **Undo** puts the last lot back. The space only comes back once a bin is emptied: **Empty Drive bin** does that for Drive (after asking, and it can't be undone); Gmail empties its bin after 30 days, or open it from the page to empty it now. Orbit only reads names, sizes and dates, and uses your main Google account.

## Account finder (add-on)

The **Account finder** (Add-ons → Money and passwords) is a tab along the top of the Email page. It lists every website you've made an account on, found from your Gmail. It uses the Email page's Gmail connection and searches every Gmail account you've added there.

- Press **Find my accounts**. Orbit looks for the emails websites send when you have an account: welcomes, "verify your email", password resets, sign-in alerts and codes. It reads only each email's sender, subject and date, never what it says, and changes nothing in Gmail. A big inbox takes a minute or two; **Look again** searches again later.
- Each account shows when you **joined** (the welcome email) and when you last **heard from** it. Accounts with nothing for a year are marked **Unused** (the settings button at the top right changes that to 6 months, 2 or 3 years). Click an account to see the emails that show it; click one to open it in Email.
- **Known leaks** come from [Have I Been Pwned](https://haveibeenpwned.com/PwnedWebsites)'s public list of data breaches, matched by website. Each says what leaked and whether it touched you: if you joined *before* it happened your details were probably in it, if you joined *after* they weren't, and if Orbit only found later emails it says it can't tell. When passwords leaked it tells you to change that password (**Open Passwords** goes to your saved logins). The list is the same for everyone and nothing about you is sent to get it.
- **Exact leak check (optional):** with your own [Have I Been Pwned key](https://haveibeenpwned.com/API/Key) (a paid subscription), paste it in the settings and press **Check my addresses**. Orbit then asks Have I Been Pwned about your exact email addresses, so each leak says for certain whether you were in it, and leaks for websites it didn't find are listed underneath. Your addresses are only sent when you press Check, and **Forget key** removes the key and the results.
- **Closing an account:** **Open the delete page** goes straight to the website's own delete page when Orbit knows it (Facebook, Instagram, X, Reddit, Spotify, Dropbox, Steam, Microsoft and more), otherwise it searches for how to close it. **Ask them to delete my data** opens a ready-written email in Email asking them to delete your account and data under UK GDPR; add their privacy email address and send it yourself.
- Mark each account **Keep**, **To close**, **Closed** or **Not an account**. The tiles at the top and the tabs filter by them; **Unused** has **Mark all to close**. Closed and hidden accounts leave the main list.

Websites that never emailed you, or whose emails you've deleted, can't be found. What the page remembers (the accounts, your marks and your key) is encrypted on this computer.

## Steam refund window (add-on)

The **Steam refund window** page (Add-ons → Gaming) lists every game you've bought on Steam in the last 14 days that you've played for under 2 hours, which is what [Steam takes back for a refund](https://store.steampowered.com/steam_refunds/). The game that runs out first is at the top.

- The first time, press **Sign in to Steam** and sign in (or scan the code with the Steam app) in the window that opens. Orbit keeps that sign-in in its own storage, used for nothing else; the button at the top right signs out.
- Each game shows **how long is left to ask** (days and hours) and **how much play is left** before 2 hours. Its card turns yellow in the last day or the last 20 minutes of play.
- **Refund** opens Steam Support for that game, already signed in, where you pick *I would like a refund*. Orbit never asks for a refund, buys or changes anything by itself.
- Games played over 2 hours are listed underneath with **Ask anyway**, since Steam looks at every request.

Steam's purchase history only shows the day you bought something, so Orbit counts the 14 days from the start of that day: you may have a few hours more, never less. Time played comes from Steam's games list (every computer) and from Steam's files on this computer, whichever is higher. If Steam Community isn't signed in, the page says so with a **Sign in to Steam Community** link; until then time played comes from this computer only. Gifts show a **Gift** label: an unredeemed gift can be refunded by you, a redeemed one by the person you gave it to.

## Product key finder (add-on)

The **Product key finder** page (Add-ons → Your computer) finds the product keys on this PC so you can keep them before you reinstall Windows or move to a new PC. It's for Windows; Orbit only reads, changes nothing and sends nothing anywhere.

- **Windows**: the key Windows is using, checked against the last 5 characters Windows reports, and the key your PC maker saved in the firmware, if there is one. If Windows was activated by a digital licence, the key shown is Microsoft's general one for your edition (the same on every PC) and the page says so: you don't need a key, because reinstalling the same edition activates by itself.
- **Office**: Office 2010 and older keep the whole key, so it's shown. Office 2013 and newer only keep the last 5 characters on the PC; the whole key is in your Microsoft account under Services. Microsoft 365 needs no key: sign in after a reinstall.
- **Other apps and games**: keys and serials other apps keep in Windows' settings (the registry), like VMware or older EA games' CD keys. Some apps tie their key to your account, so check before you rely on one.

Keys are hidden until you press **Show keys**, and blurred in streamer mode. **Save** puts a key in your password vault (Ctrl+Alt+K; unlock it first), named like *Windows 11 Pro product key* with a note saying where it came from; **Save all in passwords** saves every key that isn't there yet. **Copy all as text** and **Save as a text file** give you a plain list; a text file isn't locked, so keep it somewhere safe. The keys are kept in memory only until Orbit closes.
## DLSS upgrader (add-on)

The **DLSS upgrader** page (Add-ons → Gaming) shows which version of NVIDIA DLSS every game on your PC ships with, and swaps in the newest one. Newer DLSS looks sharper, with less shimmer and ghosting, so you can use a faster DLSS mode and get more FPS. It needs Windows and an NVIDIA RTX graphics card.

- Orbit looks inside your Steam and Epic games for the three DLSS files: **Super Resolution** (upscaling), **Frame Generation** and **Ray Reconstruction**. For a game from somewhere else (GOG, EA, Ubisoft), press **Add a game** and pick its folder.
- **Newest DLSS** at the top shows the newest version of each part. Orbit checks [NVIDIA's own DLSS download](https://github.com/NVIDIA/DLSS) for it, and also uses a newer copy already inside one of your games. **Use a file I have** adds a DLSS file you downloaded yourself.
- **Upgrade** swaps the newest files into one game; **Upgrade all** does every game that needs it. Close the game first. Games in Program Files need permission, so Windows asks once.
- **Undo** puts the game's own files back exactly (Orbit keeps a copy of them). If a game update replaces the files, Orbit notices and the game shows up to upgrade again.
- Games with online anti-cheat (Easy Anti-Cheat, BattlEye and others) show a label. Orbit asks before upgrading them and leaves them out of Upgrade all: NVIDIA's files are signed and most games accept them, but a game that checks its own files could refuse to start.

Every file is checked to be signed by NVIDIA before it goes into a game, and nothing changes unless you press a button. To make a game use the newest DLSS *look* as well as the newest file, set **DLSS Override – Model presets** to **Latest** for it in the NVIDIA app. The **Turn on** link at the bottom switches on NVIDIA's DLSS indicator, which shows the DLSS version a game is really using in the corner of the screen.

## Best settings for your games (add-on)

The **Best game settings** page (Add-ons → Gaming, or Ctrl+K → "Best settings for your games") sets a game's graphics for your graphics card and monitor. The line at the top says what it's tuned for, like *NVIDIA GeForce RTX 5080 · 2560 × 1440 at 165 Hz*.

- Orbit finds the games it knows how to set: **Minecraft** (Java Edition), **Counter-Strike 2**, **Fortnite**, **Cyberpunk 2077**, **Factorio**, **Satisfactory**, **Clair Obscur: Expedition 33**, **Detroit: Become Human** (its frame rate cap), and **other Unreal Engine games** you have installed (Marvel Rivals, PUBG, Hogwarts Legacy and many more, including Game Pass copies). Settings folders left behind by games you uninstalled or test versions are left out, and each game shows its picture from the Games page. A game shows up once it has saved its own settings, so play it once first.
- Cyberpunk lists every option with the values it can take, so Orbit picks from the game's own list. On an RTX 40 or 50 card, Best looks turns on path tracing with DLSS Quality and frame generation.
- Telltale games (like The Walking Dead: The Telltale Definitive Series) keep their settings in a locked format Orbit can't safely change, so they aren't listed.
- Pick a game, then **Most FPS** (smoothest and quickest to react, while keeping things that help you see enemies, like player shadows in CS2) or **Best looks** (as good as it gets, with the frame cap just under your monitor's refresh rate so it stays smooth with G-Sync).
- Orbit shows every setting it would change, from what to what, and why. Nothing changes until you press **Apply**, and only those settings change: everything else in the game's file stays exactly as it was.
- A fast card keeps high textures even in Most FPS (they use video memory, not speed). CS2 players on a 4:3 resolution keep it.
- **What Orbit changed** lists every change. **Put back** returns the settings file exactly as it was before that change (Orbit keeps a copy every time).

Close the game first: games save their own settings when they close, which would undo the changes. Orbit refuses while it can see the game running.

## Strip photo info (add-on)

Photos carry hidden details: where they were taken (to within a few metres), the phone or camera and its serial number, the time, and sometimes your name or the apps you edited them with. The **Strip photo info** page (Add-ons → Files and downloads, or Ctrl+K → "Strip photo info") shows what's in yours and saves clean copies to send or post.

- **Drop photos or whole folders** on the page, or use **Pick photos** / **Pick a folder** (folders include the folders inside them). JPG, PNG, WebP, iPhone HEIC and AVIF photos all work.
- Each photo shows a one-line summary, with an orange **Location** tag if it says where it was taken. Click it to see every detail, grouped: where (with **See it on a map**), phone or camera, when, names and notes, apps and editing, and hidden extras such as a small copy of the photo from before it was cropped, extra pictures, or a motion photo's video clip.
- **Take out:** **Everything hidden**, or **Only the location** to keep the phone and time.
- **Save:** copies next to the originals (*beach (clean).jpg*), copies in one folder you pick, or **Replace the originals**, which asks first and moves the originals to the Recycle Bin.
- Press **Strip**. A cleaned photo shows **Show in File Explorer** and **Copy picture**, to paste it straight into Discord or a message.

The picture itself isn't re-saved, so it loses no quality and looks exactly the same, and it stays the right way up. Orbit reads each cleaned photo again before saving it, to check nothing was left. Everything happens on this computer. Signed "Content Credentials" (a label some cameras and apps add to say how a picture was made) are left in.

## Is it down? (add-on)

The **Is it down?** page (Add-ons → AI and the web) tells you whether Discord, Steam, Hypixel, Spotify, YouTube, Fortnite, Grok and other services, or any website you type, are down for everyone or just for you.

- Opening the page gives everything a quick look (from this PC and each service's status page) and puts a dot by each one. Click one, or type a name or website in the box, for a full check.
- A full check tries it **from your PC** (each part, like Steam's store, community and Web API, or Hypixel's game server with how many players are on), **from computers in five other countries** (using [check-host.net](https://check-host.net), which is sent the address), and reads **what the service says** on its official status page: which parts are broken, what it last posted and when the problem started.
- The verdict is one of *Up for everyone*, *Having problems*, *Down for maintenance*, *Down for everyone*, *Just you* (with what to try, like flushing the DNS) or *Your internet is down*.
- **How long it's been out** comes from the status page when there's a problem posted there; otherwise from the first failed check Orbit saw in a row. Checks from the last 48 hours are kept.
- **Tell me when it's back** checks once a minute (from your PC and the status page only) and pops up a notification the moment it works again. It stops after 12 hours.
- Websites you type stay on the list; hover one and press × to take it off. Nothing is checked in the background unless you ask Orbit to tell you when something's back.

## Weather

The **Home** page shows the weather where you are: what it's like now, today's high and low, the chance of rain, and the week ahead. The first time, type your town (or postcode) in the Weather box and pick it from the list; *Change town* switches it later.

The calendar shows the forecast too, for the next two weeks: a small picture and the high on each day, and beside anything that sounds like it's outside (a walk, football, a BBQ, parkrun, the beach… or anything with "outside" or "outdoor" in it), the forecast for the hour it starts. Hover for the details.

The forecast comes from [Open-Meteo](https://open-meteo.com), which is free and needs no account. It's checked every half hour while it's on screen, and the last one is kept (in `weather.json` in the settings folder) so it still shows when you're offline. Turn either part off in **Settings → Calendar → Weather**.

## Capture

Everything that grabs your screen is on one page: **Capture**, in the Tools menu (or Ctrl+K → *Open Capture*). It has three parts across the top:

- **Snip**: *Snip text* (Screen snip) reads the words in a box you drag, so you can copy, translate, save or ask about them. *Snip a picture* copies the box as a picture, ready to paste anywhere, and saves it in Pictures › Screenshots unless you turn that off. *In 5 seconds* gives you time to open a menu first.
- **Clips**: instant replay's switch, every clip and recording, and the clip editor.
- **Studio**: record your screen, webcam or a voiceover, or go live.

**Save replay** sits at the top right of every part, so the last few seconds are one click away. The five tools aren't listed on their own any more: searching for *snip*, *clips*, *replay* or *studio* finds Capture, and any of them you'd pinned to the top bar, dock or radial menu shows as one Capture button. The shortcuts haven't changed. Each part shows only if its add-on (Screen snip, Clips or Studio) is added.

## Streamer mode

For sharing your screen with friends or on a stream. Turn it on with the eye at the top, **Ctrl+Alt+B**, or **Settings → Appearance → Streamer mode**; a red **LIVE** badge in the corner shows it's on (click it to turn it off).

While it's on, private things are blurred until you click them: your weather town, email senders, subjects and the email you're reading, money amounts and the Money page, your saved logins (the password vault also locks), WhatsApp and Discord, calendar events, note names in the file list, tabs and recent notes, and the notes folder's path. Clicking something blurred only shows it, so you never open an email or a note by accident; click again to open it. Notes you open stay covered until you press **Show note**, and close the tab to hide it again. Reminder pop-ups just say "Reminder", and WhatsApp and Discord can't pop up notifications.

Turning streamer mode off and on again hides everything again. Whether notes and note names are hidden can be changed in Settings.

## Music

**Music** (Ctrl+K → *Open the Music page*, or the Music button on the bar) is your own songs as a full music app: songs, albums, artists, liked songs, playlists, history and listening stats, with what's playing and Up next on the right and the controls along the bottom. Along the bottom bar there's also:

- A **sleep timer** (the moon): pauses the music after 15 minutes to 1.5 hours, or at the end of the song.
- **Sound**: crossfade, equaliser and visualiser, and more (below). **Phone remote**: control the music from your phone.
- **Full screen** Now playing, with lyrics.
- **Floating mini player** (the picture-in-picture button, or Ctrl+K → *Music: floating mini player*): a small window with the song, play/pause and skip that stays on top of your other apps.

In **Sound** there's also:

- **Match the beat** (with crossfade on): the next song is nudged to the same tempo and comes in on the beat, like a DJ mix, then eases back to its own speed. Each song's tempo is worked out the first time it plays near a change. Songs with no clear beat, or tempos more than about 8% apart (or double or half), just fade as normal.
- **Speed**: play songs from half speed to double, without the pitch changing.
- **Headphone tuning**: search for your headphones (thousands of models, measured by [AutoEq](https://github.com/jaakkopasanen/AutoEq)) and Orbit corrects their sound before your equaliser.
- **Separate sound for each output**: speakers and each pair of headphones remember their own equaliser and headphone tuning, and switch when you plug in.
- **Smarter shuffle**: never the same artist twice in a row, and songs you've heard in the last few days come later.
- **Endless play**: when Up next runs out, songs from your music like the last one keep it going (repeat turns it off).
- **Smooth pause**: pausing and playing fade quickly instead of cutting.
- **Stop when headphones are unplugged**: unplugging headphones or a Bluetooth headset disconnecting pauses the music, and it stays paused until you press play. (Some Windows computers use one sound device for both the headphone socket and the speakers, so unplugging can't be noticed there.)

**What's this song?** (on the left of the Music page, Ctrl+K, or its own shortcut) listens to a video, game or stream and tells you the song.

**Internet radio** (Ctrl+K → *Internet radio*, All features, or *Internet radio* on the left of the Music page) plays thousands of live stations: BBC Radio 1, Capital, Heart, talkSPORT and stations from any country. Search by name, pick a country or genre, or browse what's popular in the UK. Stations play through the music player, so the equaliser, visualiser, mini player, sleep timer and media keys all work, and most show the song that's on. Press the heart to keep a station in *Your favourites* (drag them into the order you like); the skip buttons and media keys then flick between your favourites like presets. Pausing and playing again picks the station up live. Station details come from the free [Radio Browser](https://www.radio-browser.info) directory.

Elsewhere:

- **Keyboard media keys**: play/pause, next and previous on your keyboard control your music, even when another app is in front.
- **Add to note** (Ctrl+K → *Music: add the song playing to this note*): puts the song that's playing into the note you're writing, as a card with its picture. Click the card to play the song.
- A **"Now playing" pop-up** in the top corner when the next song starts (click it to open Music). Turn it off in Settings → Music.
- The Home page's **Now playing** box shows what's playing, Spotify included, with play/pause, skip, shuffle, repeat and volume. Ctrl+K also has *Music: play / pause*, *next* and *previous*, which you can give your own keys in Settings → Shortcuts.

### Spotify

**On a Mac it works straight away** with the Spotify app (free or Premium), no sign-in. The first time, macOS asks whether Orbit may control Spotify: press **OK**. (If you pressed *Don't Allow*, turn it back on in *System Settings → Privacy & Security → Automation*.) Spotify then shows in the Home page's Now playing box and answers your media keys.

**Connect your Spotify account** (Settings → Music) to control Spotify on your phone, speakers or a Windows PC, and to **♥ like** songs. Spotify only allows this for Premium accounts, and you make a free developer app on Spotify's site once (about 3 minutes):

1. Open the [Spotify developer dashboard](https://developer.spotify.com/dashboard) and log in with your Spotify account.
2. Press **Create app**, give it any name and description.
3. Under **Redirect URIs**, add exactly `http://127.0.0.1:43117/callback`.
4. Tick **Web API**, accept the terms and **Save**.
5. Copy the **Client ID** into Settings → Music and press **Connect Spotify**, then **Agree** in your browser.

There's no secret to copy. The sign-in is stored encrypted, like the Google one, in `spotify.json` in the settings folder. If Spotify says your account isn't allowed, add your Spotify email under **User Management** in the developer app. If you connected before liking, Recent and playlist editing were added, Settings → Music asks you to connect once more (Disconnect, then Connect) so Orbit gets permission for them.

### Your own music files

**Music** plays music files on your computer (MP3, M4A, FLAC, WAV, OGG), with no Spotify or account needed. The first time, press **Choose music folder**. Orbit reads each song's name, artist, album and picture from the file (or from its name, like `01 - Artist - Title.mp3`). Find songs by typing, press one to play it and the rest of the list after it, or shuffle them. A **visualiser** shows moving bars to the music in the full-screen and mini players (switch it off in Sound or Settings → Music; Spotify doesn't let other apps see its sound, so it's only for your own files). Playing something on Spotify stops your music. The folder you chose and what was read from your files are kept in `local-music.json` in the settings folder, so only new or changed files are read again (press ↻ to look for new ones).

## The AI page

AI chat, Ask everything, Ask your PC, the Errand runner, AI helpers, Claude, Grok and the offline AI are all on one page: **AI** in All features (or Ctrl+K → *AI*). AI chat, Grok and the others aren't listed on their own any more, and buttons you had pinned for them are now one **AI** button. Two choices along the top pick what shows:

- **Can see:** *Just chat* (only what you type), *Your notes* (Ask everything: your notes, and your email, calendar and money if you let it), *Your files* (Ask your PC), *The web* (the Errand runner) or *Your helpers* (your own AI helpers, below).
- **Answers:** *Claude*, *Grok* or the *Offline AI*.

Some go together only one way: your files are only ever read by the offline AI, jobs on the web and your helpers need Claude, and Grok runs in its own website so it can only chat. Picking one of those moves the other choice to match, and a line under the choices says why. For chats and notes, Claude or the offline AI is the same setting as *Which AI to use* in Settings. With Claude and *Just chat*, tick **claude.ai website** to use the real claude.ai (your Claude account and projects) instead of the chat built into Orbit. Grok and claude.ai can still float over your notes; the page then has a **Bring it back here** button. Each choice only shows when its add-on is added, and the old menu items, shortcuts and pinned buttons for each part open this page set up for it.

### Your own AI helpers

Pick **Your helpers** on the AI page to make your own AI helpers. Each one has a name, an emoji, your own instructions, and the parts of Orbit it's allowed to use. Then you chat with it, and it uses those tools to look things up and get things done.

- **Start** from a ready-made helper (Week planner, Money coach, Study buddy, DJ) or from scratch, and change anything.
- **Instructions** are in your own words: what it's for, how it should talk, what it should check first.
- **What it can use in Orbit** lists every tool by part of Orbit (Notes, Calendar, Money, Music and so on), the same tools Claude Desktop gets. Tick the ones it may use; it can't touch anything else. Tools marked *Changes things* add, change, delete or play something.
- **Ask me before it changes anything** is on unless you switch it off: anything marked *Changes things* waits for you to press **Allow**. Reading never asks.
- Each step it takes shows in the chat; click one to see what Orbit told it. Chats are kept per helper, on this computer (`ai-helpers.json` in the settings folder).

Helpers use Claude online with your Anthropic API key, because the offline AI can't use tools. Nothing is sent until you send a message, and a message can use at most 25 tools before it stops and waits for you, so a helper can't run up your bill.

## AI helper (optional)

Orbit can use Claude, made by Anthropic, to help with your notes. It's off until you add your own Anthropic API key in **Settings → AI helper** (sign up at [console.anthropic.com](https://console.anthropic.com/settings/keys), add a little credit, create a key, paste it in). Anthropic bills your account directly, usually a cent or two each time.

- **Summarise** (hover over a note → *Summarise*): a short summary you can add to the top of the note or copy.
- **Tidy up** (hover over a note → *Tidy up*, or ✨ in quick capture): fixes typos and adds headings, bullets and checkboxes. You see the result first, and Ctrl+Z (or ↶ in quick capture) undoes it.
- **Ask my notes** (Ctrl+K → *AI helper: ask my notes*): ask a question in your own words; Claude answers from the notes that best match it, with links to them.
- **Chat** (the speech bubble at the top, or Ctrl+K → *AI helper: chat with Claude*): ask Claude anything, like a normal chat. Your chats are listed on the side so you can go back to one, rename or delete it, and any chat can be saved as a note. Chats are kept in `ai-chats.json` in the settings folder, on this computer only. Chat doesn't see your notes.

Nothing is sent unless you press one of these. Then only what's needed goes to Anthropic: the note you're working on, for a question the best-matching notes, or in Chat the conversation so far. Locked notes are never sent. The key is stored encrypted, like calendar sign-ins, in `ai.json` in the settings folder.

### Offline AI (optional download)

The AI helper can also run on your own computer, with no internet and nothing sent anywhere. It isn't installed with Orbit: get it from **Settings → AI helper → Offline AI** (or *Offline AI* in the launcher). Pick a model (**Smart**, Qwen3 14B, about 9 GB, for graphics cards with 12 GB or more; or **Quick**, Qwen3 8B, about 5 GB) and press **Download**. It downloads the [llama.cpp](https://github.com/ggml-org/llama.cpp) engine (the NVIDIA CUDA build on Windows with an NVIDIA card, Vulkan for other cards, Metal on Apple Silicon Macs) and the model from Hugging Face, checks both against the SHA-256 their site publishes, and keeps them in `local-ai` in the settings folder. A paused download carries on where it stopped. **Remove** deletes it all.

- Under **Which AI to use**, pick the offline AI or Claude for summaries, tidy-ups, Ask everything, Chat and Ctrl+K's sentence reader. Reading handwriting in sketches always uses Claude.
- An offline answer says so, with an **Ask Claude online** button. When the offline AI thinks a question is too hard for it, it says so and the button stands out. Orbit never goes online by itself.
- **Money:** when you import a statement, *Sort them* puts each payment in a category with the offline AI (shops you've picked a category for before keep it). *Ask about your money* on the Money page answers privately with the offline AI. Bank details never leave the computer.
- **Dictionary:** right-click a word → *Meaning*, then *Explain it as it's used here* for what it means in that sentence.
- It's loaded into the graphics card only when something asks it a question, and unloaded after 10 quiet minutes (or with *Unload now*). While a game from the Games page is running it stays unloaded, so the game gets the whole card (switch that off in Settings if you like).

## Claude Desktop (optional)

Ask the Claude Desktop app about what's in Orbit, instead of copying and pasting. For example: "look at the error in App Studio", "what have I got on this week?", "find my notes about the trip and sum them up", "make flashcards from my History notes", "which drive is nearly full?" or "skip this song". It uses your normal Claude plan, so there's no API key and nothing extra to pay.

**Setting it up:** in **Settings → AI helper → Claude Desktop**, switch on **Let Claude Desktop see Orbit**, press **Connect to Claude Desktop**, then quit Claude Desktop completely and open it again. Orbit shows up in its connectors. Orbit needs to be open while you use it. If Orbit can't change Claude Desktop's settings for you, it shows the text to paste and where (in Claude Desktop: Settings → Developer → Edit Config). It only works in the Claude Desktop app on the same computer, not on claude.ai in a browser or in Orbit's own Claude tab.

**What Claude can see** (each part has its own switch):

- **App Studio:** the last 20 problems (failed checks before a release, failing tests, a release or fix that didn't work, GitHub's build failing, git trouble), each with the app, when, which step failed and everything git or npm said. They're kept in `app-studio-errors.json` in the settings folder, so they're still there after a restart. Claude can also ask what the release helper says about an app now (and whether its release has built yet), read the Ideas & bugs board, add a card, move, change or delete a card or link the pull request that fixed it, list pull requests, releases and bug reports, close a bug report, run an app's tests, get the latest code, check its packages, and merge or close a pull request (Orbit asks you first).
- **Orbit:** search, read, open, make, change, rename, move, copy and delete notes; read and add to daily notes; add under a heading; list and tick tasks; tags, links and new folders; show a note as a mind map, read a map as an outline, or make a new mind map from an outline. Changes can be undone with Ctrl+Z, and deleted notes go to Orbit's bin.
- **Calendar, reminders and weather:** a morning briefing ("good morning": today, tasks due, reminders, the weather, countdowns, money this week and what's playing); finding free time to plan your week; reminders that pop up at a time; the weather; what's coming up (including connected Google calendars); adding events (repeating ones too, and into a Google calendar Orbit may change); moving, renaming and deleting events (one day of a repeat, or all of it); ticking dated tasks; and reading, adding, changing and deleting countdowns (Claude asks for the date if you didn't say it).
- **World clocks:** the time anywhere, converting a time between places, when it's a good time to message a friend, and adding, renaming, reordering and removing clocks.
- **Money:** spending, budgets, savings goals and repeating payments, and changing them: add, find, change and delete entries, set budgets, add categories, savings goals, who owes who and paying back, subscriptions, and balances; a weekly check-in; splitting a bill with friends; reading a receipt photo or a bank statement (CSV or PDF) and adding what's new (Orbit asks you first). Ctrl+Z undoes changes.
- **Flashcards:** your cards, which ones you keep getting wrong, and adding new ones to a note.
- **Files and downloads:** colour-tagged files, Whole PC search, the download manager, how full the drives are, finding screenshots ("the screenshot of the error from yesterday") and reading the words in them, and converting files (pictures, sound, video and documents), each saved beside the original.
- **Music:** what's playing, play, pause and skip; play a song, a playlist, or a playlist starting from one song, with shuffle and loop ("play X on loop"); songs that match (like "chill"); make playlists and add songs; suggest songs like a playlist's; download a song from YouTube into your music (with its details and cover) and add it to a playlist; take songs out of a playlist, move them, rename or delete a playlist; see and change Up next; volume, jumping to a point in a song and the sleep timer; like, rate and tag songs; fix a song's title, artist, album, year or genre; your most played songs; and delete songs (Orbit asks you first). Also music for a mood ("an hour of something chill", saved as a playlist if you like), a DJ that fills Up next with songs that go with what's playing, and routines like "gym" or "bedtime" (playlist, shuffle, volume, sleep timer) that can start by themselves at a time while Orbit is open. Orbit only picks a song when the title (and the artist, if given) really match, so it won't add a different song with a similar name.
- **Videos:** find videos in your notes folder and play them, including TV shows saved as episodes ("play Breaking Bad" carries on where you're up to, "play season 2 episode 3", "next episode"); Up next; what you've watched; and play, pause, skip, jump, speed, volume and full screen.
- **Task manager:** what's running and how busy the computer is, and closing a stuck program (Orbit asks you first).
- **Home page, themes and focus:** arrange, hide and show the Home page's boxes; switch theme or accent; make a theme from one colour (with a picture behind every page, from a file or the web); and focus mode: a study timer with rounds and breaks that holds Orbit's pop-ups and reminders, with zen mode and music if you like.
- **Games and comics:** your games and time played, starting a game, mini game scores and opening one, and comics (what you're up to, opening one, or the next issue).
- **Discord:** who's in your call and talking, mute and deafen, someone's volume, leaving, past calls and call notes.
- **Phone:** send a note, file or link to your phone (Orbit shows the code to scan), and alerts on your paired phone.
- **Web, wikis and dictionary:** open a site in Orbit's browser, your history and bookmarks, search, read and ask your downloaded wikis, and look up a word.
- **Clipboard history:** off until you switch it on. Remembers the text you copy (the last 50, only until Orbit closes; never passwords or anything that looks like a key) so Claude can find it, and can copy text for you.
- **Any page:** Claude can always open one of Orbit's pages, like the Calendar or Money.
- **Email:** off until you switch it on. Search and read your emails.

**Safety:** it's off until you switch it on. Only this computer can reach it (it listens on 127.0.0.1, never on the Wi-Fi), and every request needs a secret code that's stored encrypted, like the other sign-ins, in `settings.json`. Claude Desktop keeps a copy in its own settings file. **New secret code** makes a new one, so the old one stops working. Passwords, locked notes and anything in a locked folder are never shared, and anything that looks like a password, token or key is blanked out before it leaves Orbit. Claude can only change the things listed above; everything else it can only read.

**How it works:** Claude Desktop starts its connectors as a program, so Orbit gives it a tiny bridge script (`claude-desktop-bridge.cjs` in the settings folder). The bridge runs with Orbit's own program acting as Node, so nothing needs installing, and it passes messages to Orbit's MCP server (src/main/claudeDesktop.ts, tools in src/main/claudeTools.ts).

## Themes from a file

Besides the built-in themes, Orbit can wear themes that don't come with the app. A theme file (`.notestheme`) can change the colours, fonts, the pictures behind each part of the app, the loading screen, the icon on starred notes and the app icon. In **Settings → Appearance**, press **Import a theme…** and pick the file; it shows up with the other themes. Hover over it and press **×** to remove it. Importing a newer copy of the same theme replaces the old one.

A theme file only holds looks (colours, pictures, fonts and a few words), never code, so a theme someone sends you can't do anything harmful. Its own app icon is used while the theme is on, unless you turn off **Use a theme's own icon**.

**Making one:** a theme is a folder with a `theme.json` and its pictures and fonts. src/shared/themePack.ts describes every field and which parts of the app can have a picture. Pack the folder into a theme file with `npm run pack-theme -- path/to/folder`.

## Send to phone

Right-click a note or file in the sidebar → **Send to phone…**, or press the phone button in a web tab. A QR code appears; point your phone's camera at it and tap the link. The file downloads (or the web page opens) straight from this computer over your Wi-Fi: nothing to install on the phone, no account, and nothing goes through the internet. The phone needs to be on the same Wi-Fi. Each code stops working after 10 minutes, or when you close it. The first time, Windows or macOS asks whether Orbit may accept incoming connections: allow it on private networks.

## Your phone and Orbit

Everything for your phone and your other computer is on the **Devices** page: connecting your phone, the phone webcam, and (with a Mac paired under Two computers) using the Mac as a second screen or seeing and using it in a window. Press the phone button at the top (or Ctrl+K → *Devices*) and scan the code with your phone's camera. Your phone gets a page with:

- **Send**: photos, videos and files go into the note you have open (or the attachments folder).
- **Clipboard**: see what's copied on the computer and copy it to the phone, or paste something on the phone and send it to the computer's clipboard.
- **Remote**: play/pause and skip music.
- **Touchpad**: drag to move the pointer, tap to click, two fingers to right-click or scroll, and type on the computer from the phone's keyboard. On a Mac, allow Orbit under System Settings → Privacy & Security → Accessibility the first time.
- **Talk**: tap the microphone on the phone's keyboard and talk; the words appear in the open note as you speak.
- **Scan**: take a photo of a page, drag the corners onto it, and it's straightened and cleaned up into the open note. **Add receipt to Money** reads the shop, total and date and adds it as spending.

On an iPhone, tap Share → **Add to Home Screen** to keep the page: it reconnects by itself whenever Orbit is open. **New code** or **Forget phone** in the same window stops the old one working. Everything goes over your own Wi-Fi, never the internet, so anyone on the same Wi-Fi who had the code could use it: only pair on networks you trust.

**Wi-Fi for guests** (Ctrl+K → *Phone: Wi-Fi QR code for guests*) shows a code guests scan to join your Wi-Fi without typing the password. Orbit fills in the network and password (a Mac asks for your Keychain first); you can change them.


## One mouse, two computers

Use one mouse and keyboard on a Windows PC and a Mac side by side, both running Orbit on the same Wi-Fi. Turn on **Settings → Two computers → Share mouse and keyboard** on both, press **Pair** next to the other computer, and check the same 6-digit code shows on both screens. Then say which side the other computer is on.

- **Push the pointer off that edge** of the screen and it carries on onto the other computer, with the keyboard. Push it back to come home. **Ctrl+Alt+Esc** (⌃⌥Esc on a Mac) brings it straight back, and so does touching the other computer's own mouse or trackpad.
- **Copy on one, paste on the other**: text, formatted text and pictures go across with the pointer. Passwords copied from the vault stay put.
- **Drag a file or folder to the edge** and drop it on the strip that appears: it goes to the other computer's Downloads.
- **Ctrl works as ⌘ on the Mac** (so Ctrl+C, Ctrl+V and Ctrl+Z work the same on both); you can turn this off in the Mac's Orbit settings.
- On a Mac, allow Orbit under System Settings → Privacy & Security → **Accessibility** so the PC's mouse can work there, and allow it on the local network when asked. Windows asks once whether Orbit may accept connections: allow it on private networks.
- Everything goes straight between the two computers over your Wi-Fi, encrypted with keys only they know (what you type is passwords too). Nothing goes through the internet.
## Big file sender

Send huge files or whole folders (a game folder, a long recording) to a friend's computer anywhere, with no size limit. Open **Big file sender** (Ctrl+K → "Big file sender"), drop the files on **Send**, and you get a code like `4821-tiger-piano-river`. Your friend types it under **Get** in their Orbit, sees who it's from and how big it is, and presses **Accept** (it saves in Downloads, or wherever they choose).

- The files go straight from your computer to theirs (over your home network if you're on the same Wi-Fi). If a router or school Wi-Fi blocks that, they go through a relay instead. Either way they're locked end to end: only the computer with the code can open them.
- If the connection drops, it carries on where it stopped. If Orbit closes part-way, press **Carry on** on both computers.
- Your computer won't go to sleep while it's sending. Orbit checks there's enough space first, and warns your friend if the send includes programs (.exe and so on).
- A code works once. Your friend has a day to type it in; once they accept, it takes as long as it needs. If someone types a wrong code three times, that code stops working.
- **Google Drive link**, for a friend without Orbit: Orbit uploads to your Google Drive and gives you a normal link (anyone with it can download). It's taken off your Drive after 7 days, or press ✕ to remove it sooner. It uses the Google sign-in from Settings → Calendar; also switch on the **Google Drive API** in the same Google Cloud project. Free Drive space is 15 GB.

Sending with a code needs a small free "intro server" that introduces the two computers (it never sees the files). Orbit sets it up for you on a free Cloudflare account: open Big file sender and follow **Set up sending with a code** (only one of you needs to; the other pastes the address it gives). To do it by hand instead, see server/file-sender/README.md.

## Decide for me

Can't pick? Open **Decide for me** (Ctrl+K → "Decide for me"). It's an add-on: add it from the Add-ons page first.

- **Spinner wheel**: type what's on the wheel, one per line, and press **Spin**. **Take it off and spin again** removes the winner and spins what's left, handy for picking an order.
- **Saved wheels**: give a wheel a name and press **Save wheel**. Your wheels are chips at the top, one click to open. Orbit starts you with "What game tonight" and "Who picks the film"; change or delete them as you like. They're kept in your notes folder (`.notesapp/decide.json`), so they sync with it.
- **Dice**: roll 1 to 6 dice with 4, 6, 8, 10, 12 or 20 sides. It shows the total and your last few rolls.
- **Coin flip**: heads or tails, with a running count.
- **Team maker**: put in everyone's names (or **Use names from a wheel**), pick **Number of teams** or **People per team**, and press **Make teams**. Sizes never differ by more than one. **Shuffle again** if you don't like them, and **Copy teams** to paste into Discord.

Spins, rolls and flips follow Settings → Appearance → Motion (quicker on Subtle, instant on Off).

## QR codes

Open **QR codes** (Ctrl+K → "QR codes") to make a code for your phone to scan, or to read one.

- **Make a code**: pick **Link**, **Text**, **Contact** or **File**. The code shows as you type. Under **Colours and style** you can change its colours or use round dots (Orbit warns you if the colours are too close for a phone to read). **Copy picture** puts it on the clipboard; **PNG** and **SVG** save it (SVG stays sharp at any size, for printing).
- **Contact** makes a contact card: scanning it offers to save the person in the phone's Contacts.
- **File** puts the file on this computer's Wi-Fi: scan the code and tap Download on the phone. The phone needs to be on the same Wi-Fi. Nothing is uploaded anywhere, and the code stops working after 30 minutes or when you close the page. Orbit tells you when the phone has downloaded it.
- **Read one on screen** (or Ctrl+K → "Read a QR code on screen"): drag a box round a QR code anywhere on your screen, in a stream, a website or a Discord message. Orbit shows what's in it; for a link it shows the real website first, then **Open link** (it opens where Settings → Web browser → *Open links in* says).
- **Read a code** also takes a picture or screenshot (**Open a picture**, **Paste**, or drop it on the page). Wi-Fi codes show the network and password to copy, contact codes can be saved as a .vcf card, and 2FA set-up codes point you to the Security centre. The codes you've read are listed, newest first.

## Files tab: Whole PC search, colour tags and favourites

**Open any file.** The Files tab shows files you don't have the app for, without that app. Click one to see it in the preview on the right; double-click it (or press **Full size**) to see it over the whole window, and Esc to close. Each has quick edits where they make sense, saved as a new file next to the original (nothing is ever changed):

- **Photoshop** (.psd, .psb): the finished picture and every layer (folders, hidden ones and all). *Save as PNG* or *JPG*, or save one layer on its own (hover over it in the list). If the file was saved without "Maximize compatibility", Photoshop's small preview shows instead.
- **3D models** (.stl, .obj, .glb, .gltf, .ply, .fbx, .3mf): drag to spin, scroll to zoom, right-drag to move, with a wireframe view and its size. *Save picture*, *Save as STL* (for 3D printing) or *Save as GLB*. An OBJ's colours and textures (its .mtl) and a .gltf's .bin and pictures are read from the same folder.
- **Word** (.docx): the document as it looks. *Save as PDF*, or *Make it a note* to change it.
- **PowerPoint** (.pptx): every slide with its text and pictures, and the speaker notes. *Save as PDF*, or *Make it a note* with every slide's words. Animations, charts and SmartArt aren't shown.
- **Fonts** (.ttf, .otf, .woff, .woff2): type your own text to try it at five sizes, and see every character. *Install* puts a .ttf or .otf in your own fonts (no admin needed); apps that are open see it once you restart them.
- **E-books** (.epub): a reader with the contents, bigger or smaller text, and it remembers your place. Books locked to another reader (DRM) can't be opened.
- **iPhone photos** (.heic): *Save as JPG* or *PNG* so they open anywhere.

Right-click any of these in File Explorer → **Open in Orbit** (on a Mac, Open With → Orbit) to open it straight to full size.

**Whole PC search.** In the Files tab, pick **Whole PC** next to the search box (or Ctrl+K → "Search the whole PC") and results show as you type, from every drive, like the Everything app. Orbit keeps a list of every file *name* (never what's in the files) in `file-index.json.gz` in the settings folder. The first time, it takes a minute or two to walk the drives in the background; after that the saved list answers straight away at launch, files you make, rename or delete show up within a couple of seconds, and the drives are walked again quietly at each launch to catch anything missed while Orbit was closed. System folders and app clutter are left out (Windows, ProgramData, AppData, `~/Library`, `node_modules`, caches and dot folders). On a Mac the list covers your home folder, Applications and other drives, and Spotlight's results are added in too. On Windows, if you have [Everything](https://www.voidtools.com/) with its command-line helper `es.exe` installed in its folder, its results are added in as well. **Subfolders** search uses the same list when it can, so it's instant too. Turn it off in **Settings → Files → Whole PC search**.

**Folder sizes.** Folders show their total size in the size column, like files do (no more Properties). Sizes are added up in the background, the folders on screen first, and *Biggest first* sorts folders by size too. The preview shows how many files and folders are inside. Refresh (F5) counts again.

**Recycle Bin.** *Recycle Bin* (*Bin* on a Mac) in the Files sidebar shows what's in it, with where each thing was and when it was deleted. *Put back* returns it to where it was, *Delete for good* removes it, and *Empty Recycle Bin* clears the lot (each asks first). Drop files on it to delete them. On a Mac, macOS only lets apps look in the Bin with Full Disk Access (Orbit shows a button for that setting), and Put Back for things deleted outside Orbit is done in Finder.

**Colour tags.** Right-click any file or folder and click a colour, or press **Alt+1** to **Alt+7** (Alt+0 takes them off). Tagged items get a coloured dot, and a tagged folder's icon takes the colour. Click a tag under **Tags** in the Files sidebar to see everything with it, wherever it is; right-click a tag to give it a name ("School", "Urgent"). Tags follow a file when Orbit renames or moves it, and copies keep them.

**Favourite folders.** Press the ☆ at the top right of a folder (or right-click a folder → *Add to favourites*) to keep it under **Favourites** at the top of the Files sidebar. Right-click a favourite to move it up or down. Folders you'd pinned before are now favourites.

## Cloud drives

The **Cloud drives** add-on (Add-ons → Files and downloads) puts **Google Drive**, **OneDrive** and **Dropbox** in the Files tab's sidebar, under *Cloud drives*, like normal folders. Orbit talks to each one directly, so you don't need their desktop apps. Each shows how full it is.

- **Browse** folders with the breadcrumbs at the top, Backspace to go up, search the folder you're in, and sort by name, date or size, in a list or as pictures.
- **Preview** pictures, videos, music, PDFs and text files on the right (Orbit downloads a copy to show it; files over 25 MB wait until you press *Preview*). **Open** (or double-click) downloads a fresh copy and opens it in its own app, asking first like the rest of the Files tab. Changes you make to that copy aren't sent back: upload it again to replace it. Google Docs, Sheets and Slides and OneNote notebooks open on the web.
- **Upload**: press *Upload*, or drop files or whole folders onto the list or onto a folder in it, from File Explorer / Finder or from another Files tab. A bar shows how far it's got. Nothing is overwritten: a name that's taken gets " (2)".
- **Download**: *Download…* asks where to save, or drag files out of the cloud drive onto a Files tab open beside it (Columns button) or onto a folder there.
- **Tidy up**: *New folder*, *Rename* (F2), *Cut* and *Paste* (Ctrl+X, Ctrl+V) or drag onto a folder to move, and *Delete*, which sends things to that service's own bin so you can get them back on its website.

**Connecting.** *Google Drive* uses the Google sign-in from **Settings → Calendar**: press *Connect Google Drive* and tick the Drive box (the same permission Free up Google storage asks for). The Google Drive API has to be turned on in your Google project once; the page links to it. *OneDrive* and *Dropbox* each need a free app key you make once, and the page walks you through it:

- **OneDrive**: on Microsoft Entra → App registrations → New registration, pick "Accounts in any organizational directory and personal Microsoft accounts", add the redirect URI `http://localhost` as *Public client/native*, and paste the **Application (client) ID**.
- **Dropbox**: on the Dropbox App Console, make a *Scoped access*, *Full Dropbox* app, tick `files.metadata.write`, `files.content.write` and `files.content.read` on the Permissions tab, add `http://127.0.0.1:53682/` under Redirect URIs, and paste the **App key**.

Then press *Connect*: you sign in in your browser and come back to Orbit. The sign-in is saved encrypted on this computer, with no app secret and never your password. Right-click OneDrive or Dropbox in the sidebar to disconnect.

## Folder colours

The **Folder colours** add-on (Add-ons → Your computer, or *Folder colours* in the command palette) gives any folder its own colour and icon, and it shows in **File Explorer** (or **Finder** on a Mac) as well as in Orbit.

- **Pick a folder** (or drop one on the page), then choose a **colour** (twelve ready-made ones, or the dropper for any colour) and a **symbol**: school, books, games, mods (a pickaxe), music, films, code, money and about forty more. Type in the search box to find one. A big preview shows how it'll look, with the small sizes File Explorer uses beside it.
- **Your own picture**: *Use a picture…* takes a PNG, JPG, GIF, WebP or ICO, like a game's logo for its mods folder. Put it *on the folder*, or make it the *whole icon*.
- **Colour this folder** puts it on. **Back to normal** takes it off again, and any icon the folder had before (like Documents' own) comes back.
- **In the Files tab**: right-click a folder for a row of colours (one click colours it, keeping its symbol), *Folder colour and icon…* to open the page with that folder, and *Folder back to normal*. Coloured folders show with their own icon in the Files tab too.
- **File Explorer's right-click menu** (Windows): turn on *In File Explorer's right-click menu* on the page, then right-click any folder → **Folder colour** → pick a colour. It's put on straight away without opening Orbit. *More colours and icons…* opens the page with that folder. On Windows 11 it's under *Show more options*. Removing the add-on (or uninstalling Orbit) takes the menu away again. Test copies of Orbit leave the menu alone.

How it works: on Windows, the icon is saved inside the folder as a hidden `orbit-folder-colour-….ico` file, and the folder's hidden `desktop.ini` points at it by name, so the colour stays when the folder is moved or copied to another drive or PC. Orbit only changes the icon lines in `desktop.ini` and keeps everything else in it. On a Mac, the picture is set as the folder's custom icon, like *Get Info → paste*. Drives and system folders (Windows, Program Files, AppData, /System…) are left alone. The list of coloured folders is kept in `folder-colours.json` in the settings folder.

## Security centre

The **Security centre** add-on (Add-ons → Your computer, or *Security centre* in the command palette) keeps your computer's safety in one place:

- **Check-up**: whether virus protection (Microsoft Defender or your own antivirus), the firewall, drive encryption (BitLocker / FileVault), User Account Control or Gatekeeper, and updates are on, with a button to the right system setting for anything that isn't. On Windows it can also ask Defender for a quick virus scan.
- **Leaked passwords**: checks every login saved in Passwords (unlock it first), or any password you type, against [Have I Been Pwned](https://haveibeenpwned.com/Passwords)'s billions of leaked passwords. Your passwords never leave the computer: Orbit scrambles each one (SHA-1) and sends only the first 5 characters of that.
- **2FA codes**: a built-in authenticator. When a site shows a QR code for an authenticator app, press **Scan my screen** (or pick a picture, paste, or type the setup key) and its six-digit codes appear; click one to copy it. Google Authenticator's *Transfer accounts* codes work too. The setup keys are encrypted with the system's own protection in `security.json` in the settings folder and aren't synced, so keep each site's backup codes (or add the account to your phone too: ✎ → *Show setup key*).
- **Startup scan**: everything that starts by itself (Windows: Run keys, Startup folders, scheduled tasks and services; Mac: launch agents and daemons), plus running programs that look odd, checked for who signed them and where they live. Things like a fake `svchost.exe` in AppData, programs running from Temp, or hidden PowerShell downloads are marked **Suspicious**; unsigned programs are only **Worth a look**. **Turn off** stops one starting the way Task Manager does (nothing is deleted, and *Turn on again* undoes it); *Look it up*, *Show in File Explorer* and *Scan with Defender* help you decide.

## Upgrade advisor

The **Upgrade advisor** add-on (Add-ons → Your computer, or *Upgrade advisor* in the command palette) reads your PC's parts and tells you what to buy next. Pick what you mostly use it for (**Gaming**, **Creating** or **Everyday**) and, for gaming, the resolution you play at (your main screen's, unless you pick another).

- **What's holding it back**: your processor, graphics card, graphics memory, RAM, storage and screen, each marked *Good*, *Could be better* or *Holding you back*, with a bar showing whether the processor or the graphics card sets your frame rate.
- **Watch while I play**: press **Watch**, play a game for a few minutes, then press **Stop**. Orbit looks at how busy the processor (and its busiest core), graphics card, graphics memory and RAM were, and says which was the limit in that game. Graphics card use is read on NVIDIA cards; watching stops by itself after 30 minutes.
- **Best upgrade for your budget**: type a budget and you get the best pick, a few more that fit, and one that's worth saving a bit more for. Each shows roughly how much faster it would be and everything you'd need to buy with it (a new motherboard, RAM or power supply).
- **Will it fit?**: pick a graphics card, processor, RAM, SSD, power supply or monitor and see whether it works with your PC: socket, RAM type, BIOS updates, power and case length. Type your power supply's watts and your case's longest graphics card under **Your case and power supply** for an exact answer, since Windows can't see them.
- **Prices** are rough UK prices. Change any of them and the advice updates; the link beside each part opens today's prices on PriceSpy.

It all works offline from Orbit's own tables and nothing is sent to AI. Your choices and prices are kept in `upgrade-advisor.json` in the settings folder.

## Default apps manager

The **Default apps manager** add-on (Add-ons → Your computer, or *Default apps* in the command palette) shows every file type and kind of link (PDFs, pictures, videos, music, zips, web links, email links, Steam and Discord links) with the app that opens it now, grouped and searchable. Tick **Every file type** to see the rarer ones too.

- **Change**: on Windows, Windows' own picker opens for just that type ("How do you want to open .pdf files from now on?"). Windows doesn't let any app change a default without you confirming it there. On a Mac, Orbit lists the apps that can open it and sets the one you pick.
- **By app**: every app and what it opens, so you can see what Microsoft Edge or Photos has taken over. **Windows Settings** opens that app's page in Settings → Default apps, where one button makes it the default for everything it can open.
- **Remember my choices**: Orbit keeps what opens each type (in `default-apps.json` in the settings folder) and looks again every few hours. If an update switches any back (PDFs to Edge, pictures to Photos), you get a notification, and the page lists each one with **Back to …** to put it back, or **Keep …** if you meant it.

## Windows clean-up

The **Windows clean-up** add-on (Add-ons → Your computer, or *Windows clean-up* in the command palette) lists what Windows comes with that you might not want, in groups: **Apps Windows came with** (Copilot, Clipchamp, News, Solitaire, Candy Crush, TikTok and the like), **Ads, tips and suggestions** (in Start, Settings, the lock screen, notifications and File Explorer), **Taskbar extras**, **Bing in search** and the **Right-click menu** (the short Windows 11 menu with *Show more options*, and entries like *Ask Copilot*, *Edit with Clipchamp* and *Cast to device*).

- A tick means it's there. Untick what you don't want and press **Apply**. Orbit lists every change first and does nothing until you say yes. If any change needs it, Windows Explorer restarts (the taskbar blinks).
- **Putting things back**: before changing a setting, Orbit saves what it was (in `windows-cleanup.json` in the settings folder). Tick it again and press Apply, or press **Put everything back**. Apps are removed for you only, so Windows keeps its copy and adds them back; if Windows no longer has one, Orbit opens its Microsoft Store page.
- Everything is a change to your own Windows account, so Windows doesn't normally ask for permission. The one exception is turning off Bing results, which Windows keeps in a setting only an administrator can change: Windows asks once for that.
- The Microsoft Store, Photos, Calculator, Notepad, Terminal, Defender, and what games and Minecraft sign-in need (Xbox Identity Provider, Gaming Services) are never listed. Big Windows updates sometimes add things back: press **Check again**.

## Windows settings finder (add-on)

Type what you want in your own words, like “turn off mouse acceleration”, “hide file extensions” or “stop Windows restarting for updates at night”. Orbit shows what it understood (for example **Turn off: Mouse acceleration**, and whether it’s on now) and waits for **Enter** before it does anything.

- **Settings Orbit switches itself** (33 of them): mouse acceleration, swapping mouse buttons, the Sticky Keys and Filter Keys pop-ups, clipboard history, dark mode, transparency, Snap, taskbar on the left or in the centre, seconds on the clock, End task on the taskbar, file extensions, hidden files, Storage Sense, Windows restarting by itself for updates, tips and fun facts, Game Mode, background recording, GPU scheduling, Fast startup, Hibernate and more. The ones for the whole computer show Windows’ permission box first.
- **Everything else** (about 140 more Settings pages and Windows tools, like Refresh rate, Night light, Device Manager or Environment variables) opens on the exact page, and Orbit shows where it lives so you can find it yourself next time.
- **Put back**: every change Orbit makes is listed under “What Orbit changed”, with a button to put it back how it was.
- Nothing typed is ever run. If nothing in Orbit’s list matches, it offers **Ask AI to work this out?**, and only sends what you typed after you say yes. The AI can only pick a setting from Orbit’s list, and nothing changes until you press Enter.
- With nothing typed, the page lists every setting by group, with buttons to switch or open each one.

## Smart tidy

The **Smart tidy** add-on (Add-ons → Files and downloads, or *Smart tidy* in the command palette) tidies a messy folder in one go. Every part looks first and shows you a plan: nothing is moved, renamed or binned until you press the button and say yes to the summary.

- **Sort a folder**: pick Downloads, the Desktop, Documents, Pictures or any folder, and every loose file is put under a folder for its kind: Screenshots, Pictures, Videos, Music and sounds, Documents, Spreadsheets and slides, Installers, Zips and archives and so on. Choose *folders inside this folder*, or *your Pictures, Videos, Music and Documents* to send pictures, videos, music and documents to your own folders. Change any file's folder (or make a new one), or untick it to leave it. Shortcuts, hidden files, downloads that are still going and anything from the last few minutes (or today, this week, this month) are left alone, and folders that are already there aren't touched. For files Orbit doesn't know, **Ask AI** sends only their *names* (never what's in them) to the AI chosen in Settings → AI helper, after asking.
- **Duplicates**: looks through Downloads, Desktop, Documents and Pictures (add or remove folders) for files that are exactly the same, even with different names, by comparing what's in them. One of each is kept: the original rather than a "(1)" or "- Copy", then the oldest; *Keep this one* picks another. The ticked copies go to the Recycle Bin / Bin, so you can still get them back.
- **Photo names**: photos with camera names like `IMG_4821.jpg`, `PXL_20261031_…` or `image (3).jpg` get named by when they were taken (from the camera's EXIF date, then the name, then the file's date): `2026-07-14 09.05.30.jpg`, `2026-07-14 (1).jpg`, or your own name numbered in order (`Summer 2026 001.jpg`). **Ask AI what's in them** sends small copies (512 pixels across at most) to Claude, after asking, and adds a few words to each name: `2026-08-01 Dog on the beach.jpg`.

**Undo last tidy** puts back the last sort or rename, even after Orbit restarts (it's noted in `smart-tidy-undo.json` in the settings folder). Nothing ever runs by itself.

## Comic books

Open **Comics** (in All features, or "Read comics" in the command list) and add .cbz or .cbr files, or a whole folder of them. Comics also open straight from the Files tab. Your files stay where they are; Orbit only reads them. A .cbr is unpacked into Orbit's settings folder the first time you open it (the last few you've read are kept, older ones are cleared away), and a .cbz is read straight from the file.

- **Shelf**: covers with a progress bar, and the one you're reading at the top to carry on with.
- **One page, two-page spreads or a long scroll**, fit to the screen or to the width, and right to left for manga. Orbit remembers the exact page (and how far down it, in the long scroll).
- **Issues and chapters**: found from the folders or file names inside big compendiums, to jump between. If none are found, mark where they start yourself.
- **Panel zoom** (Z): click a panel and it fills the screen; → goes to the next panel, then the next page.
- **Zen mode** (F): full screen, dark, Orbit's pop-ups and reminders wait until you're done. Pick a Spotify playlist when you start (or have it remembered for that comic), with a reading timer and pages read today.
- **Scan text** (S): draw a box round a speech bubble or caption to copy its text or add it to a note (read offline). Save a page, a panel or the part you boxed into a note as a picture.

Orbit never makes notes for you: you choose what goes where. Where you're up to is kept by the comic's file name and size, ready to follow you to another computer once Orbit syncs its settings.

## Spreadsheets

Add **Spreadsheets** on the Add-ons page (under Notes and writing). The Spreadsheets page lists every spreadsheet in your notes folder (Excel, CSV and Google Sheets links), the ones you opened last, and makes new ones: blank, or from a template (monthly budget, shopping list, habit tracker, game stats, grades, workout log, split the bill). New ones are Excel files in a `Spreadsheets` folder, so they open in Excel and Google Sheets too.

In any spreadsheet:

- **Write a formula**: pick a cell, press *Write a formula* and say what it should work out ("total of Spent", "how many Status say Done", "Kills divided by Deaths"). You see the formula, its answer and what it does in words before it goes in. It uses the AI chosen in Settings → AI helper, and only sends the headings, which rows hold data and a few sample values. Without an AI set up, Orbit's own helper still writes totals, averages, counts, biggest and smallest, totals where another column matches, and sums across a row.
- **What does this formula do?** Click a cell with a formula and it's explained in plain words beside the formula bar.
- **AutoSum** (Alt+=) adds up the numbers above; **Fill down** copies a formula to the end of the data beside it (Ctrl+D copies the cell above).
- **Sort** by any column (the heading row and a Total row stay put), **add or remove rows and columns** (formulas follow, as in Excel), and show numbers as **£, %, decimals or dates**.
- More functions: SUMIFS, COUNTIFS, AVERAGEIFS, MAXIFS, MINIFS, IFS, SWITCH, XLOOKUP, INDEX, MATCH, DATE, YEAR, MONTH, DAY, WEEKDAY, DAYS, TEXTJOIN, PROPER, SUBSTITUTE, ISBLANK, ISNUMBER, ISTEXT and ISERROR.

Saving keeps values, formulas, number formats, column widths and sheets. A workbook from Excel with colours, fonts, borders, merged cells or charts asks before the first change, because those aren't kept.

## Writing notes and more

- **Live preview editor** — markdown renders as you type; the raw syntax shows only on the line you're editing. Headings, bold/italic/strike, code blocks with highlighting, tables, checkboxes, quotes, images, links.
- **Autosave** — half a second after you stop typing, written safely (temp file + swap). Unsaved edits are saved before the window closes.
- **Folders** — create, rename, drag to move, delete (to the Recycle Bin / Bin).
- **Links** — `[[Note]]`, `[[Note|shown text]]`, `[[Note#Heading]]`, plus normal `[text](path.md)` links. Type `[[` for suggestions. Links to missing notes are grey; Ctrl+click to create them. Renaming or moving a note offers to fix every link to it.
- **Backlinks and outline** — the right panel shows which notes link to the current one, or the current note's headings.
- **Unlinked mentions** — under Backlinks: other notes that mention this note's name (exactly, as a whole word) without linking to it. **Link** turns one into a link, **Link all** does them all.
- **Properties** — a note's frontmatter shows as a small form at the top: a date picker for dates, chips for tags and people, one-click status and priority, tick boxes, links… *Add property* adds common ones or your own; `</>` shows the raw text.
- **Graph** (Ctrl+Shift+G) — how your notes connect, two ways: **Neighbourhood** (one note in the middle, its links in rings around it; click to move around) or **Constellation** (every note as a glowing dot, coloured by folder).
- **Export** (Ctrl+Shift+P, or right-click a note or folder) — to PDF, Word (.docx) or a web page, with images built in. Folders export as one file (links between notes still work) or a file per note.
- **Typewriter mode** (Settings → Editor, off by default) — keep the line you're writing in the middle of the screen, and/or fade everything but the current paragraph or line.
- **Tags** — `#idea`, `#project/alpha`, or `tags: [a, b]` in frontmatter. The Tags view lists them all.
- **Calculator** — start a line with `=` and the answer shows at the end of it as you type: `= 12 * 4.5`, `= 15% of 80`, `= £12.50 * 3`. Converts units too: `= 5 km in miles`, `= 100 f in c`, `= 2 hours + 45 min in minutes` (length, weight, volume, time, speed, area, temperature and file sizes; pints and gallons are British). Click an answer to copy it. In a table, a row whose first cell says **Total** or **Average** fills in each number column's total. Answers are only shown, never written into the note.
- **Dictionary and synonyms** — right-click any word in a note to see what it means; click the meaning for all of them, with examples. *Synonyms* swaps in another word, with the same ending ("running" → "sprinting"). Works offline, using Princeton's [WordNet](https://wordnet.princeton.edu/).
- **Search** — full text, typo-tolerant, with `#tag` filters.
- **Tabs** — opening a note changes the current tab; Ctrl+click (Mac: ⌘-click) or middle-click opens it in a new one (or turn on *Open notes in a new tab* in Settings → Editor). Blank tabs wait for you to pick a note. Pin a tab (right-click → *Pin tab*) to keep it at the front; Ctrl+W leaves pinned tabs open.
- **Split view** — split any pane right or down as often as you like, drag the dividers, drag tabs between panes (or onto a pane's edge to split it), and drag notes from the file tree onto a pane. Presets: two or three columns, two rows, a grid of four. The same note can be open in two panes at once.
- **Starred notes** — star notes (right-click → *Star*, or Ctrl+Alt+S) to keep them at the top of the Files view. Stars are saved in your notes folder (`.notesapp/starred.json`) so they sync too.
- **Slash commands** — type `/` for headings, lists, checklists, tables, code blocks, dividers, links, embeds, images, dates and your templates.
- **Templates** — any note in your templates folder (Settings → Files). Tags in templates are passed on to new notes without the templates themselves showing under those tags (*Hide templates from tags*, on by default). Use one with Ctrl+Alt+N or `/template`. Placeholders: `{{title}}`, `{{date}}`, `{{time}}`, `{{weekday}}`, `{{date:dddd D MMMM}}`, `{{cursor}}`.
- **Images and files** — paste a screenshot or drop files in; they're saved to your attachments folder and linked. Ctrl+click a file link to open it in its usual app.
- **Embeds** — a line with just `![[Note]]` or `![[Note#Heading]]` shows that note (or section) inline, kept up to date.
- **Places** — type `/place` (or *Add a place* in the command palette), search for a shop, an address or a town, and pick one: it goes into the note as a 📍 link that opens Google Maps, shown as a card with a small map and the address. Pasting a Google Maps link on its own line shows a card too. No account or key needed: searching and the maps come from [OpenStreetMap](https://www.openstreetmap.org/copyright), so it needs an internet connection.
- **Calendar** — daily notes (Ctrl+Shift+D for today's), events under a `## Schedule` heading (`- 09:30-10:30 Standup`), tasks with due dates (`- [ ] Pay rent 📅 2026-10-30`), notes with `date:`/`due:` in frontmatter. A month calendar and agenda in the right panel, and a full month, week and day calendar (Ctrl+Shift+C) where you can click to add events.
  - **Repeating events**: pick *Every Tuesday*, *Every month on the 1st*, *Every weekday* and so on when you add one, or write it yourself after a 🔁: `- 18:00-19:00 Football 🔁 every Tuesday`, `- Rent 🔁 the 1st of every month`, `- 09:00 Standup 🔁 every weekday until 2027-03-31`, `- Bins 🔁 every 2 weeks on Thursday except 2026-12-24`. It repeats from the day of the note it's in. Right-click one to skip a single day, stop it repeating from that day on, or delete it.
  - **Drag to move**: in the week and day views drag an event to another time or day, and drag its bottom edge to make it longer or shorter (it snaps to 15 minutes). In the month view drag events between days. Moving a repeating event asks whether to move only that day or every one (moving every Tuesday to Wednesday makes it every Wednesday).
  - **Day view**: one day's timeline, bigger, with the all-day row on top.
- **Quick capture** — press **Win+Shift+N** (Mac: **⌃⌥Space**) in any app, type, press Enter: it's added to today's note (under *Captured*) or your Inbox note. The **→** menu at the top sends it to any other note or folder instead. Write a time (*"dinner with Jack at 8 tomorrow"*) and it goes into the calendar instead, optionally with a reminder; or pick a day with the 📅 button. Closing the window keeps Orbit running in the tray (Mac: the menu bar) so this always works; quit from its icon (or ⌘Q). It can also start when you log in (Settings → Quick capture).
- **Settings** (Ctrl+,) — five dark and three light themes (or switch with your system's light/dark mode), any accent colour, fonts, text size and spacing, note width, density, zoom; editor options (live preview, spellcheck language, autosave delay, line numbers, Vim keys…); every keyboard shortcut can be changed. Everything is stored in `settings.json` (Windows: `%APPDATA%\Notes`; Mac: `~/Library/Application Support/Notes`), which you can also edit by hand.
- **Spellcheck** — right-click a misspelled word for suggestions.
- **Highlighter** — `==text==` (Ctrl+Shift+H), in several colours.
- **Callouts** — `> [!tip] Title` boxes (note, tip, warning, danger…), foldable with `-` or `+`; insert with `/callout`.
- **Table editor** — edit cells right in the rendered table instead of the raw markdown.
- **Reading mode** (Ctrl+Shift+R) — every note in every tab becomes read-only until you switch back; links open with a plain click.
- **Find and replace in all notes** (Ctrl+Alt+F) — match case, whole words, regular expressions, a single folder; untick matches you want to keep, and undo afterwards.
- **Bulk actions** — Ctrl/⌘-click or Shift-click several notes (or tick search results) to move, delete, star, tag, set a property or export them together.
- **Email** (Ctrl+Shift+A) — your Gmail inbox: read, reply, write, and turn an email into a note or a calendar event in one click. See *Email (Gmail)* above.
- **Flashcards** (Ctrl+Shift+Y, or the cards button at the top) — part of **Learn anything**, on its Flashcards tab. Write `Question :: Answer` on its own line (or as a list item) in any note and it becomes a card. The Flashcards tab shows how many are due today; review them all or one note's cards: *Show answer* (Space), then **Again**, **Hard**, **Good** or **Easy** (1–4). Cards you know come back less and less often (tomorrow, a few days, a week…); ones you miss come back in the same session. Your notes aren't changed: progress is saved in your notes folder (`.notesapp/flashcards.json`) so it syncs too, and follows notes you rename or move. Changing a card's question makes it a new card.
- **Terminal** (Ctrl+Alt+T, or the terminal button at the top) — a command line in its own tab, starting in your notes folder: PowerShell on Windows, your usual shell on a Mac. It keeps running while you switch tabs; closing the tab ends it. Copy and paste work as usual (on Windows, Ctrl+C copies when text is selected and otherwise stops the running command). It only runs what you type into it.
  - **What went wrong?** (the light bulb at the top of the Terminal tab, or *Terminal helper* in Ctrl+K) — when a command fails, a small *What went wrong?* button appears in the corner. It says in plain words what went wrong and how to fix it, and suggests a command to try. Common problems (PowerShell blocking npm, a missing npm script, a port already in use, a package that isn't installed, a program that isn't installed, git pull and push problems, a full drive, no internet) are answered straight away; anything else is read by the offline AI, so what the terminal printed never leaves your computer. Pick some text in the terminal first to have just that explained. **Put it in the terminal** types the suggested command for you but never runs it: you press Enter. Commands that delete files, throw away changes, force-push or need admin rights get a warning.
- **Passwords** (Ctrl+Alt+K, or the key button at the top) — a password vault in its own tab. Save logins (name, username, password, website, notes), search them, copy a username or password with one click, and make strong random passwords (pick the length and which characters). Everything is encrypted with AES-256 under a **master password** of its own (separate from the locked-notes password, never saved), with an optional recovery key, and kept in your notes folder (`.notesapp/passwords.json`) so it syncs. Copied passwords clear from the clipboard after 30 seconds. The vault locks with locked notes (Ctrl+Alt+L, the auto-lock time, or closing Orbit); if auto-lock is set to Never, passwords still lock after 30 minutes. It warns when the same password is used for more than one login. Passwords never appear in search, links, the AI helper or exports. If you forget the master password and have no recovery key, the passwords can't be recovered.
- **Convert files** (the ⇄ button at the top, or *Convert files* in Ctrl+K) — drop in pictures, sound files and documents and turn them into other kinds: iPhone photos (HEIC) to JPG, PNG or WebP (and make them smaller), WAV, M4A and other sound files to MP3 or WAV, Word documents to PDF, Markdown or plain text, and Markdown, text or web pages to PDF or Word. Convert lots at once and save them all into one folder. It all happens on your computer, nothing is uploaded, and your original files aren't changed. Word documents keep their text, headings, lists, tables and pictures, but fancy layouts (columns, text boxes) won't look exactly the same. Videos and PDFs can't be converted (the PDF editor below can join, split, sign and fill in PDFs).
- **Downloads** (*Downloads* in Ctrl+K or All features) — a download manager. Paste one or more links (files, or videos from YouTube, X, Instagram, TikTok, Reddit, Twitch and more) and they download in order, two at a time (change it to 1–6). **Pause** any of them and **carry on** where it stopped, even after closing Orbit; move them up and down the queue. Press **Tonight** (or the moon on any download) to leave big ones for the **overnight hours** (1 AM to 7 AM to start with; change them with the settings button), and unfinished ones pause in the morning and carry on the next night. A **speed limit** keeps games and calls smooth. Files come through your Orbit web tabs' sign-ins, so a site you're signed in to there lets you download from it. Video links come as the video itself (pick the quality: up to 1080p, 720p or sound only as MP3) into a folder in your notes; the first one sets up yt-dlp and ffmpeg (about 60 MB, once), and a finished video can be played or put into the open note. Only download videos you're allowed to keep. The page also shows everything else downloading: web tab downloads (with a moon button to move one to tonight), the offline AI, and **Steam** games downloading or updating (with their speed and time left). Pasting a Steam store link opens Steam's install window; Steam's own pausing and overnight hours (*Settings → Downloads → Schedule auto-updates*) stay in Steam, since Orbit can't press Steam's buttons. Orbit has to be open (it can be in the tray) and the computer awake for overnight downloads.
- **Games** (the game controller at the top, or *Games* in Ctrl+K) — all your games in one place with a **Play** button: Steam games, Epic games, and on a Mac any game in Applications (App Store and Apple Arcade games included). Each shows how long you've played it in all, this week, and when you last played; *Recently played*, *Most played* or *A to Z*, and a search. Time is counted while Orbit is running (even with its window closed), by spotting the game running; for Steam games, Steam's own count is used when it's higher, so time from before is there too. Click **Add a game** for anything that isn't found by itself, and use a game's ⋯ menu to hide it or show it in Finder. Times are kept on this computer only.
- **Mini games** (a part of the **Games** page: open Games and pick *Mini games* in the switch at the top, or *Mini games* in Ctrl+K opens Games straight on it; adding Mini games adds Games too) — quick games: pick **Sudoku**, **Minesweeper**, **Nonograms** (fill squares to match the number clues and a picture appears; small, medium or large, always solvable without guessing) or **Jigsaw** (choose or drop any photo and it's cut into 12 to 150 pieces; drag them onto the board and they click into place) or **Wordle** (as many rounds as you like, not a daily puzzle: pick 2 to 8 letters and get one more guess than there are letters; any letters count as a guess, so AEIOU is fair game; green, yellow and grey tiles and keyboard; stats and streaks for each length; *Walking Dead* mode uses only words that belong to the main TV show's 11 seasons (no comics, spin-offs, actors or everyday apocalypse words) — characters and family names, places and groups, things like Daryl's crossbow, and what the show calls the dead — and says which kind the word was), **Crosswords** (*Today's* crossword is the same all day and there's a new one every day; *Endless* makes as many as you like; small, medium or large; everyday words, or a *New list* of your own words and clues ("Paris - Capital of France"; a word with no clue gets one like "5 letters, starts with P", and a Word search mode's words can be added in one click); click a square and type, click again or press Space to switch across and down, Tab for the next clue; *Check* marks wrong letters, *Letter* and *Word* fill them in, but a puzzle solved with help doesn't count for the best time; keeps stats for each size and how many days in a row you've finished the daily one), **Solitaire** (classic Klondike, draw 1 or draw 3; drag a card (and any cards on it) to where it goes, or click it then click the pile; double-click to send a card where it can go is off unless you turn it on; a *Finish* button plays the rest home once every card is showing), **2048** (arrow keys, W A S D or swipe, wherever you last clicked in the window; tiles glide and squash, joins burst with a glow and sparks, new tiles spring in and the score rolls up; undo your last move, keep going after 2048 for a higher score) or **Chess** (against the computer on easy, medium or hard as White or Black, or two players taking turns on one computer, with an option to turn the board each move; drag pieces or click to move, with dots for moves and rings for captures; castling, en passant, pawn promotion, check, checkmate and draws; moves slide into place with a soft sound; click any move in the list or use ← → to look back; pieces taken and who's ahead, undo, flip and resign). Solitaire, 2048 and Chess keep played, win %, win streak, best streak and fastest win for each way of playing (draw 1 or 3, each chess level); starting a new game before finishing counts as a loss. *All games* goes back to the list, and each game remembers where you were. Game clocks keep running when you click away from Orbit. Games and best times are kept on this computer only.
- **Discord voice pop-out** (*Pop out* under Discord voice on the Messages page, or *Discord: pop out the voice call* in Ctrl+K) — your voice call in a window of its own, to keep on a second screen (it doesn't float over games). It shows everyone in the call with a ring that lights up when they talk and icons for who's muted or deafened, a volume slider for each person and a button to mute someone just for you (only you hear the difference), your own **Mute**, **Deafen**, **Leave** and a hold-to-talk button (it unmutes you while it's held, when you're muted), your mic level so you can see you're coming through, a call timer, the call's text chat, your games with Roblox first (from the Games page; Orbit finds Roblox by itself), your soundboard's sounds, and a **Clip last 30s** button. It opens on the same screen, at the same size and place, every time. When you join a call a small note in the corner offers to pop it out; ignore it and it goes away by itself after a few seconds (turn it off in Settings → Studio). Nothing pops out by itself.
  - **The chat** is read-only: Discord only lets apps read a channel's messages, so **Reply in Discord** opens the channel there. Sign-ins made before this version are asked to sign in again once, so Discord can allow reading the chat.
  - **Watching a stream**: someone sharing their screen shows *LIVE*, with a button that shows Discord's window in Orbit's pop-out window. Discord doesn't let other apps receive a stream, so start watching it in Discord (pop it out of Discord to have just the stream) and Orbit shows that window.
  - **Call clips** work like instant replay: while you're in a call with the pop-out open, the last 30 seconds of what you hear (Windows; on a Mac only your mic) and your mic are kept in memory, and nothing is saved until you press the button. The clip is saved as *Call clip ….webm* in your recordings folder and shows in Clips. It needs the free video add-on (ffmpeg), like instant replay. Untick *Keep ready* to stop recording.
  - **Call history** (on the pop-out and under Discord voice on the Messages page): which channel, who was there and for how long, kept only on this computer (`discord-calls.json` in the settings folder). Calls under 15 seconds aren't kept.
- **Web browser tab** (Ctrl+Shift+I, or the globe at the top) — browse the web beside a note in split view. Pages run walled off from your notes and the app. More in [Web browser](#web-browser) below.
- **PDF editor** (*PDF editor* in Ctrl+K or All features, or **Edit PDF** on a PDF in Files or the notes folder) — sign, fill in, join, split and reorder PDFs on your own computer. **Sign** by drawing with the mouse, touchpad or a pen, or by typing your name in a handwriting font; tick *Remember it* and next time *Sign* puts it straight on the page. Drag it where it goes and pull its corner to resize it. **Fill in forms** by typing straight into the boxes on the page (or in the list beside it); *Lock the answers when saving* makes them part of the page so they can't be changed. PDFs without boxes can still be filled in with **Text** and **Date**. **Merge** by adding more PDFs (or dropping them in), then drag the pages into order; turn, copy or take out pages, and Ctrl+Z undoes. **Split** into single pages, every few pages, or just the pages you type (`1-3, 5`), or pick pages and *Save as a PDF*. PDFs with a password open once you type it, and the copy you save doesn't need it. Your original PDFs are never changed: Save makes a new file.
- **Video player** (*Video player* in Ctrl+K or All features, or open a video from Files or the notes folder) — plays any video on your computer: MP4, MKV, AVI, WMV, MOV, FLV, TS and more. MP4s and most MKVs play straight away; for the rest (and for MKVs with Dolby/DTS sound, a choice of sound tracks, or their own subtitles) the player uses ffmpeg, the same free one-time download (about 25 MB) as Convert files and the Studio. Those are converted as they play, nothing is saved, and only the sound is converted when the picture can play as it is. **Subtitles**: a subtitle file beside the video with the same name (`Film.srt`, `Film.en.srt`) is used automatically, or pick one (SRT, VTT, ASS/SSA), drop one on the video, or choose one of the video's own tracks; the **Timing** buttons fix subtitles that are early or late. **Speed** from 0.25× to 3× (`[` and `]`). Every video **carries on where you stopped** and remembers its sound track, subtitles and speed; the player's first page lists them under *Carry on watching*. Keys: Space or K play/pause, ← → 5 seconds, J L 10 seconds, ↑ ↓ volume, M mute, F full screen, C subtitles on/off, 0–9 jump to 0–90%.
- **Random note**, **related notes** (under Backlinks, with the reason), and **on this day** (notes from this date in past months and years, in the calendar panel).
- **Banners and icons** — give a note a banner image or colour and an emoji icon, shown above the title and in the file list.
- **App icon** — pick from several designs (including green) in Settings → Appearance. On Windows it also goes on the Start menu, desktop and pinned taskbar shortcuts.
- **Zen mode** (Ctrl+Alt+Z) — full screen, just the note, with typewriter mode and a focus timer you can set up (focus and break lengths, rounds, chime).
- **Reminders** — add `⏰ 2026-10-28 15:00` to a task (Ctrl+Alt+R or `/reminder`) and you'll get a notification then; click it to open the note. Reminders missed while Orbit was closed are listed at the next start.
- **Voice notes** — record with `/voice`, right-click → *Record a voice note*, or the mic in quick capture. The recording is saved in your attachments folder and plays in the note.
- **Sketch notes** — draw with `/sketch` or right-click → *Draw a sketch*: pen (pressure-sensitive), highlighter, eraser, colours, squared or lined paper. Sketches are saved as pictures in your attachments folder; hover one in a note and click *Edit sketch* to add to it.
- **Canvas boards** — an endless board for laying out ideas: click the board button at the top of the file list (or right-click a folder → *New canvas board*). Drag notes and pictures in from the sidebar, double-click the board for a sticky note, or use the toolbar to add a note, a picture, a sketch or a group. Drag from the dot on a card's edge to another card to draw an arrow (let go on empty space for a new sticky note); double-click an arrow to label it. Drag the board to move around and scroll to zoom. Double-click a note card to open it. Right-click anything for more, and pick colours from the bar that appears. Boards are `.canvas` files in your notes folder, in the same open format as Obsidian, and cards keep up when you rename or move notes.
- **Handwriting to text** — in the sketch pad, *Turn into text* reads what you wrote with the pen and shows it as typed text to check and fix, then adds it to your note (with or without the drawing). It's read either by the AI helper, which copes with messy and joined-up writing, or offline on your computer (best with neat printed letters); pick in Settings → Editor → Sketches.
- **Locked notes** — Ctrl+K → *Lock this note* (or right-click a note). Locked notes are encrypted (AES-256) with your notes password, or a password of their own, and need it to open. Set a recovery key in case you forget the password. They lock again after a while away (Settings → Files) or with Ctrl+Alt+L, and stay out of search, links and the graph. **There's no way in without the password or recovery key.**
- **Locked files** — right-click a picture, text file or any other file in the sidebar → *Lock file*. It's encrypted with your notes password and saved as `name.locked`, so no other app can open it. The sidebar still shows its name with a lock; click it and enter the password to look at it in Orbit (pictures, videos, sounds and text show there; for anything else use *Save a copy*). *Remove lock…* puts the ordinary file back. Locking a folder (right-click → *Lock folder*) locks its pictures and other files as well as its notes, including ones added later. A note that shows a locked picture can't show it any more.
- **Unlock with Windows Hello or Touch ID** — after you've typed the password once since Orbit started, locked notes, Passwords and 2FA codes (Security centre) show an *Unlock with Windows Hello* button on a PC (your PIN, face or fingerprint) or *Unlock with Touch ID* on a Mac. The unlocked key is kept only in Orbit's memory, never saved, so after Orbit restarts, you switch notes folders or you turn it off (Settings → Files → Locked notes), the password is needed again. The password always still works. Notes with their own password still need that password.
- **Formatting menu and toolbar** — select text and right-click for bold, italic, highlight colours, links, headings, lists, quotes, callouts and *Clear formatting*; a small toolbar also appears above selected text. With text selected, typing `*` `=` `~` or ``` wraps it instead of replacing it.
- **Text snippets** — save bits of text in Settings → Editor; type `;name` and a space to insert one (`{{date}}` and friends work in them).
- **Smart paste** — a pasted web address becomes a link with the page's title (or links the selected text); a table copied from Excel or a web page becomes a markdown table. Ctrl+Shift+V pastes plain text.
- **All your files** — pictures, recordings, videos and PDFs show in the file list and open in a tab; other files open in their usual app. Drag one into a note to show it there. Renaming or moving them keeps your notes' links working.
- **Text files** — .txt, .json, .yaml, .ini and other config files, code and other plain text files open in a tab where you can edit them, with line numbers and colours for the language. Changes save as you type (Ctrl+S saves straight away), and Windows line endings are kept. JSON files show whether they're valid and have a *Format* button to lay them out neatly.
- **A font per note** — add a *Font* property: serif, sans, mono, handwriting or any installed font.
- **Saved searches** — click the bookmark in the search box to keep a search in the file list.
- **Sync copies** — when Google Drive keeps two versions of a note (*Plan (1)*), Orbit points it out and lets you compare them, combine them or keep one.
- **Import** — Ctrl+K → *Import notes…* brings in notes from Google Keep (Takeout), Notion (Markdown & CSV export), Evernote (.enex), a folder of markdown or text files, or (on a Mac) Apple Notes. They go into an *Imported* folder.
- **Template placeholders** — type `/placeholder` in a template, or see the list in Settings → Calendar. Daily templates keep the date heading unless they have their own.
## Web browser

Web tabs (Ctrl+Shift+I) are a full browser beside your notes. Everything below is in the address bar, the ⋯ menu, or **Settings → Web browser**.

- **Save to Inbox**: the note button saves what you've highlighted (or the whole page, with nothing highlighted) as a note with its link, in the `Inbox` folder, without leaving the page. Also Ctrl+Shift+S, or right-click → *Save selection / page to Inbox*.
- **Page summary**: the ✦ button summarises the page with the AI helper (the offline AI or your key), with *Save to Inbox* for the summary.
- **Bookmarks**: ☆ or Ctrl+D bookmarks a page; a bookmarks bar sits under the address bar with each site's own icon (folders open as menus, » holds what doesn't fit, middle-click opens in a new tab). Drag bookmarks along the bar, in and out of folders, or drag a link from a page onto it. ⋯ → *Bookmarks* has them all, with folders, renaming, moving and search.
- **History** (Ctrl+H): search by a page's title, its address, or words that were on it. Private tabs aren't remembered.
- **Downloads**: each download asks which folder it goes in, picked inside Orbit (your usual places, then any folder, with a *New folder* button); untick that in Settings to send them straight to your downloads folder. Ctrl+J shows recent downloads, with *Open* (inside Orbit where it can: pictures, PDFs, videos, comics, zips) and *Show in folder* (the Files tab).
- **Passwords**: signing in to a site offers to save the login in Orbit's Passwords (locked with your master password), and next time a pop-up under the field offers to fill it in. *Never for this site* stops the offers there.
- **Autofill**: save your name, email and address in Settings → Web browser; a pop-up under a form's field offers to fill them in. Nothing is filled until you pick it.
- **Find on page** (Ctrl+F, Enter / Shift+Enter for next and previous), **zoom** (Ctrl+= / Ctrl+- / Ctrl+0, remembered for each site), and **Translate** (offered on pages in another language, or ⋯ → *Translate page*, via Google Translate).
- **Sound**: a speaker shows on any tab playing sound; click it to mute the tab. ⋯ → *Mute* mutes a whole site, and sites playing sound get their own slider in the **volume mixer**, remembered for next time.
- **Private tabs** (⋯ → *New private tab*, or Ctrl+Shift+N in a page): no history, no offers to save logins, and their sign-ins and cookies are forgotten when Orbit closes. They never reopen.
- **Site permissions**: a site that wants notifications, the microphone, the camera, your location or the clipboard asks first with an *Allow / Block* bar. Change your answers (and each site's zoom and sound) in ⋯ → *Site settings* or Settings → Web browser, where *Clear site data* signs you out of just that site.
- **Notifications** from sites you've allowed (Discord, X…) show as Orbit's own; clicking one brings its tab forward. They're held back in streamer mode.
- **Right-click** a link for *Open link in new tab / private tab* and *Copy link*; a picture (Google Images too) for *Save image as…* (you pick the folder inside Orbit), *Save image to attachments* or *Copy image*; or selected text for *Search Google*.
- **Drag a link** from a web page into a note and it becomes a proper link, named after the link's text or the page's title.
- **Open links in**: Settings → Web browser → *Open links in* picks where links you open inside Orbit go (in notes, QR codes, emails, the calendar, AI answers, music, the wiki and the rest): **Your default browser** (to start with) or **Orbit's browser** (a web tab, beside your note when you're in one). Buttons that say *Open in your browser* always use your default browser.
- **Web tabs reopen** where you left them when Orbit starts (turn it off in Settings → Web browser).
- **Default browser**: Settings → Web browser → *Make default*. On Windows, Orbit registers itself as a browser and opens Windows' Default apps page, where you pick Orbit for web links (Windows doesn't let apps choose this themselves); macOS asks you to confirm. Links from Discord and other apps then open in a web tab, and *Open in your other browser* uses Edge (or Safari).
- **Import from Opera GX**: Settings → Web browser → *Import* brings in Opera GX's bookmarks (onto your bookmarks bar, Speed Dial included, with their icons) and history, and puts its saved logins in Passwords (close Opera GX first). Passwords that newer versions of Opera lock to themselves can't be read by another app: export them from Opera GX (Settings → Passwords → ⋮ → *Export passwords*) and use *Import a passwords file*.
- **Ad blocking**: ads and trackers are blocked on every site except YouTube, where blocking makes YouTube hold videos on "loading". YouTube's ads are muted, sped through and skipped instead.

**Paid streaming sites (NOW, Netflix, Disney+, Prime Video…)** play only protected (DRM) video, which needs Google's Widevine. The version of Electron Orbit is built on doesn't include it, so on those sites Orbit says so and offers to open the page in your other browser. Browsing and signing in still work.

## Keyboard shortcuts

All of these can be changed in **Settings → Shortcuts**. On a Mac, Ctrl is **⌘** and Alt is **⌥** (so Ctrl+P is ⌘P); tab switching stays on the Control key.

| Shortcut | Action |
| --- | --- |
| Ctrl+P | Open a note (type a new name to create it) |
| Ctrl+K | All commands |
| Ctrl+N / Ctrl+Shift+N | New note / new folder |
| Ctrl+T / Ctrl+W | New tab / close tab |
| Ctrl+Tab / Ctrl+Shift+Tab | Next / previous tab |
| Ctrl+Shift+F | Search all notes |
| Ctrl+Shift+E | Show files |
| Ctrl+Shift+A | Open email |
| Ctrl+Alt+B | Streamer mode on / off |
| Ctrl+Shift+O | Show outline |
| Ctrl+\\ | Focus mode (hide both sidebars) |
| Ctrl+= / Ctrl+- / Ctrl+0 | Bigger / smaller / reset text |
| Win+Shift+N (Mac: ⌃⌥Space) | Quick capture (from any app) |
| Ctrl+, | Settings |
| Ctrl+Alt+N | New note from template |
| Ctrl+Shift+D | Today's daily note |
| Ctrl+Shift+C | Calendar |
| Ctrl+Shift+G | Graph |
| Ctrl+Shift+P | Export the current note |
| Ctrl+Alt+\\ / Ctrl+Alt+- | Split right / split down |
| Ctrl+Alt+→ / Ctrl+Alt+← | Next / previous pane |
| Ctrl+Alt+P | Pin / unpin tab |
| Ctrl+Alt+S | Star / unstar note |
| / | Slash commands (at the start of a line) |
| Ctrl+Alt+F | Find and replace in all notes |
| Ctrl+Shift+R | Reading mode / writing mode |
| Ctrl+Alt+Z | Zen mode |
| Ctrl+Shift+H | Highlight |
| Ctrl+Alt+R | Add a reminder to this line |
| Ctrl+Alt+L | Lock all locked notes now |
| Ctrl+S | Save now |
| Ctrl+F | Find in this note |
| Ctrl+B / Ctrl+I / Ctrl+E / Ctrl+Shift+X | Bold / italic / code / strikethrough |
| Ctrl+click | Open a link or tag |
| F2 / Delete | Rename / delete the selected item in the file tree |
| ↑ ↓ ← → Enter | Move around the file tree |


## Where your settings live

Your notes are in the notes folder you picked. Orbit's own settings, sign-ins and the small files this guide mentions (`calendars.json`, `ai.json`, `weather.json` and so on) are in the **settings folder**:

- **Windows:** `%APPDATA%\Notes` (paste that into File Explorer's address bar)
- **Mac:** `~/Library/Application Support/Notes` (in Finder, Go → Go to Folder…)

Everything is stored in `settings.json` there, which you can also edit by hand. Sign-ins and keys are stored encrypted.
