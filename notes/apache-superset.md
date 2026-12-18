# 📊 Apache Superset — A Study Note

> **Level:** 🟡 Intermediate · **Reading time:** ~15 min · **Prerequisites:** SQL; [Database Indexing](database-indexing.md) and [Caching Strategies](caching-strategies.md) help for the performance sections.

**Apache Superset** is an open-source platform for **data exploration and dashboards**: you connect it to a SQL database, define datasets, build charts with a no-code explorer or SQL, and arrange them into interactive dashboards. It started at Airbnb in 2015 (Maxime Beauchemin, also the creator of Airflow), became a top-level Apache project in 2021, and is Apache-2.0 licensed.

> **The one-line thesis:** *Superset is a thin, SQL-native layer over your database, not a data store.* Every chart is a SQL query against your warehouse, so Superset is exactly as fast, as fresh and as correct as the database and datasets under it. Invest in those, and Superset is a capable free BI tool; skip them, and no setting will save you.

## Table of contents

- [1. What it is, and isn't](#1-what-it-is-and-isnt)
- [2. Architecture](#2-architecture)
- [3. The core objects: database → dataset → chart → dashboard](#3-the-core-objects-database--dataset--chart--dashboard)
- [4. SQL Lab and Jinja templating](#4-sql-lab-and-jinja-templating)
- [5. Performance: where the time goes](#5-performance-where-the-time-goes)
- [6. Security: roles, row-level security, embedding](#6-security-roles-row-level-security-embedding)
- [7. Alerts, reports and the API](#7-alerts-reports-and-the-api)
- [8. What's new in 5.x and 6.x](#8-whats-new-in-5x-and-6x)
- [9. Running it](#9-running-it)
- [10. Superset vs. the alternatives](#10-superset-vs-the-alternatives)
- [11. Best practices & anti-patterns](#11-best-practices--anti-patterns)
- [12. Go deeper](#12-go-deeper)

---

## 1. What it is, and isn't

| Superset **is** | Superset **is not** |
| --------------- | ------------------- |
| A web app for exploring data and building dashboards | A database or warehouse: it stores metadata, not your data |
| SQL-native: anything the database can query, it can chart | An ETL or modelling tool: shaping data is dbt's or your pipeline's job |
| Connected to almost any SQL engine through SQLAlchemy | A full semantic layer like LookML (its metrics layer is thin; see [section 3](#3-the-core-objects-database--dataset--chart--dashboard)) |
| Open source and self-hosted (or hosted by Preset) | Free to run: you operate the servers, workers, cache and upgrades |
| Embeddable in your own product | A spreadsheet: pivoting exists, but it's not Excel |

It fits best where there's a **SQL warehouse** (Postgres, Snowflake, BigQuery, ClickHouse, Trino, Druid, DuckDB and dozens more), engineers or analysts who are comfortable with SQL, and a reason to avoid per-seat BI licences or vendor lock-in.

## 2. Architecture

```
            browser (React app)
                   │  REST / JSON
                   ▼
  ┌───────────── web servers (Flask + Gunicorn) ─────────────┐
  │  explore & dashboards · SQL Lab · REST API · security     │
  └───────┬───────────────┬───────────────────┬───────────────┘
          │               │                   │
   metadata DB       cache (Redis)      Celery workers ◄── message broker (Redis)
 (Postgres/MySQL:   chart data, query   async SQL Lab, alerts & reports,
  users, charts,    results, filter     thumbnails, cache warm-up
  dashboards,       state, thumbnails        │
  datasets)                                  │
          └──────────────┬───────────────────┘
                         ▼  SQLAlchemy + DB driver
             your databases / warehouses
```

- **Web tier:** a Python **Flask** app (security from Flask-AppBuilder) serving a **React** front end and a REST API. Stateless, so scale it horizontally.
- **Metadata database:** Postgres or MySQL in production (SQLite only for trying it out). It holds definitions only: users, roles, connections, datasets, charts and dashboards.
- **Cache:** usually **Redis**. Caches chart data, SQL Lab results, filter state and thumbnails. It's the biggest lever on dashboard speed.
- **Workers:** **Celery** runs work that shouldn't block a web request: long SQL Lab queries, scheduled alerts and reports (which render dashboards in a headless browser), thumbnails, and cache warm-up. **Celery beat** schedules them.
- **Connectors:** each data source needs a **SQLAlchemy dialect** and driver. Superset's "DB engine specs" add per-database knowledge: time-grain SQL, how to cancel a query, how to fetch metadata.

## 3. The core objects: database → dataset → chart → dashboard

| Object | What it is | Tips |
| ------ | ---------- | ---- |
| **Database** | A connection (SQLAlchemy URI plus options) | Use a **read-only** user; set which schemas are exposed; turn on async queries for slow engines. |
| **Dataset** | A table, or a SQL query, that charts are built on. **Physical** = a real table or view; **virtual** = a saved SQL query. | This is Superset's semantic layer: give columns labels and descriptions, mark the time column, and define **metrics** (`SUM(revenue)`) and **calculated columns** (`CASE ...`) once, here. |
| **Chart** | A visualisation of one dataset: type, metrics, dimensions, filters, time range | 40+ types (ECharts-based), from tables and big numbers to time series, maps and Sankey diagrams. |
| **Dashboard** | A layout of charts with **native filters** and cross-filtering | Filters can depend on each other (country → city); clicking a chart can filter the others. |

**Datasets are where quality is won or lost.** A metric defined once on a dataset is consistent everywhere; the same calculation typed into twenty charts will drift. Prefer **physical datasets on modelled tables** (built by dbt or your pipeline) over large virtual datasets, which become a hidden, untested transformation layer inside the BI tool.

Superset's metrics layer is per-dataset, not a shared model of joins and entities like LookML or a dbt Semantic Layer. Work on proper **semantic layer integration** is in progress (an external provider can be registered behind the `SEMANTIC_LAYERS` feature flag in 2026); until it ships, keep shared business logic in the warehouse or in dbt.

## 4. SQL Lab and Jinja templating

**SQL Lab** is a browser SQL IDE: a schema browser, autocomplete, query history, saved queries, and results you can turn straight into a dataset and chart. Long queries can run **asynchronously** on the Celery workers, with results stored in a results backend, so a 10-minute query doesn't hold a web request open.

**Jinja templating** (enabled with the `ENABLE_TEMPLATE_PROCESSING` feature flag) lets virtual datasets and SQL Lab queries react to context:

```sql
SELECT order_date, region, SUM(amount) AS revenue
FROM orders
WHERE 1 = 1
{% if filter_values('region') %}
  AND region IN {{ filter_values('region') | where_in }}
{% endif %}
  AND sales_rep = '{{ current_username() }}'   -- each user sees their own rows
GROUP BY 1, 2
```

Useful macros include `filter_values()` (the dashboard filter's selections), `current_username()` / `current_user_id()`, `url_param()`, and `from_dttm` / `to_dttm` (the chart's time range). Two cautions:

- **Templated SQL is code.** Review it like code: it's easy to write a query that ignores filters or scans a whole table.
- **Don't build security on it.** A user who can edit the SQL can remove the clause. Use row-level security for that ([section 6](#6-security-roles-row-level-security-embedding)).

## 5. Performance: where the time goes

Each chart on a dashboard is **at least one query**, and a dashboard runs them in parallel. A 20-chart dashboard is 20+ queries every time someone opens it with a cold cache. So:

1. **The database does the work.** Superset generates SQL; your engine runs it. Use an analytical engine for analytical dashboards: columnar warehouses (Snowflake, BigQuery, Redshift), real-time OLAP (ClickHouse, Druid, Pinot) or Trino. Pointing dashboards at a busy OLTP primary hurts both.
2. **Model for the dashboard.** Pre-aggregate in the pipeline (daily rollups, materialised views), partition and index on the filter and time columns (see [Database Indexing](database-indexing.md)), and avoid virtual datasets with heavy joins.
3. **Cache deliberately.** Set cache timeouts per database, dataset or chart, matched to how fresh the data really is. **Warm** the cache for important dashboards with a Celery job after the nightly load. A hit costs milliseconds; a miss costs a warehouse query. (See [Caching Strategies](caching-strategies.md).)
4. **Limit what users can do by accident.** Row limits, query timeouts, and fewer charts per dashboard; use tabs to defer loading charts that aren't visible.
5. **Watch it.** Superset logs every query with its duration. The slowest charts and the most-opened dashboards tell you where to spend modelling effort.

## 6. Security: roles, row-level security, embedding

**Roles.** Built-in roles are **Admin**, **Alpha** (can see all data and create content), **Gamma** (sees only what it's granted), plus **sql_lab** and **Public**. Real deployments create custom roles from fine-grained permissions such as `datasource access on [db].[table]`. Sign-in can use the internal database, **OAuth/OIDC** (Okta, Google, Azure AD and others) or LDAP. See [OAuth 2.0, OIDC & SSO](oauth-oidc-sso.md).

**Row-level security (RLS).** Rules attach a SQL `WHERE` clause to a table for chosen roles, such as `tenant_id = 42` or `region = 'EU'`. Superset adds it to every query on that table, including SQL behind charts. This is the right way to restrict rows. Two caveats: RLS applies to datasets and charts, but **SQL Lab users can query tables directly**, so don't give SQL Lab to roles that must be row-restricted. And test rules with a real user of that role, not as an admin.

**Embedding.** To put a dashboard inside your own product:

1. Your **back end** asks Superset's API for a short-lived **guest token** (`POST /api/v1/security/guest_token/`), naming the dashboard and the RLS clauses for this user (`tenant_id = 42`).
2. Your **front end** uses the embedded SDK (`@superset-ui/embedded-sdk`, `embedDashboard(...)`) to render the dashboard in an iframe, passing a function that fetches the token.
3. The user never logs into Superset. The token carries what they may see, and expires.

This is the standard pattern for **customer-facing analytics** in multi-tenant SaaS. Never mint guest tokens in the browser, and always set the tenant RLS clause server-side.

## 7. Alerts, reports and the API

- **Reports:** email or Slack a dashboard or chart (PNG, PDF or CSV) on a schedule. A worker renders the dashboard in a **headless browser**, which is the most fragile part of most deployments: it needs the browser, fonts, and a service account that can log in.
- **Alerts:** run a SQL query on a schedule and notify when a condition holds (`SELECT COUNT(*) ... > 0`). Handy, but not a replacement for real monitoring.
- **REST API:** charts, dashboards, datasets, databases, security and SQL execution are all available over the API (OpenAPI docs at `/swagger/v1`). Dashboards can be **exported and imported as YAML bundles**, which allows version control and promotion from staging to production ("dashboards as code").

## 8. What's new in 5.x and 6.x

| Release | Highlights |
| ------- | ---------- |
| **5.0** (2025) | A large release with many UX and performance improvements and continued hardening. |
| **6.0** | The front end moved to **Ant Design v5** with token-based **theming and dark mode**; SQL parsing moved from `sqlparse` to **`sqlglot`** (better dialect support and SQL analysis); **dataset folders** to organise columns and metrics; and an embedded SDK with drill-to-detail, events and dynamic theming. |
| **6.1** | An **Extensions framework** (for example, swapping SQL Lab's editor for Monaco or CodeMirror) with a developer portal and CLI, and an official **MCP service** so AI assistants can explore data, build charts and query through Superset with its permissions applied (see [Model Context Protocol](model-context-protocol.md)). |
| In progress | **Semantic layer** integration (`SEMANTIC_LAYERS` flag), async task framework work. |

Major versions remove deprecated features and change configuration. **Read `UPDATING.md`** in the repository before every upgrade, upgrade one major version at a time, and back up the metadata database first (`superset db upgrade` migrates it).

## 9. Running it

**To try it:** the repository's Docker Compose setup starts the web app, metadata database, Redis and workers with example dashboards. Good for learning, not for production.

**For production:**

- **Kubernetes with the official Helm chart** is the common route; it runs web, worker and beat as separate deployments.
- **Configuration** lives in `superset_config.py`: the metadata DB URI, Redis for cache and Celery, feature flags, authentication, and a strong **`SECRET_KEY`**, which encrypts stored database passwords. Changing it later needs a re-encryption step, so set it once and keep it in a secret manager.
- **Postgres** for the metadata DB, with backups. It's small but holds every dashboard.
- **Separate worker pools** for SQL Lab, reports and thumbnails, so a backlog of reports doesn't delay interactive queries.
- **Pin a version**, run upgrades in staging first, and keep custom code (plugins, extensions, security managers) small, because it's what breaks on upgrade.

**Managed:** [Preset](https://preset.io), founded by Superset's creator, hosts Superset as a service if you want the tool without operating it.

## 10. Superset vs. the alternatives

| Tool | Model | Choose it when |
| ---- | ----- | -------------- |
| **Superset** | Open source, self-hosted or Preset | SQL-comfortable users, many data sources, embedding, no per-seat licences, willing to operate it |
| **Metabase** | Open source core plus commercial editions | Non-technical users who want the simplest question-asking UI; quicker to set up |
| **Looker** | Commercial (Google) | A governed semantic model (LookML) and consistent metrics across a big organisation |
| **Power BI / Tableau** | Commercial | Microsoft- or Salesforce-centred companies, rich desktop authoring, business analysts |
| **Grafana** | Open source plus cloud | Time-series and operational monitoring; Superset is for business analytics |
| **Lightdash, Evidence** | Open source | You live in dbt and want BI defined from dbt models or as code |

The honest trade-off: Superset gives you breadth (connectors, chart types, embedding) and freedom (no licences, full control) in exchange for **running and upgrading it yourself** and doing the semantic modelling elsewhere.

## 11. Best practices & anti-patterns

**Do:**

- ✅ **Model upstream** (dbt or your pipeline) and build **physical datasets** on clean tables.
- ✅ **Define metrics once** on the dataset, with descriptions, and certify the important ones.
- ✅ **Connect with read-only users**, one per database, with only the schemas people need.
- ✅ **Use RLS for restrictions** and guest tokens for embedding, set on the server.
- ✅ **Cache and warm** the dashboards people open every morning.
- ✅ **Version-control important dashboards** with export/import, and promote them between environments.
- ✅ **Read `UPDATING.md`** and test upgrades in staging.

**Don't:**

- ❌ **Point dashboards at a production OLTP primary.** Use a replica or a warehouse.
- ❌ **Hide business logic in giant virtual datasets** that nobody reviews or tests.
- ❌ **Give SQL Lab to roles that RLS must restrict.**
- ❌ **Build 40-chart dashboards.** Split them, use tabs, or pre-aggregate.
- ❌ **Lose or rotate `SECRET_KEY` casually.** Stored connection passwords depend on it.
- ❌ **Expect Superset to be the source of truth for metric definitions** across tools; it isn't one yet.

## 12. Go deeper

Related material in this library:

- 📝 **[Database Indexing](database-indexing.md)**: why a dashboard filter on an unindexed column scans the whole table.
- 📝 **[Database Optimization & Performance Checklist](database-optimization-performance-checklist.md)**: the query-plan review behind slow charts.
- 📝 **[Caching Strategies](caching-strategies.md)**: cache-aside, timeouts and stampedes, which are exactly Superset's chart cache.
- 📝 **[Stream Processing](stream-processing.md)**: feeding real-time OLAP engines (Druid, Pinot, ClickHouse) that Superset queries.
- 📝 **[OAuth 2.0, OIDC & SSO](oauth-oidc-sso.md)**: signing users into Superset through your identity provider.
- 📝 **[Model Context Protocol](model-context-protocol.md)**: the protocol behind Superset 6.1's MCP service.

### Primary references

- [Apache Superset documentation](https://superset.apache.org/docs/intro) and the [GitHub repository](https://github.com/apache/superset), including `UPDATING.md` and the `CHANGELOG/` folder.
- Release notes: [Superset 6.0](https://preset.io/blog/apache-superset-6-0-release/) and [6.1](https://preset.io/blog/apache-superset-6-1-release/) (Preset), and the [Apache release catalogue](https://release-catalog.apache.org/superset/6.1.0/index.html).
- Superset docs: [MCP server deployment](https://superset.apache.org/admin-docs/configuration/mcp-server) and [using AI with Superset](https://superset.apache.org/user-docs/using-superset/using-ai-with-superset/).
- Preset: [Semantic layers in Superset](https://preset.io/blog/semantic-layers-in-superset/) and the [MCP service deep dive](https://preset.io/blog/superset-mcp-service-deep-dive/).
- Maxime Beauchemin, [*The Rise of the Data Engineer*](https://medium.com/free-code-camp/the-rise-of-the-data-engineer-91be18f1e603) (2017): the thinking behind Airflow and Superset.

*Original study note. Feature flags, versions and APIs change between releases: check the docs for your version. Corrections and additions welcome via a PR (see [CONTRIBUTING](../CONTRIBUTING.md)).*
