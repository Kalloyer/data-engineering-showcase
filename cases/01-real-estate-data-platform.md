# Case 1: Real Estate Data Platform

**Type:** implementation, team project.

## Context and objective

A real estate sales and rental operation needed commercial indicators by unit, broker and team leader. Sources were scattered, some were spreadsheets with entry errors, and numbers diverged between areas. The goal was a reliable, reusable data foundation, profile-based access and an executive application for commercial follow-up.

## Architecture

![Conceptual architecture](../assets/real-estate/architecture-conceptual.png)

*Conceptual architecture. The Gold layer serves two independent consumers, and source auditing runs as its own flow. No client names, endpoints or real data.*

- **Ingestion:** operational spreadsheets, a lead-management system and client systems land in the Snowflake Bronze layer. The lead integration gained historical enrichment, attribution rules, deduplication and clearer sync states.
- **Modeling:** Silver applies business rules and keeps history; Gold exposes consumption contracts. Python and Snowpark, analytical SQL and dbt do the transformations, and each event is tied to the team link and hierarchy valid in its period.
- **Orchestration:** Orchest, with notebook steps and explicit dependencies.
- **Quality:** an independent run audits the source spreadsheets and persists the result, transactionally and idempotently, in a queryable quality history.
- **Consumption:** Metabase reads Gold directly with row-level security (RLS). An authenticated executive Data App has a FastAPI back end, read-only queries, server-side indicators and bounded result caching, with an HTML and JavaScript front end.
- **Security and delivery:** protected cookie sessions, secrets outside the code, and automated back-end and interface tests in CI.

## My contribution

**Individually:** the unit and broker/leader dashboards, built from scratch; the layered modeling, carried out under the team's technical guidance on how to develop it (guidance that does not transfer the authorship of the execution); a rewrite of the CSV loading routine for a data warehouse, focused on performance and transactional persistence; and, in the Data App, a visual user filter with tests, plus test coverage and CI.

**As part of shared work:** the reorganized pipeline dependency graph, diagnosis of source-spreadsheet errors, review of sales granularity, collection and attribution rules of the lead integration, and interface and integration components of the Data App.

**With the team:** the migration, integration of the rental sources, execution with dbt and Orchest, and release checks.

## Technologies

Snowflake, Snowpark, Python, SQL, dbt, Orchest, Metabase, FastAPI, JavaScript, GitHub Actions.

## Deliveries

- Layered model migrated and tested, with history, hierarchy and RLS
- Unit and broker/leader dashboards
- Executive Data App
- Integration of the rental sources
- Quality history of the source spreadsheets
- More efficient data loads

## Synthetic demonstrations

![Unit dashboard, synthetic demonstration](../assets/real-estate/unit-dashboard-synthetic.png)

*Synthetic demonstration: a unit-tracking screen rebuilt with an equivalent layout. Fictional units, people and values. Not a screenshot of the product.*

![Executive Data App, synthetic demonstration](../assets/real-estate/executive-data-app-synthetic.png)

*Synthetic demonstration: an executive commercial view rebuilt with an equivalent layout. Fictional data. Not a screenshot of the product.*
