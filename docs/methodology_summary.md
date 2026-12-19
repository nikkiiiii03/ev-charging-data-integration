# Integration and connector enrichment

[Project overview](../README.md#english)

## Data integration architecture

The historical government catalogue defines the analysis population. Saved external snapshots contribute charging observations. Normalising source fields makes location and operator information easier to compare across datasets. Results are assessed at the catalogue-record level.

![Data integration architecture. Government catalogue records and external charging observations are prepared and linked, then enriched and assessed for coverage.](figures/data-integration-architecture.svg)

## Connector-type enrichment

The enrichment carries a connector description and its source forward when the matching rules identify an eligible source observation. Where the available evidence yields no usable description, the connector field remains missing so the gap can be included in the coverage review.

![Connector-type enrichment. Eligible descriptions and sources are recorded when available. Missing fields are retained for coverage review.](figures/connector-type-enrichment.svg)

## Metric interpretation

The denominator is every DC-labelled catalogue record in the historical analysis. The numerator counts those records with a connector description. A record with several connector types contributes once. The analysis reviewed unresolved fields using the available source evidence. An independently verified set of record pairs would be required for a match-quality estimate.
