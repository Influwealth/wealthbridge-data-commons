# WealthBridge Data Commons — SAP Integration

## Role in Sovereign Architecture
WealthBridge Data Commons is the shared data layer for all WealthBridge OS services.
Runs as a Python service on port 7740.

## SAP Node ID: `wealthbridge-data-commons`

## Port: 7740

## Capabilities
- `data.query` — Query shared datasets
- `data.ingest` — Ingest data from external sources
- `data.export` — Export data for downstream consumers

## Data Sets
- Client financial profiles
- Tradeline aggregations
- Tax filing records
- Settlement history
- Cannabis compliance records (from cannabiiq-data-connector)

## Upstream Services
| Service | URL | Purpose |
|---------|-----|---------|
| WealthBridge OS Orchestrator | http://localhost:8001 | Parent orchestrator |
| Federal API Vault | http://localhost:7795 | Federal data feeds |
| CannaBIIQ Connector | http://localhost:7742 | Cannabis data |

## SAP Headers (Python)
```python
sap_headers = {
    "x-sap-node-id": "wealthbridge-data-commons",
    "x-sap-trace-id": str(uuid.uuid4()),
    "x-sap-version": "1.0",
}
```

## Service Registry
Registered in `sovereign-stack/wealthbridge-os/service-registry.json`

## Branch
All synthesis work: `claude/deepflex-argus-synthesis-jWjmO`
