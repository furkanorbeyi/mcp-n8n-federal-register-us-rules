# US Federal Register New Regulations & Rules API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://www.federalregister.gov/api/v1/documents.json?per_page=20` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/federal-register-us-rules
- **Apify Actor ID:** `furkan_orbeyi/federal-register-us-rules`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-federal-register-us-rules": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/federal-register-us-rules"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "Truth in Lending (Regulation Z)",
  "type": "Rule",
  "abstract": "The Board and the Bureau (collectively, Agencies) are publishing final rules amending the official interpretations for the Agencies' regulations that implement the Truth in Lending Act (TILA). The Dodd-Frank Wall Street Reform and Consumer Protection Act (Dodd- Frank Act) amended TILA to require that the dollar threshold for exempt consumer credit transactions be adjusted annually by the annual percentage increase in the Consumer Price Index for Urban Wage Earners and Clerical Workers (CPI-W). Based on the annual percentage increase in the CPI-W as of June 1, 2026, the exemption threshold will increase from $73,400 to $76,300 effective January 1, 2027. Because the Dodd- Frank Act also requires similar adjustments in the Consumer Leasing Act's threshold for exempt consumer leases, the Agencies are making similar amendments to each of their respective regulations implementing the Consumer Leasing Act elsewhere in the Rules section of this issue of the Federal Register.",
  "document_number": "2026-24346",
  "html_url": "https://www.federalregister.gov/documents/2026/11/30/2026-24346/truth-in-lending-regulation-z",
  "pdf_url": "https://www.govinfo.gov/content/pkg/FR-2026-11-30/pdf/2026-24346.pdf",
  "public_inspection_pdf_url": "https://public-inspection.federalregister.gov/2026-24346.pdf?1795641312",
  "publication_date": "2026-11-30",
  "agencies": [
    {
      "raw_name": "FEDERAL RESERVE SYSTEM",
      "name": "Federal Reserve System",
      "id": 188,
      "url": "https://www.federalregister.gov/agencies/federal-reserve-system",
      "json_url": "https://www.federalregister.gov/api/v1/agencies/188",
      "parent_id": null,
      "slug": "federal-reserve-system"
    },
    {
      "raw_name": "Consumer Financial Protection Bureau",
      "name": "Consumer Financial Protection Bureau",
      "id": 573,
      "url": "https://www.federalregister.gov/agencies/consumer-financial-protection-bureau",
      "json_url": "https://www.federalregister.gov/api/v1/agencies/573",
      "parent_id": null,
      "slug": "consumer-financial-protection-bureau"
    }
  ],
  "excerpts": "The Board and the Bureau (collectively, Agencies) are publishing final rules amending the official interpretations for the Agencies' regulations that implement the Truth in Lending Act (TILA). The Dodd-Frank Wall Street Reform and Consumer Protection...",
  "_sourceUrl": "https://www.federalregister.gov/api/v1/documents.json?per_page=20",
  "_extractedAt": "2026-11-30T18:58:45.895Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~federal-register-us-rules/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
