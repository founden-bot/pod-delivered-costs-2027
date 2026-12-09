# Automating Print-on-Demand Supplier Price & Margin Checks with MCP (/api/mcp) and OpenAPI (2027)

**Print-on-demand supplier base prices and shipping tables change quietly throughout the year.** A $1.40 blank increase or a $0.75 shipping adjustment across 400 monthly orders erodes more than $850/month before most sellers ever open a spreadsheet.

Instead of scraping vendor catalogs manually, you can connect Claude, Cursor, Windsurf, or any automated pricing pipeline directly to the free, read-only **BestPrintOnDemand Streamable HTTP MCP server** (`co.bestprintondemand/print-on-demand-costs`, Registry `v1.3.0`) and OpenAPI endpoints.

## 1. Zero-Key MCP Server Configuration

Add the public Streamable HTTP endpoint (`https://bestprintondemand.co/mcp` or `https://bestprintondemand.co/api/mcp`) to any MCP-compatible client:

```json
{
  "mcpServers": {
    "bestprintondemand": {
      "type": "http",
      "url": "https://bestprintondemand.co/mcp"
    }
  }
}
```

Discovery and verification links:
- **Official MCP Registry (`v1.3.0`):** `https://registry.modelcontextprotocol.io/v0/servers?search=co.bestprintondemand`
- **Server Card:** `https://bestprintondemand.co/.well-known/mcp/server-card.json`
- **OpenAPI 3.1 Spec:** `https://bestprintondemand.co/openapi.json`
- **Full LLM Reference:** `https://bestprintondemand.co/llms-full.txt`

## 2. All 7 Live MCP Tools

1. `find_products`: Search tracked POD SKUs by category, blank model (such as Bella+Canvas 3001 or Gildan 18500), print method, and destination region.
2. `get_product_costs`: Retrieve current base price, first-item shipping, and delivered landed total per supplier.
3. `compare_suppliers`: Rank suppliers side by side on landed cost, fulfillment footprint, and turnaround.
4. `compare_pod_sku_margin`: Compute exact delivered cost, marketplace fees, net profit, margin %, and Break-Even ROAS across US, UK, EU, CA, and AU for Etsy, Etsy Offsite Ads, Shopify, TikTok Shop, and Sellfy.
5. `get_price_changes`: Inspect recent supplier base-price increases and reductions recorded by our hourly price monitor.
6. `get_holiday_deadlines`: Retrieve current seasonal shipping cutoffs by supplier and region.
7. `get_delivery_times`: Compare production plus transit estimates across regional print hubs.

## 3. Direct REST / JSON-RPC Example (`curl`)

You can also query our live SKU margin endpoint directly over HTTPS without installing an SDK:

```bash
curl -s "https://bestprintondemand.co/api/v1/sku-margin?sku=bella-canvas-3001&region=US&channel=etsy&retail=28" | jq .
```

Or invoke `tools/list` on the Streamable HTTP MCP endpoint:

```bash
curl -s -X POST "https://bestprintondemand.co/api/mcp"   -H "Content-Type: application/json"   -H "Accept: application/json, text/event-stream"   -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## 4. Open CC BY 4.0 Datasets & Interactive Dashboards

For offline pandas, DuckDB, or BI analysis, download the versioned CSV and JSON benchmark files directly:
- **GitHub Open Dataset:** [founden-bot/pod-delivered-costs-2027](https://github.com/founden-bot/pod-delivered-costs-2027)
- **Permanent Zenodo Academic DOI:** [10.5281/zenodo.24989191](https://doi.org/10.5281/zenodo.24989191)
- **Interactive 5-Region SKU Matrix:** [bestprintondemand.co/tools/sku-compare](https://bestprintondemand.co/tools/sku-compare)
- **15 2027 POD Product-Margin Hubs:** [bestprintondemand.co/margins](https://bestprintondemand.co/margins)
- **Verified Active Seller Offers & Free Trials:** [bestprintondemand.co/codes](https://bestprintondemand.co/codes)
