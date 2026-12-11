# How It Works

![How it works](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/how-it-works.png)

Activity+ runs entirely in your browser. It talks to your own server through the Mastodon API (via [megalodon](https://github.com/h3poteto/megalodon)), and to a few optional services you add in Settings. There is no Activity+ server: your settings live in your browser's localStorage, and the deployment only serves the app and an optional `/config.json` with provider presets.

Most features are a thin layer over something the Fediverse already has. What Activity+ adds is the layout, some ranking, and joining things up.

| Where | Feature | Status | Built on | What Activity+ adds | You set up |
|---|---|---|---|---|---|
| Topbar | Home: Following, Local, Public, a tab per list | available | Your server's timelines, kept live over its streaming API | Masonry layout, a "new posts" notice, each boosted post shown once | Nothing |
| Home | Catch up | available | The same timelines, paged back up to 12 hours | Filters, sorting by activity, posts grouped by person | The middle step (default 6 hours) |
| Topbar | Profile | available | Account fields, featured tags, endorsements, followers and following | Verified identities on the profile | A Keyoxide server (optional) |
| Topbar | Search | available | Your server's search | Search operators and kind filters | Nothing |
| Topbar | Explore: Discover, Tags, Links | available, greyed where a server has no data | Your server's trending tags and links, or counts from recent posts | Related tags, one page for a tag | Nothing |
| Explore, Waffle | What's Hot | available | Your server's trending posts, or recent local and public posts | Its own ranking and mixing | Nothing |
| Explore, Waffle | People | available | Your server's suggestions or directory, your follows and followers | Friends of friends, ranked by your past interactions | Nothing |
| Waffle | Lists | available | Your server's native lists | Lists as stream tabs, drag people in, one colour per list | Nothing |
| Waffle | Notifications | available | Your server's notifications and read markers | Filters, an unread badge, optional browser notifications | Browser permission |
| Waffle | Settings | available | Your browser; some account settings on your server | One search across all settings, deployment presets | Nothing |
| Waffle | Admin | server admins only | Your server's admin API | One panel for Mastodon, GoToSocial and Pleroma/Akkoma | An admin account |
| Topbar | Groups | coming soon | ActivityPub group accounts, group servers, PeerTube | Joining is following, posting is mentioning the group | Nothing to read; a group provider to post |
| Topbar | Events | coming soon | Event posts from Mobilizon and Gancio, Mobilizon search | Event cards, saving events, calendar files | Mobilizon servers |
| Waffle | Gatherings | coming soon | Jitsi rooms and your direct messages | Invite posts and grouped chats | A Jitsi server |
| Waffle | Places | coming soon | Map links in posts, OpenStreetMap via Nominatim, Wikimedia Commons | Place pages and reviews as ordinary posts | A Nominatim server |
| Waffle | Photos, Pages | not built yet | | | |

## Streams and Catch up

Following, Local and Public are your server's home, local and public timelines (`/api/v1/timelines/home`, `/api/v1/timelines/public?local=true`, `/api/v1/timelines/public`). Your first three lists get their own tabs, using the list timelines.

New posts arrive over the server's streaming API. Activity+ keeps one connection per stream and shares it, and when a connection drops it retries after 1, 2, 5, 10 and 30 seconds before it gives up and leaves you with the normal page. If you are near the top, new posts slide in; further down they wait behind an "N new posts" notice so the page doesn't jump. A post that gets boosted again further down only shows once, and the scroll position stays put when older posts load.

Catch up shows a fixed window instead of the endless scroll: the last hour, a middle step you pick in Settings (6 hours by default), or the last 12 hours. Activity+ pages back through the same timeline until it reaches the start of the window (at most 12 pages), once per visit, with no live updates. You can then filter by originals, replies or boosts, sort by date, replies, favourites, boosts or activity per hour, and see posts grouped by person. When the 12 pages run out before the window does, it says how far back it got. The window is in the address (`?catch-up=6h`), so the Back button leaves it.

## What's Hot

What's Hot starts from your server's trending posts (`/api/v1/trends/statuses`). If the server has none, Activity+ builds a pool from the newest local and public posts instead, without direct messages.

Then it ranks the pool itself:

- Engagement: favourites count once, boosts twice and replies one and a half times, with diminishing returns.
- Conversation: posts with replies get an extra lift.
- Freshness: a post loses half its weight every 8 hours.
- Your taste: a small boost for people you follow, tags you follow and your language.
- Mixing: the same author, tag or link site is penalised on repeat, and no author or tag gets more than two of the top ten.

The result is cached in your browser for 10 minutes. If the server starts rate-limiting, Activity+ backs off instead of retrying.

## Links

Explore > Links shows your server's trending links (`/api/v1/trends/links`). If the server has none, Activity+ builds the list itself from the link cards in recent local and public posts: it groups them by address, counts how many different people shared each one, and sorts by sharers, then boosts, then favourites. That fallback follows the Top Links view in [Phanpy](https://phanpy.social), the Mastodon web client by Chee Aun; thank you. When the server is rate-limiting, Activity+ skips the fallback and says so.

## People

People (in Explore and in the Waffle) has two parts.

Suggestions come from your server (its follow suggestions, or its local directory of active accounts when it has no suggestions).

"People you might know" is worked out in your browser from your own network: accounts followed by some of the people you follow, and followers you haven't followed back. They are ranked by how often you've replied to, mentioned, boosted or favourited them, then by how many of your people follow them. The list is cached for 30 minutes.

## Lists

Lists are your server's own lists, so they work in any other app too. Activity+ shows them as stream tabs on Home, lets you drag several people into a list at once, and gives each list a colour by its position. Mastodon only lets you add people you follow. Pixelfed has no lists, so the feature is greyed there.

## Notifications

Notifications come from your server. The read state uses the server's notification marker, so another app that uses markers stays in sync; servers without markers fall back to remembering it in your browser. The filters (All, Mentions, Faved, Boosted) work in the app. "Clear all" uses the server's clear call where there is one, marks everything read on Firefish, and is greyed where the server can't do either.

Browser notifications are optional: Activity+ asks for permission and shows them while the app is open. Settings also edit your server's push notification alerts.

## Profiles

The About tab shows the account's profile fields, featured tags, the accounts it endorses (Mastodon 4.4 and newer) and when it was last active. The sidebar shows which of your followers also follow this person. Photos and Videos are the account's media posts.

If a profile links a Keyoxide identity, Activity+ asks the Keyoxide server you set in Settings to verify it, and only shows claims that point back at this account. Without a Keyoxide server there are no verified links.

## Search

Search is one call to your server's search. On top of it, Activity+ understands Mastodon's search operators (`from:`, `has:`, `is:`, `language:`, `before:`, `after:`, `during:`, `in:`), checks them before sending, and adds its own kind filters: `!person`, `!post`, `!tag`, `!event`, `!place` and `!group`. Those filters are stripped before the request and only narrow the results. Because servers differ (GoToSocial supports only `from:`, Pleroma and Akkoma search only public posts, Pixelfed has no post search), the search page knows what your server can do.

Searching for places asks Nominatim, events ask your Mobilizon servers, and groups are resolved by handle or found in your group servers' directories.

## Admin

Admin talks to your server's admin API. There are three families: Mastodon (also used for Friendica and Firefish), GoToSocial (which can also edit the instance) and Pleroma/Akkoma (with their own user and role calls). The panel only becomes available if your account has an admin role and the server answers an admin request; Activity+ then asks for the admin permissions in a second consent step. Pixelfed has no admin panel here.

## Groups (coming soon)

A group is a Fediverse account of the type Group, such as a Lemmy community. You don't need a group provider to use groups: Activity+ finds a group through your server's search, or through WebFinger on your server and then on the group's own server. Joining a group follows it, the members are its followers, and the group's posts are its timeline. All of that goes through your own server.

To post in a group you need a group provider set up in Settings. A post to a group is a public post that starts with `@group@domain`; the group shares it with its members.

Group providers are servers that host groups (a Mastodon-style directory or a Lemmy server) or single group handles. Besides posting, they fill the suggestions on the Groups page. When your server shows no posts for a Lemmy community, Activity+ reads the posts straight from the Lemmy server, read only. PeerTube channels show up as groups too, with their videos.

## Events (coming soon)

Activity+ recognises event posts from Mobilizon and Gancio by their address. For Mobilizon it fetches the full event; for Gancio it reads what the post says. The Events page scans three pages of your home timeline for events, and the "Groups' events" tab asks the Mobilizon servers you add in Settings.

There is no real RSVP: "Join" opens the event on its own server, where you register. "Interested" is remembered in your browser only. Any event can be saved as a calendar file (`.ics`), made in your browser, that works with every calendar app. An event's wall shows the replies and the posts with its hashtag.

## Gatherings (coming soon)

Video calls use a Jitsi server you set in Settings (or the deployment presets). Starting a call opens a new room on that server and fills in a post that invites people; nothing is posted until you send it. Chats are your direct messages, grouped by who is in them; sending a message is a direct post that mentions the others. Livestreams link out to Owncast, Twitch or Picarto, and "Announce livestream" also only fills in a post.

## Places (coming soon)

Places needs a Nominatim server (OpenStreetMap search) in Settings; without one it is off. Activity+ looks for places in posts: an OpenStreetMap link first, then coordinates from map links (including `geo:` links), then a plain "latitude, longitude" line, then a line starting with 📍. It looks them up on Nominatim, at most once a second, and caches the result for a day. Place photos come from Wikimedia Commons.

Reviews are ordinary posts: a star rating in the text, a 📍 line with the place, its OpenStreetMap link and the hashtag `#PlaceReview`. Any app can read them. A place shows an average once it has three reviews. The Places pages collect `#PlaceReview` posts, places from your home timeline and your direct messages, and your own posts.

## Settings and presets

Settings are stored in your browser, per browser. Some account settings (default post privacy, sensitive media, discoverability, featured tags, push alerts) are saved on your server instead, so they follow your account.

Whoever runs a deployment can preset group, video and identity providers with environment variables (see [Configuration](Configuration)). You see those in Settings, read only. For groups, the preset servers come first and yours follow; for video and identity, your own choice wins and the preset is the fallback.

## Which server you are on

Activity+ reads your server's version to tell Mastodon, Pleroma and Akkoma, GoToSocial, Pixelfed, Friendica and the Firefish family apart, and remembers it for a day. That decides what is greyed out: no lists on Pixelfed, no tag trends on GoToSocial, fewer Explore tabs on Pixelfed, Friendica and Firefish, and the right admin and "clear all" calls. See [Server Support](Server-Support).
