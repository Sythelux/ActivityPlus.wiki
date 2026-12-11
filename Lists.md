# Lists

Lists are your server's own lists. Activity+ does not keep a private copy, so a list you make here shows up in any other app on the same account, and the reverse. A list is a group of people you follow, with a timeline of only their posts.

![The Lists page with the list editor](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/screenshots/lists.png)

## The Lists page

Open Lists from the Waffle, or choose More on Home's Menubar. The page shows your lists as coloured discs with the name and the number of members inside. Under them are the people you follow.

Each list gets its colour from its position in the row: the first is green, the second orange, the third purple, then azure, red-orange and blue, after which the colours repeat. A list keeps its colour as long as the order of the row does not change. The colour is not stored on your server.

### Creating a list

Drag people onto the "+" disc, or use it directly. A dialog asks for a name and offers "Create empty list", or, if you dragged people there, "Create list with N people". That disc is the only create control on the page.

### Adding people

The people-you-follow grid is where you add members.

- Click a person to select them; click again to deselect. Selected people have a highlighted name.
- Drag a person, or any number of selected people at once, onto a list's disc. A copy of each card follows the pointer and they fold into a stack with a count. The originals stay in the grid.
- When you drop, the avatars fly into the disc and the count updates.

If you start dragging someone who is not selected, only that person moves.

### Renaming and deleting

Click a disc to open its page, then use its manage view (also reached from the gear on a list's Catch up). There you can rename the list, delete it, remove members, and add someone by handle (`user@instance`). Deleting asks for confirmation. Members are not unfollowed; they only leave the list.

## Only people you follow

Mastodon only lets you put accounts you follow on a list. Activity+ works within that:

- The editor on the Lists page only offers people you follow.
- Adding by handle on a list's manage page, and the Add button on a profile, follow the account first and then add it. The Add button, when you click or rest the pointer on it, shows your lists with ticks. Ticking a list adds the person, ticking it again removes them, and the last row creates a new list from a name you type in place. If you have never followed that person, ticking follows them, and for a locked account that sends a follow request.

## Lists on Home

The first three lists become tabs on Home's Menubar, next to Following, Local and Public. A More tab at the end of the list tabs opens the Lists page with all of them. The tabs follow the order your server returns the lists in. Each list tab opens that list's timeline, titled with its name.

Your lists are loaded once and saved in your browser for five minutes, so a change you make elsewhere can take a little while to show up in the tabs.

## List timelines

A list's timeline is the server's list timeline: posts by its members. It is live. While you are signed in, Activity+ keeps the server's streaming connection for that list open. If you are near the top, new posts slide in. Further down, they wait behind an "N new posts" notice so the page does not jump. Deleted posts disappear.

A list timeline also has the Catch up button, with tiles of its own. See [Catch up](Catch-Up).

## Lists in the composer

The composer's audience menu shows your lists, greyed out, with the tooltip "Your server can't limit a post to one list". Mastodon has no way to publish to a single list, so the entries are there to show the idea and cannot be chosen. Posts go out with the normal visibility settings.

## Servers

Pixelfed has no lists. On a server whose API has no lists at all, Activity+ reports that lists are not supported on that server rather than showing an empty page.
