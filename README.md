# Amit Automations for Apify MCP

Check an inventory feed, validate scraped data, prepare English captions or find department inboxes. Select these four Actors directly in an MCP client without searching the Store. This configuration uses Apify's hosted service. No additional server or npm package is required.

## Connect

1. Add a remote Streamable HTTP server in your MCP client. Copy the entire line from endpoint.txt. For VS Code, merge the servers entry from mcp.json into .vscode/mcp.json in a trusted workspace.
2. Review access and sign in to your own Apify account via OAuth. Never paste a token into a prompt, shared file or repository.
3. Keep tool approvals enabled. Ask the client to list tools without running them. Look for the four names below prefixed with amitautomations--.

The URL selects Actors, but does not restrict account permissions. Apify also exposes get-actor-run, get-dataset-items, get-key-value-store-record and abort-actor-run. Keep access limited to your own runs. Do not authorize access to unrelated data.

## Try a planning prompt

> Do not call any tools. Show me which of the four Actors fits my task, the exact inputs you would send and the expected charges. Wait for approval before transferring data or starting a run.

| Task | Actor | Advertised event price |
| --- | --- | --- |
| Compare approved and incoming CSVs for missing SKUs | [supplier-inventory-feed-guard](https://apify.com/amitautomations/supplier-inventory-feed-guard) | $0.05 per completed check |
| Stop exports with missing IDs or invalid prices | [dataset-release-gate](https://apify.com/amitautomations/dataset-release-gate) | $0.05 per completed check |
| Create English TXT, SRT and VTT files | [audio-video-transcriber](https://apify.com/amitautomations/audio-video-transcriber) | $0.009 per started minute per delivered file |
| Find sales and support addresses with source links | [website-contact-intelligence-pro](https://apify.com/amitautomations/website-contact-intelligence-pro) | $0.001 per qualifying site |

The publisher of this configuration earns from paid Actor usage. Check current Store prices and additional platform costs before running. Use only authorized inputs. Do not retry a timeout until you check run history.

## Example instructions after reviewing inputs

- Compare my two supplier files. Show the affected SKUs and the decision. Do not update stock.
- Validate my completed product dataset. Report the dataset ID and blocking rows. Keep exports paused unless the decision is PASS for that ID.
- Estimate transcription costs for one authorized English recording. Stop after the estimate.
- Scan one approved company domain. Return salesEmail, salesSource, supportEmail and supportSource. Leave missing fields empty. Do not send messages.

[Apify MCP documentation](https://docs.apify.com/mcp)
