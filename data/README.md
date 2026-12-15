# Bali property data

Rise Real Bali publishes these extracts from its English guides and area pages.
The CSV files have a header row. All files use UTF-8. Prices are in Indonesian rupiah (IDR, Rp).
Keep the units, ranges, sample dates and qualifiers with each figure. A dash (—) means
the source gives no value in the requested units. Amounts in other currencies are omitted.

## [Guide index](guides.csv)

One row per published guide. `slug` identifies the guide and `section` names its repository
folder. The local path is `guides/{section}/{slug}.md`. `title` and `description` come from
the article and its search description. `topics` lists tags and `areas` lists area slugs,
both separated by commas within a cell. `last_updated` is the article's update date.
`url` points to the full article.

## [FAQ as CSV](faq.csv) and [FAQ as JSON Lines](faq.jsonl)

These files contain the same rows in the same order. Each JSON line is one object.
`question` and `answer` are paired excerpts. Follow the source link for any thresholds
quoted only in another currency. `topic` matches the guide's `section`,
`language` is the article language code and `source_url` matches the guide's `url`.
The same question can appear in different guides.

## [Key figures](key-figures.csv)

One row per figure. Join `guide` to `slug` in the guide index. `figure` is the value
as text and `meaning` gives its context. Follow `source_url` for the calculation,
sample and sources. Asking prices, rental estimates and completed transactions measure
different things.

## [Area profiles](areas.csv)

One row per area. `area` is the display name and `tier` is the site's market category.
`entry` gives the starting price. `nightly_rate` and `occupancy` describe the rental market.
Read `market_note` and `short` with these estimates. Some figures refer to a wider area
or to the agency's model. `source_url` identifies the area page and ends in its slug.

## Reuse

Credit Rise Real Bali under [CC BY 4.0](../LICENSE.md). Cite the source URL for individual
figures and use [CITATION.cff](../CITATION.cff) for the collection.
