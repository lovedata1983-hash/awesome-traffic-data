# Contributing

Thanks for adding a source. This list is only useful if every entry is correct, so each one has to pass the checks below.

## What belongs here

- Road traffic data that a data scientist can actually get: traffic counts and AADT, road speeds, incidents, crashes, origin-destination and commuting flows, floating car and probe data and road networks with attributes.
- US sources first. Sources outside the US are welcome where nothing comparable exists in the US.
- Public sources. Commercial sources only where the provider's own public page shows a free sample, a trial or an open dataset. Paid-only products with no sample or trial do not go in.

## Rules for every entry

1. **A working link.** The link must return HTTP 200 after redirects for a normal browser. Check it with:

   ```sh
   curl -sL -o /dev/null -w '%{http_code}\n' \
     -A 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36' \
     'https://example.org/dataset'
   ```

   Link to the provider's own page for the dataset, not a mirror or a blog post.
2. **Its access terms.** Say how people get the data: open download, free account, free sample, restricted (and to whom), partner program or API.
3. **Its license as the source page states it.** If the page names no license, write "Not stated on page". Do not guess.
4. **Facts from the source page only.** Geography, granularity and years must be on the page you link or in the files it serves. Write what you checked, with the date.
5. **No rankings.** No "best", "leading" or "most accurate" for any provider, commercial or public. Describe what the data covers and its limits.

## How to add a source

1. Add a row to the right table in `README.md`: source, what it covers (geography, granularity, years), access, license, link.
2. Add the same source as one row in `sources.csv` with the columns `name,category,geography,granularity,years,access,license,url,checked_on`. Use `YYYY-MM-DD` for `checked_on`.
3. Open a pull request. The link check workflow runs on it.

## Style

- US English and sentence-case headings.
- No comma before "and" or "or" in a list.
- No em dashes.
- Plain words: say what the data is, without marketing language.

## Removing or fixing a source

Open an issue or a pull request with the link that broke or the fact that changed. Say what the source page says now.
