
### What follows from agent behavior



**1. Filters by date and author → machine-readable date and author.** In the talk (22:27): if the search has fields like "published after/before" or "author", agents readily use them. My conclusion: such filters can only work if the search engine managed to extract the date and author from the page. So you need schema.org markup (`Article`: `datePublished`, `dateModified`, `author`). This is the answer to your question about metadata. A visible date in the text itself also helps.

**2. Quotes and exact match → exact terms in the text.** In the talk: OpenAI models put quotes in roughly 80% of queries. Lexical search (BM25) looks for the exact phrase across the whole document, not only at the beginning. My conclusion: product names, error codes, versions, method names must appear in the text literally. An agent will find a page only if it contains exactly the string it put in quotes. A term that exists only in an image or as a synonym won't be found.

**3. An agent often goes straight to a known URL.** In the talk (23:31): from pretraining, models know specific URLs and domains, and sometimes a single fetch is enough for them, without search. My conclusion: URLs should be stable and predictable (`/docs/...`, `/pricing`), and when a page moves you need a redirect. A broken old URL hurts agents in particular: they remember the addresses that existed at training time.

**4. Fetch: the main thing is that the agent gets the text.** This is perhaps more important than metadata. In the talk: fetch returns text in Markdown, but it is hindered by JavaScript-rendered content, bot blocking and CAPTCHA. In the worst case the search engine has to spin up a headless browser through a proxy. My conclusion:

- the main content should be served as HTML from the server, not drawn in the browser through JS;
- don't block AI bots without a reason;
- it is useful to serve a clean Markdown version of pages, for example `llms.txt` or `.md` versions of the documentation. This is no longer from the talk: the standard hasn't settled yet, and Google ignores it. But it is cheap and fits exactly the format that fetch needs.

**5. Videos and images are useless to an agent.** In the talk: an agent doesn't watch videos. A transcript covers speech, but not what is visible on screen, so it's worth indexing text descriptions with timestamps. My conclusion: videos need a transcript and a text description, diagrams need a text explanation next to them.

### Two trends from the talk that concern you as an owner

- **Search engines are becoming data aggregators (39:47).** Exa has Exa Connect, Parallel has Data Connectors: APIs and databases are connected to search directly. If your product has data, you can reach an agent through an API or MCP even without web pages.
- **Monetization.** The talk mentions paying for search bots' access to content as one possible path. This is an option for those who don't want to give their content away for free.

----
## Related pages
[How agents search the web](How%20agents%20search%20the%20web.md)
