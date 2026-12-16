# 2026 Shopify & Ecommerce Operations Open Benchmarks (CC-BY-4.0)

Anonymized, multi-merchant open datasets compiled across Shopify inventory replenishment, returns operations, and 3PL fulfillment SLA benchmarks as of December 2026. All test, sandbox, and internal house stores are excluded.

## Included CSV Datasets

1. **Shopify Stockout Duration & Non-Restock Rate (data/forthcast_shopify_stockout_benchmarks_2026.csv)**
   - Scope: 36 independent Shopify stores, 672,888 orders, 60,935 SKU inventory records, 26,277 SKU stockout events (15,253 variants; test and internal stores excluded).
   - Key numbers: 35.2% never restock (35.7% on stockouts 60+ days old, n=22,276); restocked SKUs (n=17,015) average 14.2 days out (median 4.0 days, p90 41.0+ days).
   - Full study: https://www.forthcast.io/blog/shopify-stockout-duration-benchmark-2026
   - Interactive chart: https://www.datawrapper.de/_/c09DZ/

2. **Shopify Return Reasons & Store Credit Retention (data/forthroute_shopify_returns_benchmarks_2026.csv)**
   - Scope: 26 independent Shopify stores, 887 returns, 47 paid UK return labels (test and internal stores excluded; two higher-volume merchants account for 84.9% of pooled volume).
   - Key numbers: Operational and quality errors (wrong item 28.6% + defective 17.2% = 45.8%) exceed sizing (39.5%); store credit retains 24.5% vs 1.8% for direct exchanges (13.6x); average UK label carrier cost $3.77 USD.
   - Full study: https://forthroute.io/blog/shopify-returns-reasons-store-credit-study-2026
   - Interactive chart: https://www.datawrapper.de/_/gunVU/

3. **3PL Fulfillment SLA Benchmarks (data/forthmatch_3pl_sla_benchmarks_2026.csv)**
   - Scope: 367 global fulfillment providers cataloged by ForthMatch.
   - Full report: https://forthmatch.io/3pl-fulfillment-statistics-2026
   - Interactive chart: https://www.datawrapper.de/_/CSofB/

## Privacy & License
Strictly anonymized multi-merchant aggregates (zero store names, zero domains, zero SKU titles, zero customer PII). Released under CC-BY-4.0 with attribution to the respective source study URLs above.
