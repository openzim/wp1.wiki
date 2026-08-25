# Selection specification

> Source: [meta.wikimedia.org/wiki/Selection_specification](https://meta.wikimedia.org/wiki/Selection_specification) (retrieved from [oldid=30947268](https://meta.wikimedia.org/w/index.php?title=Selection_specification&oldid=30947268))

## Selections

A **selection** is a curated list of pages from a single Wikimedia project — for example, "all vital articles about chemistry" or "articles needed for an offline medical encyclopedia". Lists of articles are among the most commonly produced and shared artifacts in the Wikimedia technical ecosystem: bots generate them, and tools such as [PetScan](https://en.wikipedia.org/wiki/PetScan), [PagePile](https://iw.toolforge.org/pagepile) and [Quarry](https://wikitech.wikimedia.org/wiki/Portal:Data_Services/Admin/Quarry) emit them in tool-specific TSV, JSON, wikitext and HTML formats, with no standard for exchanging them between tools.

The **Selection specification** ([full spec on GitHub](https://github.com/audiodude/mw-selections)) defines a small, portable interchange format for such lists. It originated in the WP1 project ([wp1.openzim.org](https://wp1.openzim.org)), where selections are curated and used to generate [ZIM](https://en.wikipedia.org/wiki/ZIM_(file_format)) offline archives on [Kiwix](https://meta.wikimedia.org/wiki/Kiwix) infrastructure — continuing the original goal of [Wikipedia 1.0](https://en.wikipedia.org/wiki/Version_1.0_Editorial_Team).

### Summary of the format

A Selection is a **static list of unique items from a single Wikimedia project**, plus metadata about the list itself. The one required list-wide metadatum is the **`dbname`** (e.g. `enwiki`, `eswikibooks`) identifying the wiki the items resolve against, with valid values taken from the [`sitematrix`](https://www.mediawiki.org/wiki/API:Sitematrix) API. Each item is a tuple of:

- `item_title` (required) — the page title in database style, underscores instead of spaces (e.g. `Statue_of_Liberty`)
- `id` (optional) — the database page ID, for consumers' convenience (e.g. for database joins); the title wins if they disagree
- `namespace_id` (optional) — the numeric [namespace](https://en.wikipedia.org/wiki/Namespace); absent means 0 (main)

Items are unique by the pair (`item_title`, `namespace_id`) — the same rule MediaWiki uses for pages — and ordering carries no meaning. Items need not correspond to pages that actually exist, so a Selection can describe wanted articles as easily as existing ones.

Two serializations are defined: a header-less UTF-8 **TSV** file (proposed extension `.swiki`), with the `dbname` carried out of band in the file name or a JSON sidecar; and a **JSON** form for transmission between systems, which can additionally record the Selection's *source* — the PetScan URL, SPARQL query, or Quarry query it was materialized from. A Selection whose source is marked *dynamic* can be re-materialized by the system storing it, so the stored list stays current with the query that produced it. The spec also defines normative mapping rules so that independent tools ingesting the same PetScan, SPARQL, or Quarry result produce identical Selections, backed by a shared conformance test suite.

Adoption is voluntary; the format is offered as a reference for authors of new Wikimedia tools and bots.