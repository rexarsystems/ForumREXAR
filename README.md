# ForumREXAR

[![Docker image version](https://img.shields.io/docker/v/forumrexar/forumrexar?sort=semver&label=docker)](https://hub.docker.com/r/forumrexar/forumrexar)
[![Docker pulls](https://img.shields.io/docker/pulls/forumrexar/forumrexar)](https://hub.docker.com/r/forumrexar/forumrexar)
[![Platforms](https://img.shields.io/badge/platforms-amd64%20%7C%20arm64-blue)](https://hub.docker.com/r/forumrexar/forumrexar/tags)

**A self-hosted forum engine for classic, structured forums, with the live feel of today's community apps.**

ForumREXAR is written in Go and ships as a single Docker image. Members and posts are kept in an embedded SQLite database, so there is no external database, cache server or search service to set up. It speaks many languages, flips its whole layout between right-to-left and left-to-right, and can be extended with safe, declarative XML plugins.

- **Website:** https://forumrexar.com
- **Live demo:** https://demo.forumrexar.com (sign in with one click as a member, a moderator or the forum director; the demo resets itself every hour)
- **Guides:** installing, the staff, appearance, live chat, notifications, polls and tags, videos, importers and plugins, on [forumrexar.com](https://forumrexar.com/#guide)
- **Community:** https://forum.rexar.net
- **Docker image:** [`forumrexar/forumrexar`](https://hub.docker.com/r/forumrexar/forumrexar) (amd64 and arm64)

## New in 2.7

- **Your tasks, for the staff:** one page with every request waiting on your decision (penalties, medals, name changes, reports, forum mail, posts waiting for approval), the oldest first, with approve and reject right in the list. Late requests reach the director on their own.
- **Sign in with Google and Microsoft:** visitors register with their account and members link theirs for one-click sign-in. No outside script is loaded in the forum pages.
- **Member signatures:** turned on by the director, with limits on length, lines, links and pictures, and a live preview while writing.
- **Followed forums:** follow up to 30 forums and find their new topics on one page, counted on a bottom bar icon.
- **A third home layout, List:** the forums with a side column of the latest posts, stats and who is online. The director picks the layout everyone sees by default.

Every change, version by version: [CHANGELOG.md](CHANGELOG.md).

## Screenshots

**Home page:** categories, forums, staff for each forum, and who is online.

![Home page](docs/screenshots/home.png)

**Active topics,** with the side menu: language, layout, and the dark mode button in the member card.

![Active topics](docs/screenshots/active-topics.png)

**A topic,** with the writer cards and staff titles.

![Topic](docs/screenshots/topic.png)

**Moderation tools and the reply editor.**

![Reply editor](docs/screenshots/reply-editor.png)

**Dark mode,** on computers and phones.

<p><img src="docs/screenshots/dark-mode.png" alt="Dark mode" width="74%"> <img src="docs/screenshots/dark-mode-phone.png" alt="Dark mode on a phone" width="24%"></p>

**Control panel:** supervisors, deputies and moderators for each forum.

![Control panel](docs/screenshots/admin-staff.png)

---

## Features

### Community
- Categories, forums and topics in the classic forum layout, with pinned, featured, locked and hidden topics.
- **Subforums** (one level), listed in their parent forum's row with its totals and newest reply.
- **Pin the side menu** beside the page on computers, and **page size A- A+** (70% to 150%) for comfortable reading.
- A per-member choice between the classic forum list and a boxed layout of the forums.
- Quick reply with a full rich-text editor, quotes, @mentions, likes and topic follow.
- **Videos in posts** with the forum's own player: resume where you stopped, theatre mode, speeds, picture in picture, a small floating player while scrolling, and a view counter. Files stay in the forum folder or go to Cloudflare R2, so watching costs your server nothing.
- **Hashtags** for each forum, **related topics**, and **best answers** that mark a topic as solved.
- **Polls** and **topic tags** set up by the staff, with browsing by tag.
- **Share a topic** on social networks, and a **preview** of a new topic before publishing it.
- **Friends:** requests accepted by both sides, and a page with your friends' topics, replies and likes.
- **Drafts:** what you type in a topic, reply, edit or private message is saved in your browser, and you are asked before leaving a page with unsent text.
- **Dark mode:** a moon button in the member card turns the forum dark, on computers and phones, keeping the colours members chose in their posts readable. The choice is saved with the member's account.
- Private messages with inbox, outbox and trash.
- A multi-room **live chat**.
- Member profiles, medals, titles, post styles and name-change requests.
- **Fast Arabic-aware search** for members: an embedded full-text index that ignores diacritics and hamza forms and finds words with or without the article (searching a million posts takes about 50 ms).
- **Link cards:** a link written alone on its line shows as a card with the page picture, title and description (GitHub repositories included). Pages are read once in the background with strict safety limits, and the director can turn cards off. Links to other sites open in a new tab.

### Real-time engagement
- Instant notifications for replies in followed topics, mentions, quotes, likes and private messages, pushed to the browser as they happen.
- Unread counters in the bottom bar, a floating alert and optional notification sounds.
- **Phone notifications (Web Push):** members turn them on per device and choose which kinds they get; they arrive even with the forum closed, on Android, iPhone (added to the home screen) and computers. No app store and no third-party account needed.

### Moderation
- Directors, deputies, category supervisors, their deputies and forum moderators, each limited to the forums they are assigned to.
- Pin, lock, hide, delete and restore topics and replies, with a trash for deleted items. Staff can also publish a topic hidden.
- Moderation messages sent in the forum's name, member reports and a complaints box per forum.
- Penalties with a history, and a full change history for every topic.
- **New-member moderation:** a new member's first posts can wait for approval, with a live counter for the staff; waiting replies are listed on the forum page itself.
- **Reply limit** per topic, and a monthly **forum statistics** list the director can turn on.
- **Maintenance mode (read only):** everyone can still read the forum while writing is paused, for a set time or until the director turns it off.
- **Optional email activation** of new memberships, and a switch to close registration.

### Customisation
- **Appearance tab:** change the colours of every page and upload your own font, with dark-mode colours made automatically.
- **Ready-made styles:** apply a colour style in one click, or export your colours as a small XML file and share it; the plugins section has a "Colour styles" category.
- **Ranks tab:** rename the staff ranks and member levels, and change their colours, post thresholds and stars.
- **Custom profile fields** (text or number), shown to visitors or to members only.

### Languages and direction
- Every page, email, chat message and notice can be translated.
- The whole layout switches between **RTL** and **LTR** with the language.
- Language packs are single **XML files**: export one from the control panel, translate it and share it; it imports in one click.
- Visitors and members can pick their language when the director allows it.

### Moving from another forum
- Built-in importers move a forum from **vBulletin 3 or 4** or **XenForo 1 or 2** into a new ForumREXAR: members keep their numbers and can sign in with their old passwords. [Guide](https://forumrexar.com/guide/importers.html)

### Plugins
- A plugin is one **XML file**, with no JavaScript or Go code. You declare what it shows and where, and the forum checks it and shows it safely.
- Hooks across the home page, forums, topics and profiles, built-in data sources, settings forms and themes.
- See [docs/plugins.md](docs/plugins.md) and the [examples](plugins/examples).

### Under the hood
- Go backend, single binary, multi-architecture Docker image (amd64, arm64).
- Members and posts in an embedded pure-Go SQLite database (WAL mode); no PostgreSQL, MySQL or Redis.
- Built for large forums: pages read only the posts they show, so a forum with a million posts runs in about 360 MB of memory.
- Hashed passwords, signed sessions, login rate limiting, a connection log and a login-attempts log for every member.
- Built-in backups from the control panel.

---

## Quick install

On a fresh **Ubuntu** or **Debian** server (amd64 or arm64):

```bash
curl -sSL https://forum.rexar.net/cdn/2026/install.sh | sudo bash
```

The forum starts on port **38980**. Open `http://YOUR-SERVER-IP:38980` and the setup wizard will guide you.

With your own domain and a free SSL certificate (Nginx + Let's Encrypt are set up for you):

```bash
curl -sSL https://forum.rexar.net/cdn/2026/install.sh | sudo REXAR_DOMAIN=forum.example.com REXAR_EMAIL=you@example.com bash
```

### Docker Compose

Prefer to do it yourself? Use the [docker-compose.yml](docker-compose.yml) in this repository:

```bash
mkdir forumrexar && cd forumrexar
curl -sSLO https://raw.githubusercontent.com/rexarsystems/ForumREXAR/main/docker-compose.yml
docker compose up -d
```

### Updating

```bash
cd /opt/forumrexar
docker compose pull && docker compose up -d --force-recreate
```

Your data lives in the `data` and `uploads` folders next to `docker-compose.yml` and is kept across updates.

More details: [docs/installation.md](docs/installation.md).

---

## Translating ForumREXAR

1. In the control panel open **Languages** and export a pack (or start from [languages/en.xml](languages/en.xml)).
2. Translate the `<text>` of each phrase; keep `<ar>` as it is.
3. Import your file in the control panel, then share it with the community.

Full rules: [docs/languages.md](docs/languages.md).

## Writing a plugin

Start with the five-minute example in [docs/plugins.md](docs/plugins.md), or open one of the [example plugins](plugins/examples) and change it.

---

## Feedback and support

- Bugs and ideas: [open an issue](../../issues/new/choose).
- Questions and discussion: https://forum.rexar.net

## License

ForumREXAR is **free to use** on your own servers. The forum engine is **closed source**; this repository holds its documentation, installer, language packs and plugin examples.

The language packs and plugin examples in this repository may be freely used, changed and shared.

© 2026 rexar.net. All other rights reserved.
