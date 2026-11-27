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
  "title": "Expeditious Enforcement of Capital Sentences and the Pursuit of Justice for Victims of Heinous Crimes",
  "type": "Presidential Document",
  "abstract": null,
  "document_number": "2026-24236",
  "html_url": "https://www.federalregister.gov/documents/2026/11/27/2026-24236/expeditious-enforcement-of-capital-sentences-and-the-pursuit-of-justice-for-victims-of-heinous",
  "pdf_url": "https://www.govinfo.gov/content/pkg/FR-2026-11-27/pdf/2026-24236.pdf",
  "public_inspection_pdf_url": "https://public-inspection.federalregister.gov/2026-24236.pdf?1795623311",
  "publication_date": "2026-11-27",
  "agencies": [
    {
      "raw_name": "EXECUTIVE OFFICE OF THE PRESIDENT",
      "name": "Executive Office of the President",
      "id": 538,
      "url": "https://www.federalregister.gov/agencies/executive-office-of-the-president",
      "json_url": "https://www.federalregister.gov/api/v1/agencies/538",
      "parent_id": null,
      "slug": "executive-office-of-the-president"
    }
  ],
  "excerpts": null,
  "_sourceUrl": "https://www.federalregister.gov/api/v1/documents.json?per_page=20",
  "_extractedAt": "2026-11-27T23:40:05.981Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~federal-register-us-rules/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
