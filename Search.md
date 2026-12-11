# Search

Search runs on your server's own search. Activity+ adds a small query language on top, checks what you typed before sending it, and tells you when your server cannot answer part of it. You need to be signed in: the search endpoint needs a token, so signed out, every kind is greyed with "Sign in to search."

![Search results for a query that uses an operator](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/screenshots/search.png)

## The search box and the results page

The box in the Topbar opens a panel as you type (from two characters), with a few results of each kind: up to 6 people, 6 posts and 4 hashtags. Press Enter for the full results page. On a narrow screen (480 pixels or less) the Topbar search is a link to the page.

The results page is at `/search?q=...`, so a search can be bookmarked, shared and reloaded, and Back returns to it. It shows everything the query found, with a tab to limit the results to one kind. Paging is only offered once you have limited the results to one kind (24 per page), because the server ignores paging on a mixed search. The panel also lists your recent searches.

Pressing Enter also lets your server look up remote handles and pasted post links. While you type in the panel, it does not.

## Mastodon operators

These are the operators Mastodon documents, and the only ones Activity+ offers. Put them next to your words.

| Operator | What it does | Example |
|---|---|---|
| `has:` | Posts with an attachment: media, image, video, audio, poll, link or embed | `has:image sunset` |
| `is:` | Posts that are sensitive, a reply, or a quote | `is:reply coffee` |
| `from:` | Posts by one person; `from:me` for your own | `from:me garden` |
| `language:` | Posts in one language, as a code | `language:de wetter` |
| `before:` | Posts older than a date | `before:2026-01-31 garden` |
| `after:` | Posts newer than a date | `after:2026-01-01 garden` |
| `during:` | Posts inside a day, month or year | `during:2026-01 garden` |
| `in:` | Which index: `all`, `library` (your own interactions), `public` | `in:library recipe` |

You can also use "quoted phrases", and put a minus in front of a word or operator to exclude it (`-spoiler`). `#tag` and `@person` work as usual. Dates are written as 2026, 2026-01 or 2026-01-31. Ranges are not supported. Operators that filter posts need your server's full-text search for posts.

The Operators help page (Help in the Waffle, `/search/operators`) lists these and shows which ones your server can answer.

## Kind filters

A word starting with ! narrows the search to one kind. It is handled in your browser and never sent to the server as text.

| Filter | Searches |
|---|---|
| `!person` | People |
| `!post` | Posts |
| `!tag` | Hashtags |
| `!event` | Events, by name |
| `!place` | Places, by name |
| `!group` | Groups |

`!person sam` looks only for people called sam. A filter on its own, like `!event`, browses that kind instead of searching for a word. The operators above only make sense for posts, so they are not offered when you narrowed to another kind.

## Checked before it is sent

Activity+ checks the query first and refuses to send one that cannot work, with a hint in the box:

- An operator with nothing else to search for, like `has:media` alone. Add a word. (`from:me` and `in:library` are allowed alone, since they already name a scope.)
- A date that does not exist, or a range. Use 2026, 2026-01 or 2026-01-31.
- An operator with no value, or a value the server does not support for `has:`, `is:` or `in:`. Pick one from the list.

Some mistakes are only hints, and the text is searched as an ordinary word: an unknown prefix such as `foo:bar`, a language that is not a code like `de` or `en-US`, a value the server does not support for `has:` or `is:`, an unknown ! filter.

## What differs per server

| Server | Posts | Operators |
|---|---|---|
| Mastodon, Friendica, Firefish | Full search, if the server has it switched on | All |
| Pleroma, Akkoma | Public posts only | None are sent; the server uses its own syntax |
| GoToSocial | Your own posts and replies to you | `from:` only |
| Pixelfed | No post search | None |

People and hashtags can be searched on all of them. When post search is off on a Mastodon server, Activity+ finds out by sending a test query once a day, remembers the answer, and says so in the interface: "This server has post search switched off. You can still find people and hashtags." If it cannot find out, it offers everything and explains after the fact. An operator your server does not parse is left out of the query rather than sent as literal words, with a note saying so.

## Events, places and groups

These three kinds depend on features that are greyed out as coming soon in this release, and on settings you add yourself:

- Events need an event server in Settings. Where the server has a search, Activity+ uses it. Where it only has a listing, Activity+ filters its recent events and says so. Event search runs when you press Enter.
- Places need a place search provider in Settings and also run only on Enter, because map services ask for no per-keystroke requests.
- Groups need group servers or handles in Settings. There is no text search for groups in the Fediverse, so a full handle is resolved, and anything else filters the group directories you set up. This runs on Enter as well.

Without the setting, the kind is greyed and says what to add.
