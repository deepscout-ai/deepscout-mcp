---
name: competitor-prices
description: Compare an online store's prices with its competitors, product by product, with DeepScout. It scrapes the stores, finds the same products on each one even without EAN codes, and shows where the store is more expensive or cheaper and by how much. Use for competitor price comparison, price positioning, repricing, a price index, price monitoring of competitors, "am I cheaper than X", or which products a competitor undercuts, also when the user does not name DeepScout.
---

# Compare a store's prices with its competitors

Use the DeepScout MCP tools (`scout_*`). If they are not connected, tell the user to connect DeepScout first.

1. **Set up.** Ask for the user's store (the reference) and the competitors, unless they gave them. Put all of them in one project: a matching connects only the websites of one project. Reuse a project from `scout_list_projects` or create one with `scout_create_project`.
2. **Analyze each store** with `scout_analyze_website` and the market's country and currency. `scout_get_balance` shows the free analyses left this month; after them, an analysis has a price, so confirm it first. Poll `scout_get_job("setup")` until COMPLETED; it takes minutes to a few hours, so tell the user they can come back later.
3. **Show the sample** of each store with `scout_get_sample`: a few products with name, price, regular price and availability. Ask the user whether the prices look right (currency, VAT) before anything is paid.
4. **Scrape each store** with `scout_scrape_website`. It returns a price estimate and charges nothing. Tell the user the estimate and wait for a clear yes before `scout_approve_job`. Never approve on your own.
5. **Match.** When all the stores are scraped, offer the free matching sample first: `scout_match_websites` with `sample=True`, once per project, 20% of the reference store (up to 2,000 products) against the competitors in full. Then, if the user wants all products, the paid matching, again with the price confirmed before `scout_approve_job`.
6. **Compare.** `scout_list_exports`, then `scout_get_export` for `matches` and for `all_products_with_details` of each website. The files are gzipped JSON Lines. Join each pair of `matches` with the products on `website_id` and `product_id` on both sides. `price` is the current price, `price_standard` the regular one.
   - Lead with the answer: of the matched products, the share where the reference store is more expensive, cheaper or the same as the cheapest competitor, and the median difference.
   - Then a table of the 20 largest differences: product, the store's price, the cheapest competitor and its price, difference in %, links.
   - Compare like for like: same currency, current price with current price. Say when the data was scraped.
7. **If you can't open the file links** (for example in claude.ai), say so, and ask the user to download the files from the links and add them to the chat. Then analyze them.

For fresh prices later, scrape again (whole stores) or use a URL scrape of the products that matter (see the price-refresh skill). DeepScout doesn't schedule scrapes; each one is started on request.
