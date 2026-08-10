---
name: search-social-references
description: Search multiple social and creative platforms for visual references, campaign inspiration, product imagery, posts, and articles, then return organized clickable result links. Use when an art director, designer, creative, or marketer asks to 搜图、找参考、找视觉灵感、检索社交媒体案例, or requests cross-platform results from Instagram, 小红书/RED, 微信公众号/微信推文, Pinterest, Behance, TikTok, YouTube, or similar sources based on keywords, themes, brands, products, styles, campaigns, or visual directions.
---

# Search Social References

Turn a creative brief or keyword into a compact, usable cross-platform reference board made of links. Optimize for visual relevance, source transparency, and fast scanning.

## Workflow

1. Parse the request into:
   - subject/product
   - desired style, mood, medium, audience, region, and time range
   - requested platforms and preferred result count
2. If the request is usable, begin immediately. Ask only when a missing choice would materially change the search.
3. Expand the query into useful Chinese and English variants. Include category vocabulary, visual-treatment terms, campaign terms, and common hashtags. Preserve brand and product names exactly.
4. Search all explicitly named platforms. If none are named, search Instagram, 小红书/RED, 微信公众号文章, Pinterest, Behance, TikTok, and YouTube, subject to relevance.
5. Use image search for visual discovery and web search for stable post/article links. Search platform domains with `site:` queries when direct platform search is unavailable. See [platforms.md](references/platforms.md) for domains and query patterns.
6. Open enough candidate pages to verify title, source/platform, and relevance. Prefer original posts, creator pages, brand accounts, campaign case studies, and direct article pages over aggregators or reposts.
7. Deduplicate reposts, identical campaigns, tracking URLs, and links that only lead to a platform homepage.
8. Return the strongest results first. Do not pad weak platforms to meet a quota.

## Browser and Access Rules

- Use public web/image search first.
- Use the in-app browser when platform-native search, visible page inspection, or an existing signed-in session materially improves results.
- Never bypass login walls, CAPTCHAs, robots restrictions, paywalls, or access controls.
- Do not claim a search-engine-indexed result was obtained through native platform search. Label its access path accurately.
- If a platform blocks verification, still include a promising indexed link only when the destination is clearly identifiable; label it `未完全验证`.
- Do not download or republish copyrighted images unless the user explicitly asks and the action is permitted. Provide source links for reference use.

## Result Quality

Prioritize results that are:

- visually specific rather than generic keyword matches;
- recent when the request concerns trends, while retaining exceptional older references;
- diverse in art direction, composition, color, typography, format, and creator;
- traceable to an original creator, brand, publication, or platform page;
- directly actionable for an art director.

For broad briefs, aim for 4–8 strong links per useful platform and 15–30 links total. For narrow briefs, return fewer verified results and explain gaps briefly.

## Output Format

Start with a one-sentence summary of the search direction and list the query expansions used.

Group results by platform. For every result include:

1. linked title or concise descriptive label;
2. account/creator/brand when visible;
3. one short relevance note focused on the visual idea;
4. source status: `平台原生`, `搜索索引`, or `未完全验证`.

Use this shape:

```markdown
## Instagram

- [标题或画面描述](direct-url) — @账号
  参考点：构图、色彩或创意机制。｜来源：搜索索引
```

End with:

- `建议优先看`：3–5 strongest links across all platforms;
- `检索盲区`：blocked platforms, missing metadata, or sparse results;
- optional next-pass suggestions such as a narrower style, region, time range, or competitor set.

Never invent titles, handles, dates, engagement metrics, or links. If a field is unavailable, omit it.

## Query Refinement

When results are noisy, refine in this order:

1. add the product/category and medium (`campaign`, `KV`, `poster`, `packaging`, `TVC`, `social post`);
2. add visual language (`macro`, `surreal`, `minimal`, `Y2K`, `editorial`, `CGI`, `still life`);
3. add market/language and date terms;
4. exclude jobs, shops, login pages, aggregators, and unrelated meanings;
5. search known brand, agency, publication, award, and creator accounts.

When the user wants images rather than links alone, include available search thumbnails only as previews while keeping the original source link as the primary deliverable.
