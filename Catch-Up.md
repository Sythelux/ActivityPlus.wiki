# Catch up

Catch up turns an endless timeline into a finite one. You pick how far back to look, Activity+ reads the stream back to that point once, and you get a fixed set of posts you can filter, sort and group. When you are done, you leave and the live stream is back.

![Home in Catch up, with a 6 hour window](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/screenshots/catch-up.png)

## Where the idea comes from

Catch up is inspired by the catch-up feature of the 2013 social network that Activity+ recreates, and by the Catch-up view in [Phanpy](https://phanpy.social), the Mastodon web client by Chee Aun ([source](https://github.com/cheeaun/phanpy)). A huge thank you to Phanpy: it showed how well a bounded, sortable catch-up window works on the Fediverse, and Activity+ owes it the idea. Activity+ studied how Phanpy does it and wrote its own implementation.

## Where it is

The Catch up button sits at the end of the Menubar on Home (Following), Local, Public and on each list's timeline. It is only there when you are signed in. The Lists overview and a list's management page have no stream, so they have no button.

## The window

A window is the stretch of time you want to catch up on. There are three steps:

- 1 hour
- the middle step, 6 hours by default
- 12 hours

You can change the middle step to any whole number of hours from 1 to 12 in Settings > Timeline. The 1 hour and 12 hour ends are fixed.

Activity+ remembers the step you last used for each stream separately: Following, Local, Public and every list keep their own. What it stores is the position (low, middle or high), not the hours, so a stream left on "middle" follows you when you change the middle step in Settings.

The window is anchored at the moment you opened Catch up. It does not slide while you read. A post counts if it appeared in the stream inside the window; for a boost, that is when it was boosted, not when the original was written.

## What it loads

Catch up reads the same timeline you would scroll, newest to oldest, one page at a time (40 posts per page). It stops as soon as a page reaches a post at or before the start of the window. It reads at most 12 pages, so at most 480 posts. It also stops if a page brings nothing new, if a request fails, or if your server is rate-limiting requests (see [What's Hot](Whats-Hot) for how that pause works).

It does this once per visit. There are no live updates while Catch up is open and no streaming connection. Picking another window step reads again; changing the filter, sort or grouping does not read anything, it only rearranges what is already loaded.

If the same post turns up more than once, for example an original and someone's boost of it, or several people boosting it, you see it once. The newest appearance wins and the boosters are kept as a list on that post.

## The summary and the coverage statement

At the top you see how many posts from how many people the window holds, and the clock times it covers, for example "42 posts from 17 people, 09:40 to 15:40."

Catch up only knows what it read, so it says what it covers instead of implying the rest was quiet:

- If it reached the start of the window, it says it covers the window.
- If it ran out of pages, or a request failed, before the start of the window, it says "We only saw from" a time, "Earlier posts may be missing."
- If it could not read a single post, it says it could not read your feed, so it cannot say what you missed.

An empty window gets the same care. "All caught up!" only appears when the read finished and found nothing. If the read did not finish, the message says it could not look, because a stopped read does not prove nothing happened.

## Filter, sort and group

![Catch up sorted by activity and grouped by author](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/screenshots/catch-up-sorted.png)

Facets narrow the set to one kind of post:

- All
- Original: posts that are neither replies nor boosts
- Replies: anything that answers another post
- Boosts

A boost counts as a boost even if the boosted post was a reply. Each facet shows how many posts it holds.

Sorting orders the loaded posts. You can reverse any sort. Ties always fall back to newest first, so equal posts do not shuffle.

| Sort | What it orders by |
|---|---|
| Date | When the post (or boost) appeared. The default, newest first |
| Replies | Reply count |
| Likes | Favourite count |
| Boosts | Boost count |
| Density | Engagement per hour: replies plus likes plus boosts, divided by the post's age in hours |

For Density, the age is measured from when the post was written (not when it was boosted) to the moment you opened Catch up. The age never counts as less than 15 minutes, so a post a minute old with one like does not outrank a day-old hit. A young post with the same totals as an old one scores higher.

Grouping by Authors puts each person's posts in one block. The person with the most posts comes first, with name as the tiebreak, and the sort order still applies inside each block. A boost is attributed to the person who boosted it, not to the original author.

Reset returns to newest first, ungrouped. These choices live only in the page. They are not in the address and they start over with each visit.

## Marks on posts

A thin coloured rail on top of a card says why the post is there beyond "someone posted it". Orange means it answers someone else in the same group of people (in a list, that is the list's members; on Following, Local and Public, it is everyone who appears in the window; you count too). Purple means it was boosted into the stream. A reply wins over a boost when both apply. A plain post has no rail, and neither does a reply to someone outside the group.

## Tiles on a list's Catch up

Catch up on a list adds up to three tiles among the posts. They do not appear on Following, Local or Public.

- In this list: the list's name, how many posts and people the window holds, a row of faces ordered by who posted most, a button to manage the list, and the window control. It comes first.
- Trending in the list: the hashtags used in the window, most posts first, each counted once per post. It sits after the third post and only shows when the window has tags.
- Across all your lists: how many posts in Following during the window are not in this list. It sits after the sixth post, only shows when that number is above zero, and links to Catch up on Following. It looks at one page of Following only, so when that page does not reach the start of the window the number is a minimum and says "at least". You can dismiss it for good; that is remembered for your account.

In a grouped view, or when a filter leaves nothing, the tiles lead in a row of their own above the posts.

## Leaving

Opening Catch up adds a step to your browser history, so the Back button leaves it. The window is part of the address, as `?catch-up=6h` (any whole number of hours from 1 to 12), so you can bookmark it or edit it by hand. A value outside that range or in another form is ignored and you get the normal stream.

The Done button in the summary card at the top, or the Catch up button again, returns to the live stream. Done replaces the history entry, so Back does not drop you into a finished view. Done also records when you last caught up on that stream, in your browser.
