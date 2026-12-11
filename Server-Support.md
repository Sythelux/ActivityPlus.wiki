# Server Support

Activity+ talks to the standard Mastodon client API through megalodon. On sign-in it works out what kind of server it is and caches the answer for 24 hours.

## How a server is recognised

`src/lib/api/detect.ts` asks `/api/v1/instance` and looks at the version string. It recognises Pixelfed, GoToSocial, Pleroma or Akkoma (both count as `pleroma`), Firefish-family servers (Firefish, Iceshrimp, Calckey, Foundkey) and Friendica. If the version string says none of these, it falls back to megalodon's detector. If that fails, it assumes Mastodon.

## What the code does differently

| Server | Behaviour in the code |
|---|---|
| Mastodon | The default. Everything is enabled. Admin uses `/api/v1/admin/accounts`; account role changes and instance editing are not offered because Mastodon has no REST API for them. |
| Pleroma, Akkoma | Admin uses `/api/v1/pleroma/admin/users`. Admins can grant and revoke roles and lift suspensions. Instance settings are not edited. |
| GoToSocial | Account lookup uses `lookupAccount`, since search is not available. Admin works with narrower semantics: exact-match filters, suspension cannot be undone from the API, no role changes. Instance title and descriptions can be edited. |
| Pixelfed | Lists return nothing. In Explore, Tags and People are greyed out. The admin panel is not offered. |
| Friendica, Firefish family | In Explore, Tags is greyed out. Admin uses the Mastodon shape as a best guess. |

Other details:

- Explore's Hot and Links tabs are enabled everywhere; if the server lacks the data, Activity+ builds it client-side.
- Groups do not use a server API. A group is a Fediverse actor of type `Group`, found through account search and WebFinger, so group support depends on the group's own server, not yours.
- Events come from Mobilizon instances you add in Settings. Only Mobilizon is supported.

## Not tested

The code has branches for Pixelfed, Friendica and the Firefish family, but they have not been tested against live servers for this page. Treat them as untested. The same goes for server types the detector does not name: they are treated as Mastodon-compatible and may work.

If something breaks on your server, please [open an issue](https://github.com/Sythelux/ActivityPlus/issues) with the server software and version.
