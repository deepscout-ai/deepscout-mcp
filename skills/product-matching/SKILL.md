---
name: product-matching
description: Find the same products across online stores with DeepScout, also without EAN or SKU codes, by comparing names, parameters, images, brand, variant and pack size. Use for product matching, mapping a catalog to competitors, assortment gaps (what competitors sell and a store does not), assortment overlap between stores, or deduplicating products from several shops, also when the user does not name DeepScout.
---

# Match products across stores

Use the DeepScout MCP tools (`scout_*`). If they are not connected, tell the user to connect DeepScout first.

1. **Set up.** Ask for the reference store and the other stores, unless they gave them. Put all of them in one project: a matching connects only the websites of one project. Reuse a project from `scout_list_projects` or create one with `scout_create_project`.
2. **Get the stores.** Each store needs a completed scrape. For a store that is not in the project: `scout_analyze_website`, poll `scout_get_job("setup")`, show the sample with `scout_get_sample`, then `scout_scrape_website`. Tell the user each estimate and wait for a clear yes before `scout_approve_job`. `scout_list_websites` shows what the project already has.
3. **Free matching sample first.** `scout_match_websites` with `sample=True`: once per project, 20% of the reference store (up to 2,000 products) against the other stores in full. Poll `scout_get_job("matching")`. Show some pairs so the user can judge the quality.
4. **Full matching** when the user wants all products: `scout_match_websites` without `sample` returns a price estimate. Confirm it and wait for a clear yes before `scout_approve_job`.
5. **Read the matches.** `scout_list_exports`, then `scout_get_export` for `matches` and for `all_products_with_details` of each website (gzipped JSON Lines). A pair of matched products has two rows, one for each direction. Join them with the products on `website_id` and `product_id` on both sides to get names and prices. The matching connects every pair of stores, also the competitors with each other.
   - **Assortment gaps:** products of other stores that have matches but no match on the reference store. Count them on one store, and sort by the number of stores that sell them.
   - **Overlap:** the job from `scout_get_job("matching")` gives the number of shared products for each pair of stores.
   - **Prices:** see the competitor-prices skill.
6. **If you can't open the file links** (for example in claude.ai), say so, and ask the user to download the files from the links and add them to the chat.
