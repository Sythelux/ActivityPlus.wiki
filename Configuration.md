# Configuration

There are two layers. The person deploying Activity+ sets environment variables. Each user can then add their own providers in Settings.

## Environment variables

Defined in `.env.example`. Copy it to `.env.local` for local runs, or pass the variables to the container.

| Variable | What it does |
|---|---|
| `PUBLIC_ORIGIN` | Public address of the deployment, no trailing slash. Link previews (Telegram, Signal, WhatsApp, Mastodon, Discord) need an absolute image URL for the app card. Read at runtime, so a restart applies it. Unset, the image URL is relative and Signal on Android and WhatsApp show the card without its picture. |
| `PUBLIC_ACTIVITYPLUS_GROUP_PROVIDERS` | Comma-separated group servers or group handles that feed the suggestions on the Groups page. |
| `PUBLIC_ACTIVITYPLUS_VIDEO_PROVIDERS` | Comma-separated Jitsi servers for video calls. |
| `PUBLIC_ACTIVITYPLUS_IDENTITY_PROVIDERS` | Comma-separated Keyoxide instances for verifying linked identities on profiles. |

The three provider variables are served to the browser by the `/config.json` endpoint and shown read-only in Settings under "Set by your server admin". They are read when the server starts: change them, restart, no rebuild. Empty or unset means nothing is configured.

How they combine with a user's own entries:

- Group providers: the admin's entries come first and are locked. The user's additions follow.
- Video and identity providers: the user's own choice wins. The admin's value is the fallback when the user set nothing.

Example:

```sh
podman run --rm -p 3000:3000 \
  -e PUBLIC_ORIGIN=https://plus.example.org \
  -e PUBLIC_ACTIVITYPLUS_GROUP_PROVIDERS=groups.example.org,@art@gallery.example \
  -e PUBLIC_ACTIVITYPLUS_VIDEO_PROVIDERS=meet.example.org \
  -e PUBLIC_ACTIVITYPLUS_IDENTITY_PROVIDERS=keyoxide.example.org \
  activityplus
```

## Providers in Settings

Open Settings > Services. These are optional and off until you fill them in. They are stored in your browser's localStorage, so they are per browser, not per account.

| Setting | What goes in it |
|---|---|
| Group providers | Servers that host groups, or single group handles. They fill the suggestions on the Groups page. |
| Video call providers | Jitsi servers, used for gathering video calls. Calls stay off until you add one. |
| Livestreams | Your Owncast server, or your channel on Twitch or Picarto. Adds an "Announce livestream" button to the share box. |
| Event servers | Mobilizon instances whose public events appear in the "Groups' events" tab. Only Mobilizon is supported. |
| Place search (maps) | A Nominatim instance, for example `nominatim.openstreetmap.org`. Turns Places on. Requests follow Nominatim's one-request-per-second policy. |
| Map tiles | A tile URL template with `{z}/{x}/{y}`, for the click-to-load map preview. Empty means text-only place cards and no tile requests. |
| Home area | The town or city that "Recommended places near ..." is about. You type it and it is looked up once; it never uses your location. |
| Identity verification (Keyoxide) | A Keyoxide instance used to verify linked accounts (Matrix, XMPP, Bluesky and others) on profiles. |

Events, Groups, Gatherings and Places are greyed out in this release regardless of these settings. See [Feature Tour](Feature-Tour#coming-soon).

## Other settings

Settings has eight categories: Account, Posting and privacy, Appearance, Timeline, Notifications, Lists tags and filters, Services, and About. Among them: interface language (six locales), light or dark theme, multi-column or single-column timeline with a column limit (Auto by default), reduced motion, and per-type notification toggles for the in-app list and for desktop notifications. The catch-up window's middle step is a whole number of hours from 1 to 12, default 6.
