# Changelog

## 2.5 — in development

- **Preview when editing a topic:** the topic edit screen now has the same Preview button and window as the new topic page. It shows the topic with its own author, date and state, with only the edited title and text changed, and is open to the topic author and the forum staff.
- **Fixes:** in every colour style, the member name pill at the top of a quote turns dark with white text under the mouse (it turned light with white text, hard to read); the "Forum statistics" label uses the same plain font as "Refresh" and "Sort" beside it.

## 2.4 (December 2026)

An update of five features. The month statistics start off until the director turns them on. Docker tags: `latest`, `v2.4.0`, `2.4.0` and `2.4`.

- **Topic preview, as on StarTimes:** the new topic page has a Preview button between Cancel and Publish, in its own colours whatever the style. It opens "Post preview": the topic exactly as it will look once sent (title, author card, fonts, link cards, and the pinned, locked or hidden look when chosen), with a Computer / Phone switch. The window follows the member's style, and nothing is saved until the topic is published.
- **Publish a topic hidden:** the forum's staff (its moderators, the category supervisor and deputy, the director and deputy) can tick "Hide the topic" beside pin and lock on the new topic page.
- **Maintenance mode (read only):** the site status in the settings now offers "🟡 Maintenance (read only)". Every page stays readable for visitors, members and search engines exactly as usual, while writing (topics, replies, edits, likes, messages, chat, member settings, registering) is refused to everyone but the forum director and the deputy. A yellow bar under the header shows the director's text and a countdown; the management sees it in orange, and the director has a button to stop it. Maintenance lasts 15 minutes, 30 minutes, one hour, two hours or until stopped, and ends by itself when its time is up. Forums that had chosen the old maintenance option, which never did anything, stay open after the update.
- **Forum statistics of the month (optional):** the forum director can turn on, in the settings, a "Forum statistics" pill in every forum, in place of the repeated page box. It shows the forum's topics and replies, then this calendar month's top 5: topic writers, repliers, most replied topics and most viewed topics. Hidden and waiting posts are left out, the list is updated every 24 hours, and it is off by default.
- **Friends:** an "Add friend" button under the excellence points in every profile. The other member accepts or declines; friends can be removed at any time, and each member can stop friend requests in their settings. Limits keep it clean: 20 requests a day, 500 friends, and 30 days before asking again after a refusal.
- **Friends' posts:** a "Friends' posts" page (from "Your friends" in the side menu) with four tabs: friends' topics, friends' replies, what they liked, and friends and requests. Only what everyone may see is listed. An orange dot on the menu button and on "Your friends" tells about new requests and new posts from friends, and goes away once seen. Friends also appear in the @ mention list.
- **Fixes:** the Publish button lost its rocket; in every style, the profile's moderation tool buttons keep white text under the mouse, and an open editor toolbar button (such as the font size menu) keeps its white icon.

## 2.3 — stable release (November 2026)

The third release. Every new option starts off, so a forum looks the same after the update until the director turns things on. Docker tags: `latest`, `v2.3.0`, `2.3.0` and `2.3`.

