# Hashtags

A post's hashtags live in a small tab that hangs off the top-right corner of its card. Clicking a tag turns the card over to a face about that tag: recent posts under it, and other tags that tend to appear with it. This page describes what you see and, step by step, how Activity+ chooses and ranks what it shows.

![A post card flipped to the face for one of its hashtags](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/screenshots/hashtags.png)

## The tag tab

The tab sits at the card's top-right corner, and the post text wraps around it. At rest it shows one tag, the lead tag. The post's other tags open out below it when you hover over it or move keyboard focus to it. They list in columns that run down over the post and never make the card taller: a column holds up to 25 tags, fewer if the card is short (never fewer than 3), and the list continues in another column to the left. On a touch screen there is no hover, so the first tap on the lead tag opens the list and the next tap picks a tag.

The lead tag is followed by the post's other tags in the order they appear in the post, with duplicates removed (case is ignored, because servers disagree about hashtag capitals). Because the tab holds the post's full tag list, a line of tags at the end of the post text is hidden from the text itself.

### How the lead tag is chosen

1. When the card appears, it shows the post's first tag immediately.
2. Activity+ then asks your server for its trending tags (the top 20, saved for 5 minutes in memory and for 30 minutes in your browser, shown from that saved copy first and refreshed in the background). If any of the post's tags is in that list, the one nearest the top of it becomes the lead. A tag that is trending beats one that is not.
3. If none of the post's tags is trending, nothing changes until you flip the card. At that moment Activity+ looks at each tag's usage over the last 7 days (the server's tag history) and picks the tag with the most uses in total. If two tags are equal, the earlier one in the post wins.

Step 3 is skipped, and the first tag stays, when the post has only one tag, when your server is GoToSocial (it gives no tag history), or when Explore requests are paused because the server is rate-limiting. A server that gives no tag history at all, such as Pixelfed, ends up the same way: the lead is the first tag. Once you choose a particular tag from the list yourself, the card keeps your choice.

## The tag face

Click a tag, and the card flips to that tag's face. Press Escape or the close button to flip back.

The face has three parts:

- The tag name, which links to the tag's page at Explore > Tags.
- "Also related": other hashtags, each a link to that tag's page. The row is left out when there are none, or when the server is rate-limiting.
- A carousel of recent posts under the tag, newest first, with the author, how long ago, a link to open the post, its text and any images. Arrows step through them and a short row of dots shows where you are. If there are none, it says "No posts under #tag yet."

### How related tags are found and ranked

No Fediverse server offers "related tags", so Activity+ works them out itself from posts, by counting which tags appear together. It uses only your own server, with no outside service.

1. It reads the newest posts under the tag, up to 40, from your server's tag timeline (`/api/v1/timelines/tag/<tag>`). That is one page, not a crawl.
2. For each post it takes the tags on that post. A boost is replaced by the post it boosted. Within one post, a tag counts once, however many times it is written.
3. The tag you are looking at is left out, and so are other capitalizations of it.
4. The remaining tags are ranked by how many of those posts carry them, highest first. Ties are broken alphabetically.
5. The first 6 are shown.

There is no minimum count. A tag that appears in only one of the 40 posts still qualifies if fewer than six others do. The tags are shown in lower case, as they were counted. The numbers are not shown, because they are small samples of the newest posts, not a measure of how related two tags are over time. A very new or very quiet tag will have a short or empty related row. The result is saved for 10 minutes. If the request fails, the row is left out and the next flip tries again, because failures are not saved.

### The posts in the carousel

The carousel reads the same tag timeline, the newest 40 posts, saved for 3 minutes. It is meant as a peek, not a feed. For the full timeline, follow the tag name to its page.

## The tag page

The tag's page (Explore > Tags, then a tag, at `/explore/tags/<tag>`) shows the same related tags, the 40 newest posts, and the tag's usage over the last 7 days as a small chart with a total, for example "84 uses in the last 7 days". On servers that give no tag history (GoToSocial, Pixelfed), it says "No history yet" instead of a chart. It does not print "0 uses", because zero would be a claim the server never made.

## Caching and rate limits

Everything above is cached per server and cleared when you switch account or server. Many cards flipping to the same tag share one request. Hashtag lookups use the same rate-limit guard as Explore (see [What's Hot](Whats-Hot)): while it is paused, related tags and the carousel come back empty instead of retrying, and the trending list comes from the saved copy.
