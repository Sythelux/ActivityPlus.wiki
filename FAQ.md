# FAQ

## Why are Events, Groups, Gatherings and Places greyed out?

They work, but they need more testing. Events, Gatherings and Places also need a second service set up in Settings (an event, video or maps provider); Groups needs a group provider only for posting. This release keeps them off. See [Coming soon](Home#coming-soon).

## Why are Photos and Pages greyed out?

They are not built yet.

## Why is a button greyed out instead of missing?

Activity+ greys out what a server cannot do and shows a tooltip with the reason, rather than removing it. The interface then looks the same on every server.

## Which servers does it work with?

Mastodon is the main target. Pleroma, Akkoma and GoToSocial have specific handling in the code. Pixelfed, Friendica and Firefish-family servers have some handling but are untested. See [Server Support](Server-Support).

## Is it a PWA?

It ships a web app manifest (name, icons, standalone display, start URL `/`), so browsers can install it.

## Where is my data stored?

In your browser's localStorage: your sign-in token and server, your settings and your providers. The Activity+ server stores nothing and sets no cookies. The consequence is that settings are per browser and are not shared between devices. Your posts, lists and follows live on your Fediverse server as usual.

## Do I need to host anything to use it?

You need somewhere to serve it, either `bun run dev` or the container. You sign in to an existing Fediverse server. Activity+ does not provide accounts.

## Why does Admin look disabled?

Admin is enabled only when your account is an admin on the server. Anything else shows it greyed out with a tooltip. If you are an admin, clicking it may send you through a second authorization to grant admin scopes.

## Which languages are available?

English, German, Japanese, and Chinese in three variants (zh-cn, zh-hk, zh-tw). Change it in Settings > Appearance.

## How do I report a bug?

On [GitHub Issues](https://github.com/Sythelux/ActivityPlus/issues).