- **Appearance tab:** the director changes the forum's colours from the control panel, page by page (home, forums, topics, profile, the dock pages): the main colour of headers and buttons, the light colour of pills, the dotted frames and the links, plus titles, names, dates and fonts. Colour codes can be typed or pasted, one page's colours can be applied to all pages, and each page has a reset. Dark-mode colours follow automatically, and a woff2 font can be uploaded and is kept inside the forum.
- **Ready-made styles:** the appearance tab starts with a list of styles: the forum's original style, three official ones (National Day, Tiger, Nature) and the director's imported ones, up to 10, each with a small live preview of its colours and font. A style is an XML file of colour codes and font names only, with no code: "Export my forum colours" saves the current colours as one, "Import a style" shows its preview before applying it, and "Restore previous colours" goes back in one click. The colours now reach every blue of the forum, including the header line, page pills, the moderation summary, and the new topic, report, complaints, locked-forum and registration pages.
- **Colour styles in the plugins section:** styles are published, reviewed, rated and downloaded like plugins and translations, under the new "Colour styles" category, with a preview drawn from the file itself. The plugin guide has a new "Colour styles" chapter.
- **Members choose a style:** when the director allows it, each member picks a style from the side menu (numbered squares in each style's colours; the chosen one shows a check mark, and each square's tooltip gives its number and name). It is saved in their account and changes nothing for other members; visitors always see the forum's style. The side menu keeps the same colours on every page, whatever the style.
- **Subforums**, one level: a forum can sit under another forum of the same category. The parent's row on the front page lists them, adds up their topics, replies and members, and shows their newest last reply and their moderators; the parent's page lists them above its topics.
- **Ranks tab:** rename the staff ranks and change their colours, rename the member levels and their post thresholds, and set the post stars. The colours apply everywhere, dark mode included.
- **Optional email activation:** new members get an activation link by email; they can browse but not post until they activate, and can ask for a new link. The control panel counts the memberships waiting for activation and the director can activate them by hand. Existing members count as activated. Set up the mail (SMTP) first.
- **New-member moderation:** the director sets how many of a new member's first posts wait for approval (0 = off); staff are exempt. Three orange dots on the moderation icon of the dock show posts waiting, and the approver's name is recorded.
- **Custom profile fields:** the director adds fields (text or number) with "Add a new field" next to "Add a new member", and chooses whether visitors or members only see them. Members fill them in their own profile.
- **Pin the side menu:** a pin button in the member card keeps the menu open as a column beside the page on computers.
- **Page size A- A+:** in the display options, from 70% to 150%; the side menu, the dock and the pop-up menus keep their size. Saved on the device.
- **Favourite heart in topics:** a heart at the end of the topic's icon row adds the topic to favourites or removes it, the same list as the ⋮ menu of the forum page.
- **Post icons and editor on phones:** a wrench button at the end of each post's row opens "Post options" with all the post's icons, member options and moderation options apart, in the style's colours. "Icons in this browser" chooses the options button only (the default), the basic icons, or all icons, each on one line; it is saved in the browser. The editor toolbar on phones is one line instead of four: font size, bold, font colour, alignment, bulleted list, image upload and undo, then "⋮ More" with every other tool, so the writing area is larger. Computers are unchanged.
- **Member style in the member data window:** the moderation data window of a member (directors and supervisors) shows the style that member browses with, as its numbered square and name, and says when it is simply the forum's own style. It is read only when the window opens.
- **Registration fields:** region, occupation and age from the registration form are now saved and shown in the profile (all optional).
- **Closing registration works:** unticking "Allow new registrations" now shows a notice instead of the registration pages and refuses sign-ups. Members added from the control panel are not affected. The unused "Allow all members to create topics" switch was removed.
- **Hidden browsing for the director and deputy:** the "Your browsing in the forums" option of the member data page now works, for the forum director and the deputy only. Hidden, they appear in no online list for anyone: not in "Online now", the online members page, the online counter or the peak record, and no online dot shows by their posts. An eye button in the side menu's member card switches it at once (open eye: visible; crossed eye: hidden) and stays in step with the option.
- **Fixes:** a like or quote notice shows once and opening the topic marks it read; links to other sites that look like forum links no longer turn into topic pills; saving the settings no longer sends the mail password back to the page; moving a topic keeps the right last reply, notifies the moderators of the new forum and no longer hangs on locked forums; new supervision messages open the forum's mailbox and count its mail only; the forum windows of the control panel fit the screen and an emoji icon no longer garbles on edit; the empty polls field and tab and the Twitter lines of the moderation menu were removed; the ForumREXAR link of the footer is now `nofollow`; the side menu has one logout button, "Log out" with its icon, in the basic links; the pinned-menu button and the changed page size stay readable in every style; the notice pages (topic or member not available), forum information, forum medals and lost password pages follow the style's colours; typing @ offers only the topic's writers, the forum's staff and the directors, and a typed name finds at most ten other members. The browsing option is locked on "visible" for every other member; the private messages option is locked on "members can send you private messages" until it is enabled in a later version. Backups can be deleted from the control panel to free the disk: a red Delete button beside Restore opens a window that asks the director to type the confirmation words first, and the server checks them too; the member style squares' second row is centred. The site status field of the settings stays on "available to all": the maintenance option, which never closed the forum, is turned off until a complete maintenance mode comes.
- English pack updated.

## 2.2 (November 2026)

Versions now go up in small steps: 2.0 was the second release, 2.1 and 2.2 are the updates after it, and the next stable release is 2.3. Docker tags: `latest`, `v2.2.0`, `2.2.0` and `2.2`.

