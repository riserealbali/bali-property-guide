# Bali property data

Rise Real Bali publishes these extracts from its multilingual guides and English area pages.
The CSV files have a header row. All files use UTF-8. Prices are in Indonesian rupiah (IDR, Rp).
Keep the units, ranges, sample dates and qualifiers with each figure. A dash (—) means
the source gives no value in the requested units. Amounts in other currencies are omitted.

## [Guide index](guides.csv)

One row per guide with a verified `url` for the full article. Use `language` and `slug`
together to identify a guide. `section` groups guides by buyer step or topic.
English files use `guides/{section}/{slug}.md`. Other languages use
`i18n/{language}/guides/{slug}.md`. The website may use a translated slug.
`title`, `description` and `author` come from the article. `topics` lists tags and
`areas` lists area slugs, both separated by commas within a cell.

## [FAQ as CSV](faq.csv) and [FAQ as JSON Lines](faq.jsonl)

These files contain the same rows in the same order. Each JSON line is one object.
`question` and `answer` are paired excerpts. Follow the source link for any thresholds
quoted only in another currency. `topic` matches the guide's `section`,
`language` is the article language code and `source_url` matches the guide's `url`.
The same question can appear in different guides.

## [Key figures](key-figures.csv)

One row per figure. Join `source_url` to `url` in the guide index. `guide` is the
repository slug. `figure` is the value as text and `meaning` gives its context.
Follow `source_url` for the calculation,
sample and sources. Asking prices, rental estimates and completed transactions measure
different things.

## [Area profiles](areas.csv)

One row per area. `area` is the display name and `tier` is the site's market category.
`entry` gives the starting price. `nightly_rate` and `occupancy` describe the rental market.
Read `market_note` and `short` with these estimates. Some figures refer to a wider area
or to the agency's model. `source_url` is blank if the area page could not be verified.

## Reuse

Credit Rise Real Bali under [CC BY 4.0](../LICENSE.md). Cite the source URL for individual
figures and use [CITATION.cff](../CITATION.cff) for the collection.
