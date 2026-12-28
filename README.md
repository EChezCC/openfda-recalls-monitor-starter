# openFDA Recalls Monitor Starter

A tiny, MIT-licensed starter that checks FDA food, drug and device recalls, NDC listings, 510(k) clearances and warning letters from openFDA once a week with GitHub Actions and shows you which records are new since the last run.

It calls the [dvsllc/openfda-recalls-ndc-warning-letters](https://apify.com/dvsllc/openfda-recalls-ndc-warning-letters) Actor on Apify through the Apify REST API. No packages to install: `run_monitor.py` uses only the Python standard library.

- Actor page and docs: https://apify.com/dvsllc/openfda-recalls-ndc-warning-letters
- Landing page with input fields, output fields and samples: https://datavisualsolutions.com/data-apis/fda-recalls/
- All five DVS US federal open-data APIs: https://datavisualsolutions.com/data-apis/
- MCP server for AI agents (Official MCP Registry): `com.datavisualsolutions/us-open-data` v1.0.0, served by `https://mcp.apify.com?tools=dvsllc/openfda-recalls-ndc-warning-letters`

Useful for QA and regulatory teams that need to know when a supplier, ingredient or product shows up in an FDA recall.

## Quickstart (local)

```bash
git clone https://github.com/EChezCC/openfda-recalls-monitor-starter.git
cd openfda-recalls-monitor-starter
export APIFY_TOKEN="your-apify-api-token"
python3 run_monitor.py
```

Output goes to `output/`:

| File | Contents |
| --- | --- |
| `<query>.json` | Normalized records returned by the Actor |
| `<query>.csv` | The same records flattened for spreadsheets |
| `<query>.new.json` | Records not seen in the previous run |
| `new_records.csv` | All new records across queries |
| `summary.json` | Record counts and new counts per query |

To compare against an earlier run locally, copy the earlier `<query>.json` files into `output/previous/` before running again.

## Weekly monitoring with GitHub Actions (free for public repos)

1. Create your own copy of this repository (use this template or fork it).
2. In the repository, open **Settings > Secrets and variables > Actions** and add a secret named `APIFY_TOKEN` with your Apify API token. The scheduled workflow skips with a notice until `APIFY_TOKEN` is set.
3. Open the **Actions** tab, enable workflows, and run **Weekly monitor** once with **Run workflow**. That first run is the baseline.
4. After that, the workflow runs every Monday at 12:17 UTC. Each run saves its JSON and CSV files as a workflow artifact (kept 90 days) and keeps the latest results in the Actions cache so the next run can diff against them.

Default queries:

```json
{
  "food": {
    "dataset": "food_recalls",
    "maxResults": 50
  },
  "drug": {
    "dataset": "drug_recalls",
    "maxResults": 50
  },
  "device": {
    "dataset": "device_recalls",
    "maxResults": 50
  }
}
```

To change them without editing code, pass a JSON object with the same shape as the `monitor_inputs` input when you click **Run workflow**, or set the `MONITOR_INPUTS` environment variable locally. Input field reference: https://datavisualsolutions.com/data-apis/fda-recalls/

## Cost

Runs are billed to your own Apify account, pay per event. Default weekly run: 50 results per dataset x 3 datasets = 150 results, about $0.38 per weekly run at $0.0025 per result plus $0.00005 per start. GitHub Actions minutes are free for public repositories. There are no other services or paid dependencies.

## Output format

Every record uses the same normalized envelope: `source`, `dataset`, `id`, `fetchedAt`, `url`, `summary`, and `data` (normalized fields plus the original source record in `data.raw`). Records are identified by `dataset` + `id` when diffing.

## Data source

openFDA (api.fda.gov), the U.S. Food and Drug Administration's open data API. openFDA data is dedicated to the public domain under CC0 1.0.

## License

MIT. See [LICENSE](LICENSE).