- **Lists in the editor:** bulleted and numbered lists, with a menu to choose the marker (disc, circle, square, numbers, Roman numerals or letters) and lists inside lists. Markers sit on the reading side.
- **Table headers inside posts** use the same blue as the main category headers on the front page, and keep their dark blue in dark mode, also inside posts with their own colours and in the editor.
- **One version number:** the footer, the control panel badge and the setup wizard all show the version from a single place in the code.

## 2.0 update (November 2026)

- **Supervisor and deputy per main category:** in the control panel's supervision staff, each main category has its own highlighted row where the director sets its supervisor and deputy once; they apply to every forum in the category, and new forums get them automatically. A forum's own settings now hold its name, link and moderators only, and a supervisor or deputy can still be a moderator of particular forums.
- **Search engines see the replies:** each topic page now lists its visible replies as comments in its structured data (schema.org DiscussionForumPosting), so Google reads the whole discussion. Hidden, deleted and waiting replies are left out.
- **Control panel operations log:** each action shows its real time (today, yesterday or the date), and the log shows 10 actions per page with previous and next.
- **Phone notifications (Web Push):** members turn them on per device in their data page and choose the kinds (private messages, replies in followed topics, mentions, quotes, likes). They arrive even with the forum closed and open the right page when tapped. Notifications are encrypted for each device and signed with the forum's own key, made automatically on first start in the data folder and kept in the control-panel backup. The director can turn the feature off in the settings. On iPhone and iPad, members add the forum to the home screen first (iOS 16.4 or later); the forum needs https.
- **Dark mode is saved in the member's account,** so it comes back after logging in again, on any device. Link pills, link cards and quotes inside posts with their own colours now show correctly in dark mode.
- **Abjel** font added to the post fonts (SIL Open Font License, by Obaid), and TTF/OTF fonts are now sent compressed.

- **Fast Arabic-aware search:** posts are kept in a full-text index (SQLite FTS5) that ignores diacritics and hamza forms and finds words with or without the article ("ال", "وال", "بال"...). Searching one million posts went from about 2 seconds to 50 ms. The index is built once at the first start after the update and follows every new, edited or deleted post by itself.
- **Link cards:** a link written alone on its line shows as a card with the page picture, site, title and description; GitHub repositories get their own card. Pages are read once in the background (http/https only, public addresses only, size and time limits) and saved, so nobody waits. A switch in the settings turns cards off.
- **Links:** web addresses written as plain text are now clickable, and links to other sites open in a new tab.
- **Ads for guests only:** a new audience shows an advert to visitors who are not logged in.
- **Member card:** the trace box shows the flag of the IP country next to the masked IP and opens the connection log.
- A member who did not choose a country no longer shows a flag (it used to fall back to the Saudi flag).
- **Dark mode** in deep navy colours, from a moon button in the member card, on computers and phones. Posts that set their own colours keep the contrast their writer chose, and pictures keep their real colours.
- **Faster big forums:** member lookups use an index, a topic page reads only the posts it shows, and the active topics page lists the latest topics (as many as set in the control panel). Measured with one million posts: a 20,000-reply topic opens in 80 ms instead of 21 seconds.
- **Lower memory use** and a compact data file.
- English interface: staff descriptions, the busiest-time line and the default chat rooms are now translated.

- **Drafts:** what members type in a new topic, the quick reply, a topic or reply edit, or a private message is saved in their browser 1.5 seconds after they stop typing. Coming back offers to restore or ignore it. Drafts last 7 days, at most 20 are kept, and they are deleted once the text is posted or when the member logs out.
- **Leave-page confirmation** when a page has unsent text.
- **Connection log** and **login-attempts log** in each member's data page, with masked IP addresses and the country. Lines older than 60 days are deleted automatically.

## 2.0

- **Layout choice:** members can show the home page forums as the classic list or as boxes, on computers and phones.
- **Forum options menu** on each forum box: its supervisor and deputy, copy the forum link, your topics in the forum, and the archive.
- **Posts in an embedded SQLite database:** much lower memory use and fast start-up on large forums; existing data moves over automatically.
- **Deleted items:** delete and restore topics and replies, with a trash page for the director.
- **Ads:** an advert in the header (text or image) with a link, an end date and an audience.
- **Languages:** the whole interface, emails and chat can be translated with XML language packs; automatic right-to-left / left-to-right layout; visitors can choose their language.
- **Plugins:** declarative XML plugins and themes, with a plugin guide.
- Many fixes and smaller improvements.
