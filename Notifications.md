# Notifications

Notifications show up in two places that share one list: the bell panel in the Topbar, and the Notifications page (Waffle > Notifications). A new notification, a refresh or a clear in one is visible in the other without a reload.

![The Notifications page](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/screenshots/notifications.png)

## The bell panel

The bell opens a panel under it with your latest notifications (the newest 20). A Refresh button reloads them, and See all opens the Notifications page. Escape or a click outside closes the panel. While you are signed in, Activity+ keeps your server's streaming connection open, so new notifications arrive live and the badge stays current even when the panel is closed.

The badge on the bell is the number of unread notifications, not the number in the list.

## The Notifications page

Four filters sit in the Menubar: All, Mentions, Faved and Boosted.

- Mentions keeps mention notifications.
- Faved keeps favourites.
- Boosted keeps boosts.
- All shows everything your settings allow.

The page fetches one list and filters it in your browser, so switching filters sends no request. Each filter has its own empty message. The filter is part of the address (`/notifications?filter=mentions`).

Which types appear at all is decided by Settings > Notifications, in the "Show in Notifications" column. A type you switch off there does not show in the panel or the page.

## Unread and read state

Activity+ tracks one position: the newest notification you have been shown and have read. Everything newer is unread.

That position is stored on your server as the notifications marker (`/api/v1/markers`), the same marker other apps read and write. Read a notification in another app that uses markers and the badge here follows; read them here and the other app follows. It is also kept in your browser, so the badge is right as soon as the page loads, before any request finishes.

The position moves when you look, not when notifications merely arrive. It is published when you open or close the panel, open the Notifications page, or hide the tab. A background fetch at startup does not mark anything read. Activity+ never marks past the newest notification it actually showed you.

If your server does not support markers, the read position stays in this browser only. Activity+ remembers that for a day and then tries the server again.

## Clear all

A Clear all button sits at the bottom of the panel and on the page. What it does depends on your server:

- Mastodon, GoToSocial, Pleroma/Akkoma and Friendica: it deletes every notification. Because that cannot be undone, and follow notifications go too, the first click only asks for confirmation.
- Firefish: the server's call marks everything as read and deletes nothing, so the button is called Mark all read and the notifications stay.
- Pixelfed: the server has no such call, so the button is not shown.

If it fails, nothing changes and you are told so.

## Browser notifications

Browser notifications show a system notification (who, a snippet, their avatar) for new activity while Activity+ is open in a tab. Turn them on with the Desktop notifications toggle in the panel or the Desktop alerts switch in Settings > Notifications. The first time, your browser asks for permission. If the browser blocks it, the setting says so ("Blocked by your browser, enable notifications in its settings"), and if the browser cannot show notifications at all, it says that instead. Both are greyed with the reason.

Activity+ uses the live stream first and checks every 60 seconds as a fallback. The first check only records what already exists, so you are not flooded when you turn it on.

Settings > Notifications has one row for each of nine types: mention, post on your profile, boost, favourite, follow, follow request, poll ended, edit of a post you boosted, and account move. Each row has two switches. "Show in Notifications" controls the panel and page. "Desktop alert" controls the browser notification, and it is greyed while desktop alerts are off.

## Push alerts

If your account already has a Web Push subscription on the server, the Desktop alert switches are also written to it, so the server stops or starts sending those alerts. This covers mentions, favourites, boosts, follows and polls. Activity+ only changes an existing subscription. It does not create one. For types the server does not send over push, the table carries an asterisk and the note "This server does not send these to your browser."
