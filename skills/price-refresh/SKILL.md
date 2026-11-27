---
name: price-refresh
description: Get the current price and availability of a list of product URLs from an online store with DeepScout, without scraping the whole catalog. Use for checking current prices of specific products, refreshing prices and stock of a product list, price monitoring of chosen products, or scraping only some product pages of a store, also when the user does not name DeepScout.
---

# Refresh the prices of a list of product URLs

Use the DeepScout MCP tools (`scout_*`). If they are not connected, tell the user to connect DeepScout first.

1. **The store must be in the project.** A URL scrape works on one store at a time. Group the URLs by store. For a store that is not in the project (`scout_list_websites`): `scout_analyze_website`, then poll `scout_get_job("setup")` until COMPLETED. `scout_get_balance` shows the free analyses left this month; after them, an analysis has a price, so confirm it first.
2. **Create the URL scrape** with `scout_scrape_website` and the list in `urls` (1 to 100,000 URLs). DeepScout removes invalid URLs, URLs of other stores and duplicates; tell the user how many were removed. The job returns a price estimate and charges nothing. Tell the user the estimate and wait for a clear yes before `scout_approve_job`. Never approve on your own.
3. **Check the variant** of the job before approving. With `URLS_ONLY` (no full catalog of the store scraped in the last 31 days), the store's export will hold only the scraped URLs, not the full catalog. Tell the user when the project had a full catalog of that store.
4. **Wait.** Poll `scout_get_job("scraping")` until it settles.
5. **Read the result.** `scout_get_url_results` gives a CSV file with each URL, its result and its `product_url`. The prices are in the store's export: `scout_list_exports`, then `scout_get_export` for `all_products_with_details` of the website (gzipped JSON Lines). Join on the product URL. Show a table: product, current price (`price`), regular price (`price_standard`), availability, URL, and list the URLs that gave no product with their result.
6. **If you can't open the file links** (for example in claude.ai), say so, and ask the user to download the files from the links and add them to the chat.

DeepScout doesn't schedule scrapes. For regular checks, the user runs the URL scrape again, or calls the API from a scheduled job of their own.
