# MCP Tool Change Monitor (Apify)

Product page: https://xsi-hq.github.io/paid-apify-catalog/mcp-tool-change-monitor/

GitHub Action that runs the public Apify Actor [xsi/mcp-tool-change-monitor](https://apify.com/xsi/mcp-tool-change-monitor) and writes the dataset rows to results.json.

The Actor is paid per event on Apify and is billed to the Apify account whose token you provide. No Base USDC wallet is needed.

## Usage

~~~yaml
name: Run MCP Tool Change Monitor
on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: result
        uses: xsi-hq/mcp-tool-change-monitor-action@v1
        with:
          apify-token: ${{ secrets.APIFY_TOKEN }}
          mcp-urls: |
            https://compare.ac/api/mcp
          max-charge-usd: '0.50'
      - uses: actions/upload-artifact@v4
        with:
          name: mcp-tool-change
          path: mcp-tool-change
~~~

Store your Apify API token as a repository secret named APIFY_TOKEN (Settings, Secrets and variables, Actions). You can create a free Apify account and copy the token from Apify Console, Settings, API & Integrations.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| apify-token | yes |  | Apify API token of the account that runs and pays for the Actor (pay per event on Apify). |
| mode | no |  | tools or skills. Empty lets the Actor choose. |
| mcp-urls | no |  | Public HTTPS MCP endpoints, one per line. |
| skill-urls | no |  | Public SKILL.md or GitHub skill URLs, one per line. |
| server-names | no |  | Optional registry names, one per line. |
| only-changes | no |  | If true, return only changed servers or skills. Schema default is false. |
| min-severity | no |  | Minimum severity to report: low, medium or high. Schema default is low. |
| output-dir | no | mcp-tool-change | Directory where results.json is written. |
| max-charge-usd | no | 1 | Maximum amount in USD the Actor run may charge to the Apify account, at least 0.01. Sent as maxTotalChargeUsd. |
| timeout-seconds | no | 600 | Maximum time to wait for the Actor run, from 30 to 3600 seconds. |

## Outputs

| Output | Description |
|---|---|
| row-count | Number of dataset rows written to results.json. |
| error-count | Number of dataset rows that carry an error. |
| results-json | Path of results.json. |
| output-dir | Directory containing the result files. |

## Price

Pricing is set by the Actor on Apify and can change: see the [pricing page](https://apify.com/xsi/mcp-tool-change-monitor/pricing). On the FREE plan, read from the public Apify API on 2026-12-25, one MCP server check costs $0.001, one audited skill costs $0.01, and one changed skill costs $0.005. max-charge-usd caps what one run can charge.

## Links

- Actor on the Apify Store: https://apify.com/xsi/mcp-tool-change-monitor
- Apify MCP tool for AI agents: https://mcp.apify.com?tools=xsi/mcp-tool-change-monitor
- XSI-Ai: https://xsi-ai.com

## n8n workflow

Importable n8n workflow: [n8n/mcp-tool-change-monitor-n8n.json](n8n/mcp-tool-change-monitor-n8n.json). It calls the public paid Apify Actor [xsi/mcp-tool-change-monitor](https://apify.com/xsi/mcp-tool-change-monitor) at `https://api.apify.com/v2/acts/xsi~mcp-tool-change-monitor/run-sync-get-dataset-items` with a `maxTotalChargeUsd` cap. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. This file is not an n8n library listing.

## Make blueprint

Importable Make blueprint: [make/mcp-tool-change-monitor-make.json](make/mcp-tool-change-monitor-make.json). In the Make Scenario Builder, open the three dots menu, choose Import blueprint, and select this file. It uses the Make HTTP module to call the public paid Apify Actor [xsi/mcp-tool-change-monitor](https://apify.com/xsi/mcp-tool-change-monitor) at `https://api.apify.com/v2/acts/xsi~mcp-tool-change-monitor/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## Activepieces flow

Importable Activepieces flow: [activepieces/mcp-tool-change-monitor-activepieces.json](activepieces/mcp-tool-change-monitor-activepieces.json). In Activepieces, open Automations, choose Import Flow, and select this file. It uses the Activepieces HTTP piece to POST to the public paid Apify Actor [xsi/mcp-tool-change-monitor](https://apify.com/xsi/mcp-tool-change-monitor) at `https://api.apify.com/v2/acts/xsi~mcp-tool-change-monitor/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## License

MIT
