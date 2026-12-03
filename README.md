# Splunk — Active Directory Audit and Windows Monitoring

Academic lab · Fall 2026

Splunk Enterprise received Windows logs and CPU/memory counters from a domain controller and a member server. The lab report contains the source for two classic dashboards with a shared time selector.

```mermaid
flowchart LR
 DC[Domain controller / Windows forwarder] --> S[Splunk Enterprise]
 SRV[Member server / Windows forwarder] --> S
 S --> G[AD group operations dashboard]
 S --> P[Performance dashboard]
```

## Scope
- Forwarder reception configured for TCP 9999 instead of 9997.
- Windows performance inputs enabled for CPU and memory.
- Group-management auditing configured through a GPO linked to Domain Controllers.
- Five global security-group event codes analyzed: 4727 (created), 4728 (member added), 4729 (member removed), 4737 (changed), 4730 (deleted).
- Two dashboards with six panels: two group-activity charts and four performance views.

## Reusable materials
The [SPL queries](queries/) and [Simple XML dashboard examples](dashboards/) are English-language reconstructions of the completed report's source. They use generic lab host labels DC and SRV1. Adapt index and field names to your own environment, restrict data access and import the XML into an authorized Splunk lab. No passwords, raw logs or original worksheet are included. The XML examples were not imported or executed during this portfolio update.

Source: completed Lab 5 report, Fall 2026, sections 2–4. Portfolio reconstruction AI-assisted.