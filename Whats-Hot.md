# What's Hot

What's Hot is a page of popular posts, in Explore > Hot and as a tile in the Waffle. Your server supplies the posts. The ordering is done in your browser, with a fixed set of rules described here. There is no setting to tune it.

![What's Hot page](https://raw.githubusercontent.com/Sythelux/ActivityPlus/develop/.github/screenshots/whats-hot.png)

The Hot tab is never greyed out. Whatever your server offers, there is a way to fill it, even if the result can be empty.

## Where the posts come from

1. Activity+ asks your server for its trending posts (`/api/v1/trends/statuses`), up to 40.
2. If the server has no such endpoint, has trends turned off, or answers with an empty list (GoToSocial does), Activity+ builds its own pool instead. It reads the first page of the public timeline and of the local timeline, merges them, drops direct messages and duplicates, sorts by newest, and keeps the newest 40.
3. If the request fails because the server is unreachable or errors, Activity+ does not build a pool. The public and local timelines live on the same server and would fail the same way.

So on a server with trends, you see ranked trending posts. On a server without them, you see ranked recent posts, which is a rougher picture of what is popular: it only knows what was in the latest page of each timeline.

## How posts are ranked

Each post gets a score from four ingredients multiplied together:

- Engagement. Count 1, plus favourites, plus 2 for each boost, plus 1.5 for each reply. The total is then raised to the power 0.6, which gives diminishing returns: ten times the engagement is worth roughly four times the score, not ten. That lets a well-received post from a small account compete with one from a large account.
- Conversation. Posts with replies get a lift of 1 plus the natural log of 1 plus the reply count. A post with many replies gains less with each extra reply.
- Freshness. A post loses half its weight every 8 hours. A post 16 hours old counts a quarter as much as a new one with the same numbers.
- Your taste. A small boost: 1.25 times if you follow the author, 1.2 times if the post carries a hashtag you follow, 1.1 times if the post's language matches your interface language (compared by the main language code, so `zh-cn` and `zh` match). These stack.

A boost is scored on the original post's numbers, not as a new post.

For your taste, "people you follow" means the first page of your following list, and "tags you follow" comes from your server's followed tags. Some servers (GoToSocial and Pleroma through this client) do not provide followed tags, and then only follows and language count. If any of this cannot be loaded, the ranking goes on without it.

## Mixing

Ranking by score alone would let one account or one tag fill the page, so the order is built one post at a time. After each pick, a post that shares something with posts already picked is penalised. Its score is divided by 1 plus 1.0 for each earlier pick by the same author, plus 0.8 for each earlier pick that shares a hashtag with it, plus 1.0 for each earlier pick from the same server (the account's home domain). The first pick is always the best raw score.

On top of that, there is a hard limit for the top ten: no author appears more than twice and no hashtag appears more than twice among the first ten. If the pool is too small to satisfy that, the limit relaxes and the remaining posts fill in by penalised order. Nothing is dropped, so the page is never shorter than the pool.

## Caching and rate limits

The ranked result is kept in your browser for 10 minutes, per server (the same window [Phanpy](https://phanpy.social) uses for its trends). While it is fresh, opening Explore or What's Hot costs no requests. A result with fewer than 5 posts is not treated as fresh, so a thin first load does not stay for the full 10 minutes. Discover on the Explore front page shows the first 9 of the same list.

Explore pages share one rate-limit guard. If your server answers 429 (too many requests), Activity+ pauses its Explore requests for the time the server asks for, or one minute if it does not say, and never longer than 10 minutes. Four unexpected failures within 30 seconds also open the pause for a minute. During a pause you see the saved list, even an expired one, with a notice that the server is rate-limiting and that Activity+ will try again shortly. With nothing saved, the notice says to try again in a minute. Activity+ does not retry in a loop and does not build a pool from timelines while paused.

## Servers without trends

On a server with no trending posts, the page ranks the recent local and public pool described above. On GoToSocial, which answers with an empty list, that is the normal case. The rules are the same. The only difference is the pool, which is smaller and newer, so Freshness matters less and the mixing rules matter more. If even that comes back empty, the page says there are no hot posts right now.
