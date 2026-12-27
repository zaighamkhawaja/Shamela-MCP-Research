# Query examples and review checklist

The examples use the official hosted MCP tool names and schemas observed in December 2026. They are illustrative, not commands to rerun mechanically. Tool results and library editions can change. Consult the [official Shamela MCP connection guide](https://shamela.ws/mcp-guide/) and the available tool descriptions for current parameters.

## 1. Start with a known phrase

`shamela_find`

~~~json
{"keywords":["لا يلدغ المؤمن من جحر واحد مرتين"],"difficulty":"easy","category_ids":[6,7]}
~~~

In the research check, the search returned relevant hadith and commentary material. One opened Bukhari result had book ID 1681 and page ID 9182. IDs are edition-specific; use only the actual returned IDs in a new search. Read the passage and its citation before using it.

## 2. A book name is not a strict edition restriction

`shamela_find`

~~~json
{"keywords":["لا يلدغ المؤمن"],"difficulty":"easy","book_queries":["فتح الباري"]}
~~~

The title resolver returned multiple matches, including Ibn Hajar editions (1673, 6290) and Ibn Rajab (137). Determine the intended author and edition from the returned metadata. Do not mix their passages simply because the titles match.

If the current response actually identifies the edition needed, focus the follow-up:

`shamela_find_scoped`

~~~json
{"book_ids":[1673],"query":"لا يلدغ المؤمن","difficulty":"easy","limit":3}
~~~

This exact scoped search and a continuation using its returned cursor were tested successfully. For pagination add the actual returned `next_cursor` as `cursor` without changing the other parameters. For a different phrase or scope, omit the stale cursor.

## 3. Several genuine angles

`shamela_find`

~~~json
{"keywords":["حسن الظن بالله","الخوف والرجاء","لا تقنطوا من رحمة الله"],"difficulty":"medium","category_ids":[3,7,23]}
~~~

This example was tested; relevant search headings alone did not guarantee complete or useful evidence. Check the opened sources; use narrower follow-up wording or the returned page IDs only where needed. Distinguish the original Qur’anic text from commentary and author interpretation.

Five sequential calls across these examples exercised known-phrase retrieval, named book resolution, scoped search, scoped pagination and medium difficulty. No service uptime, exhaustive coverage or future results are guaranteed.

## Check the answer before delivering

- Did initial find precede any scoped search? Was difficulty supplied in every search and pagination?
- Did named-source resolution identify the correct author/edition, or is that still ambiguous?
- Is every supporting passage actually opened and complete enough to establish the claim? If clipped, retrieve its own continuation or appropriate neighbour.
- Are edition notes kept distinct from book text and authenticated prophetic reports from subsequent commentary?
- Did each source-based paragraph or item use the actual returned page link? Is uncertainty described honestly?
- Are partial responses, failed pages, skipped items and absence of matches treated differently? Stop when the evidence is sufficient, not after a predetermined number of calls.
