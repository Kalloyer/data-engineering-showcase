# Case 2: Healthcare Data Product

**Type:** implementation, predominantly my development.

## Context and objective

A client needed an analytical product to explore Brazilian public health data: the national registry of health establishments (CNES) and the professional registry of the federal medical council (CFM). CNES arrives monthly as compressed files and text tables. CFM collection needs human interaction and returns partial answers. The goal was repeatable ingestion of both sources, a consolidated view of physicians and establishments, and a production web application on a reliable base.

## Architecture

![Conceptual architecture](../assets/healthcare/architecture-conceptual.png)

*Conceptual architecture of the current design. The application release is independent of the data pipelines. No client names, endpoints or real data.*

- **Ingestion:** monthly CNES files and CFM lookups, with acquisition and extraction separated from processing and an executor parameterized by dataset and reference month, so only what failed is reprocessed.
- **Layers and modeling:** Snowflake is the official data source in Bronze, Silver and Gold, with dbt staging and marts. A controlled load of the official name reference, enriched bases, ten new CNES entities and physician-establishment relations support the consolidated physician view.
- **Orchestration:** Orchest runs the data pipelines.
- **Snapshots:** versioned data packages in S3 with their own provenance, separate from the application release cycle.
- **Back end and front end:** a Python/FastAPI API that answers from snapshots and cache first and queries Snowflake selectively under an access policy, and a React, TypeScript, Vite and Tailwind CSS interface with filters and visualizations.
- **Security:** session authentication, server-side authorization, masking of sensitive data and managed secrets.
- **Release and infrastructure:** container images in a registry, run on Kubernetes with Helm and Ingress. GitHub Actions builds and promotes the application, keeps the same SHA across build, promotion and deploy, validates digests, runs smoke tests and supports rollback.

## My contribution

I was predominantly responsible for development, from ingestion and modeling to the Data App. I investigated CNES formats, acquisition and extraction, adapted ingestion by reference month and prepared the parameterized executor. I took part in validating the CFM collection. I implemented the controlled load of the official name reference, the data enrichment and the ten new entities. I built filters, visualizations, queries and profile relations in React, TypeScript and FastAPI, and authored pull requests for security hardening, snapshot auditing and versioning, the production release and promotion between environments. I also contributed to the pipeline migration and to client training.

## Technologies

Python, SQL, Snowflake, dbt, Orchest, AWS S3, FastAPI, React, TypeScript, Vite, Tailwind CSS, Docker, Kubernetes, Helm, GitHub Actions.

## Deliveries

- Data App released to production
- Parameterized ingestion of both public sources
- Pipeline migration with layered modeling
- Official establishment names recovered by matching, with the unmatched exception kept visible
- Consolidated physician view and ten new CNES entities
- Security hardening, snapshot versioning and release automation
- Client training

## Synthetic demonstrations

![Establishments explorer, synthetic demonstration](../assets/healthcare/establishments-explorer-synthetic.png)

*Synthetic demonstration: an establishment-exploration interface rebuilt with an equivalent layout. Fictional names, municipalities and counts. Not a screenshot of the product.*

![Professionals explorer, synthetic demonstration](../assets/healthcare/professionals-explorer-synthetic.png)

*Synthetic demonstration: a professional-exploration interface rebuilt with an equivalent layout. All values are fictional.*

![Professional lookup, synthetic demonstration](../assets/healthcare/professional-lookup-synthetic.png)

*Synthetic demonstration: a consolidated professional lookup. Names, registration numbers and hours are fictional, and no real person is represented.*
