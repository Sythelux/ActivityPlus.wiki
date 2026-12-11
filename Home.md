# Activity+

*The social network+ you knew in 2013, now on the Fediverse.*

Activity+ is a web client for Mastodon and other servers that speak the Mastodon API (Pleroma, Akkoma, GoToSocial and similar). It borrows the look of 2013 social networks: cards on a masonry stream, lists you sort people into, groups, and a share box that opens out of the stream.

It is built with SvelteKit 2, Svelte 5 and TypeScript, talks to your server through [megalodon](https://github.com/h3poteto/megalodon), and is MIT licensed. The source is at https://github.com/Sythelux/ActivityPlus.

## Status

Pre-alpha. Timelines, profiles, notifications, compose, lists, settings and the admin pages work against a real server. Events, Groups, Gatherings and Places exist but are greyed out in this release, and Photos and Pages are not built. See [Feature Tour](Feature-Tour) for the details. Expect rough edges and changes between versions.

## Pages

- [Installation](Installation): run it with bun, or as a container.
- [Configuration](Configuration): environment variables and the per-user providers in Settings.
- [Feature Tour](Feature-Tour): what each bar, tab and tile does.
- [Server Support](Server-Support): what the code does for each kind of server.
- [Contributing](Contributing): scripts, checks, commit style, translations.
- [FAQ](FAQ)
