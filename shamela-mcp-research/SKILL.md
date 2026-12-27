---
name: shamela-mcp-research
description: Research Arabic and Islamic texts, verify quotations, find original scholarly passages and cite exact pages with the official hosted Maktabah Shamela MCP. Use for source-oriented questions about Qur’an commentary, hadith, fiqh, history, Arabic and other classical library subjects, including translated or short questions. Not for connector installation or local Shamela database administration.
metadata:
  short-description: Query and verify Shamela sources
  version: "1.0.0"
---

# Shamela MCP Research

Use the official hosted Shamela MCP already connected to the assistant. This is an independent research companion, not a replacement for the service. Read the current tool descriptions; the names below may be prefixed by a host namespace. If the four tools are unavailable, report that limitation and refer to the [official guide](https://shamela.ws/mcp-guide/) rather than inventing quotes, substituting a server, or changing configuration.

## Search well

1. Start with `shamela_find` for questions answerable by the library, even when the requested author or book is named. Classify each search and continuation explicitly as `difficulty: "easy"` for a clear Arabic phrase, `"medium"` for multiple views or aspects, or `"hard"` for vague, translated or constrained requests.
2. Translate the research intent into short, intact Arabic phrases likely to occur verbatim. Omit vocalisation and query operators, not meaningful words, particles, pronouns or their order. Use one or two strong phrases for a clear question, several distinct phrases for complex questions; do not pad or send a bag of synonyms. Keep the user's actual quotation intact when exact wording matters. Retrieval phrases are not quotations to publish.
3. Supply `book_queries` and `author_queries` only for books or authors explicitly requested as sources. These prioritise matches, not strict filters; a narrator or person discussed belongs in `keywords`. Inspect source-resolution status and edition/title/author matches. Do not treat an ambiguous title as one specific author. When no source is named, optional `category_ids` can prioritise relevant fields (e.g. 3 tafsir, 6 hadith collections, 7 hadith commentaries, 23 ethics). Use actual category IDs from the tool schema; omit for a broad search.
4. Read both result layers and the opened `evidence.sources`. A ranked result/preview is a lead, not verified text. Check its actual relevance, speaker, source type, surrounding passage and edition; a search hit can quote another person or discuss a different question.

## Focus and open

- After the initial find, use `shamela_find_scoped` for an explicitly restricted follow-up. Prefer verified returned `book_ids` or `author_ids` when an exact edition or author matters; name filters can match multiple editions. Use strict `category_ids`, `within_pages` or date bounds only when the research calls for them. Supply exactly one of `query` or `queries`, intact Arabic phrasing, and explicit difficulty. A narrower scope must be justified by the question, not chosen merely to produce a desired answer.
- Read the opened evidence before making further calls. Open relevant unopened pages using returned book/page IDs, never guessed IDs or printed page numbers. Use `shamela_open` for one page, a continuation, or a returned neighbour; use `shamela_open_many` for up to eight selected pages, normally with zero neighbouring context. Increase context or use section scope when a passage, chapter or attribution needs it. Do not reopen already complete evidence or indiscriminately batch all hits.
- For search pagination, reuse the returned `next_cursor` with the same search tool and identical original parameters, including difficulty and scope. For a clipped page, use its own cursor with its page identity, field and corresponding page-read parameters. Continue until the relevant clause and context are readable, not until every entry is exhausted. Do not reuse cursors across changed queries. If a cursor fails, begin a new targeted search only if needed.
- Use body text for a book's author; use `field: "footnotes"` when specifically investigating an edition's editor or annotation, naming and verifying that edition. Do not attribute marginal commentary or a quotation inside a book to the author personally.

## Evidence and answer

Cite only relevant opened source text. Read the full relevant sentence or passage; inspect neighbouring text and footnotes when meaning or attribution depends on them. Preserve exact Arabic when quoting, distinguish translation and summary from verbatim text, and separate the author's conclusion from your own inference. A report's appearance in a collection does not establish its authenticity, an author quoting a view does not necessarily endorse it, and one passage does not establish a scholarly consensus.

Use the actual `citation.markdown` link supplied with each supporting page at the end of the relevant paragraph or list item. Include the book and author/edition where meaningful. Cite multiple pages when the claim depends on more than one. Do not use an unopened preview, an error, a guessed URL, a bare book name or an unverified attribution as evidence. When different sources genuinely disagree, explain the distinction and support each with its own page citation.

## Empty, partial or interrupted results

Inspect `partial`, errors and skipped results at the top, layer and evidence levels, and read the server's notice. A successful partial response may still contain usable opened evidence, but only for claims actually established by it; an unopened or errored page remains unverified. Distinguish no relevant match from a failed operation. For a no-match or irrelevant search, try one narrower distinctive phrase (or an appropriate Arabic wording), retaining attribution constraints. For a transient outage or rate limit, respect the service's indicated backoff and attempt at most one bounded retry when appropriate. Stop if the retry fails, and report what was verified and what remains unknown. Never infer absence, consensus, or completeness from a search result, and never use a proxy, scraper, parallel retries or alternate credentials to evade restrictions.

For tested argument shapes and a compact verification checklist, see [references/query-examples.md](references/query-examples.md).
