# Purolator Certification Testing

This repository holds the checklist and a sample request for every product, service and option in the Purolator **SOAP** and **REST** APIs, for Development and Production, plus a runner that sends every sample for you.

| Where | What |
|---|---|
| `Purolator Certification Checklist 2026.xlsx` | The checklist — one sheet per protocol and environment |
| `samples/` | One request body per checklist row, and `samples/index.csv` listing them all |
| `runner/` | The YAML test runner: sends every row and writes your results |

## Run every test automatically

In PowerShell, from the repository folder:

```powershell
cd runner
npm install
node run-tests.js --env dev --dry-run    # shows every request, sends nothing
node run-tests.js --env dev              # runs everything in Development
```

Set your credentials as environment variables first (see [runner/README.md](https://github.com/sengerr/Purolator_Certification_Testing/blob/main/runner/README.md)). In Production the runner needs `--confirm-production`, skips the end-of-day close and voids every shipment and pickup it created.

## Getting help

1. **Purolator Community Forum** — the forum has additional support articles on the SOAP and REST APIs: keys and registration, error codes, shipping options, documents, pickups and more.
   https://purolator.my.site.com/CommunityTool/s/
2. **Still stuck?** If the forum does not answer your question, reach out to the Purolator Technical Consultants at **techconsultant@purolator.com**.

When you write, include the checklist row ID (for example `S-138` or `R-163`), the environment (Development or Production), the request you sent and the full response. The runner saves these in `runner/results/` — remove any account numbers or keys before you send them.
