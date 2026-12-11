# People

People (Explore > People, and a tile in the Waffle) suggests accounts to follow. The page has a list of people suggested by your server and a Suggested groups section. A third source, "people you might know", is worked out in your browser and appears on Explore > Discover.

![The People page](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/screenshots/people.png)

## Suggested by your server

This list comes from your server's follow suggestions (`/api/v1/suggestions`), up to 20 people, minus yourself. If the server has no suggestions, or answers with an empty list, Activity+ falls back to the server's profile directory (local accounts, most active first, up to 20) and says so on the page. The People tab is greyed out on Pixelfed, which has neither.

## People you might know

This row is on Explore > Discover, which shows the first 6 with a See all link to the People page. It is worked out in your browser from your own network, with no help from the server beyond ordinary requests. It starts from two groups of accounts you do not follow yet:

- friends of friends: accounts followed by some of the people you follow
- followers you have not followed back

Anyone you already follow or have requested to follow is left out, and so are yourself, accounts that have moved, and suspended accounts.

### How it is ranked

1. Your past interactions come first. Each account gets points from your own recent activity: 3 for each reply you wrote to them, 2 for each time you mentioned them, 2 for each boost of their post, 1 for each post of theirs you favourited. The counts come from your last 40 posts and your last 40 favourites.
2. Ties go to the account followed by more of your people.
3. Still tied, someone who follows you comes before someone who does not.

### What it reads

To keep this to a handful of requests, it does not scan your whole network. It reads your following list and your followers (the first 80 of each), your last 40 posts, your last 40 favourites, and then the following lists (first 80 each) of five "seed" accounts. Seeds are chosen from the people you follow: mutuals first, then the rest, each group ordered by how much you interacted with them. So "friends of friends" means friends of five of your friends, not all of them. At the end, one more request checks the relationships of the top results and drops anyone you already follow. If a request fails or the server starts rate-limiting, the lookup carries on with what it has.

Activity+ keeps the top 24. Discover shows the first 6. The People page uses the same saved list and puts a "people you might know" row above the server's suggestions when the lookup found anyone, up to all 24.

### Caching

The result is saved in your browser for 30 minutes, per server and account, because the lookup takes about nine requests. Discover and the People page share it, so opening one right after the other costs nothing. An empty result is not saved, so the next visit tries again.

## Suggested groups

Below the people, the page has a Suggested groups section. It lists groups found through the group servers you added in Settings > Services, up to 12, and opening one goes to the group. Without a group server it says so and links to Settings. Groups are greyed out as coming soon in this release, so treat the section as a preview of how it will fit.

If your server is rate-limiting, the page shows a notice and skips the groups lookup.
