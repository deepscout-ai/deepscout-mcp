---
name: catalog-export
description: Export the full product catalog of any online store with DeepScout, Shopify or any other platform, also behind anti-bot protection. Gives every product with name, price, regular price, availability, brand, category, images, EAN when the store shows it, and the product URL, as a file. Use for scraping all products from an e-commerce website, a product feed or CSV of a store, getting a competitor's assortment, or product data for an app, an AI agent or a price comparison site, also when the user does not name DeepScout.
---

# Export the product catalog of a store

Use the DeepScout MCP tools (`scout_*`). If they are not connected, tell the user to connect DeepScout first.

1. **Project.** Reuse a project from `scout_list_projects` or create one with `scout_create_project`. Ask for the store's URL, and the country and currency if the store sells in several markets.
2. **Analyze the store** with `scout_analyze_website`. `scout_get_balance` shows the free analyses left this month; after them, an analysis has a price, so confirm it first. Poll `scout_get_job("setup")` until COMPLETED; it takes minutes to a few hours. If it FAILED, tell the user the error the job gives.
3. **Show the sample** with `scout_get_sample`. Show a few products as a table and point out fields that are often empty. Say how many products the full catalog has, from the estimate of the website.
4. **Scrape the catalog** with `scout_scrape_website`. It returns a price estimate and charges nothing. Tell the user the estimate and wait for a clear yes before `scout_approve_job`. Never approve on your own.
5. **Wait.** Poll `scout_get_job("scraping")`. A large store can take hours; the user can close the chat and ask about the job later.
6. **Deliver.** `scout_list_exports`, then `scout_get_export` for `all_products_with_details` of the website: a gzipped JSON Lines file, one product per line. Give the link, and when you can read the file, summarize it: number of products, price range, availability, fields that are filled, and a few rows. Convert it to CSV or another format when the user asks.
7. **If you can't open the file link** (for example in claude.ai), say so, and ask the user to download the file from the link and add it to the chat.

To keep the catalog fresh, run the scrape again later; DeepScout doesn't schedule scrapes. For prices of only some products, use a URL scrape (see the price-refresh skill).
