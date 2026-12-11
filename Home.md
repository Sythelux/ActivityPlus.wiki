# Activity+

*The social network+ you knew in 2013, now on the Fediverse.*

Activity+ is a web client for Mastodon and other servers that speak the Mastodon API (Pleroma, Akkoma, GoToSocial and similar). It borrows the look of 2013 social networks: cards on a masonry stream, lists you sort people into, groups, and a share box that opens out of the stream.

It is built with SvelteKit 2, Svelte 5 and TypeScript, talks to your server through [megalodon](https://github.com/h3poteto/megalodon), and is MIT licensed. The source is at https://github.com/Sythelux/ActivityPlus.

## Status

Pre-alpha. Timelines, profiles, notifications, compose, lists, settings and the admin pages work against a real server. Events, Groups, Gatherings and Places exist but are greyed out in this release, and Photos and Pages are not built. See [Coming soon](#coming-soon) below for the details. Expect rough edges and changes between versions.

## Feature tour

![Feature tour](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/tour.png)

The shell has three parts: the Topbar says where you are, the Menubar under it picks a slice of that place, and the Waffle (the grid icon at the right end of the Topbar) opens everything else.

### Topbar

Five destinations are always there:

- Home: your timeline.
- Profile: your own profile. Signed out, it is greyed with a hint to sign in.
- Explore: trends and discovery.
- Events: greyed out for now.
- Groups: greyed out for now.

The Topbar also has the search field, a Share button that opens the composer, the notifications panel and the Waffle. On narrow screens the labels shrink to icons and the search field becomes a link to the search page; every destination stays reachable. When you are inside an area that only lives in the Waffle (Settings, Notifications, Gatherings, Places, Admin), a sixth link for that area appears while you are there and goes away when you leave.

### Menubar

The Menubar changes with the area:

| Area | Tabs |
|---|---|
| Home | Following, Local, Public, up to three of your lists, then More (all lists). Ends with a Catch up button. |
| Profile | About, Posts, Photos, Videos |
| Explore | Discover, Hot, Tags, People, Links |
| Groups | My groups, Suggested, a tab for each group server you use (up to three, then More). My groups has a filter button. |
| Events | Upcoming, Your events, Groups' events, Past |
| Places | Discover, Following, Your reviews. A single place has About, Posts, Photos. |
| Settings | Account, Posting and privacy, Appearance, Timeline, Notifications, Lists tags and filters, Services, About, plus a search button |
| Notifications | All, Mentions, Faved, Boosted |
| Admin | Accounts, Instance. Accounts has a filter button. |
| A single post | Thread |

Catch up shows a bounded, finite window of a stream tab (1 hour, a middle step you set in Settings, or 12 hours) instead of the endless scroll. It is a query parameter on the same page, so the Back button leaves it.

### Waffle tiles

| Tile | What it does |
|---|---|
| People | Suggested people to follow (Explore > People). |
| What's Hot | Posts ranked client-side from what your server returns (Explore > Hot). |
| Lists | Your lists. Drag people into them; each list becomes a tab on Home. |
| Notifications | Mentions, boosts, favourites, follows and the rest, with the four filters above. |
| Settings | The eight settings categories. |
| Admin | Account and instance administration, for server admins. See below. |
| Gatherings | Start a video call (Jitsi) or announce a livestream, and chat in private conversations. Greyed out for now. |
| Places | Search and review places on a map, using Nominatim. Greyed out for now. |
| Groups | Join and read Fediverse groups. Greyed out for now. |
| Photos | Greyed out: not built yet. |
| Pages | Greyed out: not built yet. |

### Coming soon

These are greyed out in this release, with a "Coming soon" tooltip:

- Events, Groups, Gatherings and Places. They work, but they need more testing before a release turns them on. Events, Gatherings and Places also need a second service in Settings (an event, video or maps provider); Groups needs a group provider only for posting.
- Photos and Pages. They are not built yet.

Admin is separate: it is greyed unless your account is an admin on the server you are signed in to.

How they work once enabled (the full story is on [How It Works](How-It-Works)):

- Groups are Fediverse group actors. Joining follows the group and reading needs nothing else. Posting means mentioning `@group@domain` in a public post, which needs a group provider in Settings.
- Events lists public events from Mobilizon servers you add.
- Gatherings needs a Jitsi server or a livestream channel added in Settings.
- Places needs a Nominatim server in Settings. Without one the tile is greyed with that reason.

The list lives in `COMING_SOON_PATHS` in `src/lib/constants.ts`. Emptying it turns them all on.

### Grey, not hide

If a server cannot do something, or you are not allowed to, Activity+ shows the control greyed out with a tooltip that says why. It does not remove it. That keeps the app the same shape on every server. Examples in the code: Explore tabs a server lacks, Photos and Pages, Places without a map provider, Admin for non-admins.

## Pages

- [Installation](Installation): run it with bun, or as a container.
- [Configuration](Configuration): environment variables and the per-user providers in Settings.
- [How It Works](How-It-Works): what each feature is built on and what Activity+ adds.
- [Catch Up](Catch-Up): read a stream back over a fixed window, then sort, filter and group it.
- [What's Hot](Whats-Hot): where popular posts come from and exactly how they are ranked.
- [People](People): suggested accounts and "people you might know", and how they are ranked.
- [Lists](Lists): your server's lists, how to fill them, and how they appear on Home.
- [Search](Search): operators, kind filters and what each server can answer.
- [Hashtags](Hashtags): the tag tab on a card, the tag face, and how related tags are found.
- [Notifications](Notifications): the bell, the filters, read state and browser alerts.
- [Server Support](Server-Support): what the code does for each kind of server.
- [Contributing](Contributing): scripts, checks, commit style, translations.
- [FAQ](FAQ)
