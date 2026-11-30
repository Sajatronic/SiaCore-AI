# SiaCore-AI Data Agent

**An automated electronics supply-chain data synchronization agent that collects component pricing, stock availability, and distributor information from the Nexar API and synchronizes it with Supabase.**

The agent is designed to maintain reliable and consistent supplier data through strict MPN validation, distributor name normalization, duplicate prevention, automated stock upserts, and controlled batch processing.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Configuration](#configuration)
- [Running the Agent](#running-the-agent)
- [Batch Processing and Checkpoint Management](#batch-processing-and-checkpoint-management)
- [Distributor Resolution and Deduplication](#distributor-resolution-and-deduplication)
- [Stock Synchronization and Data Integrity](#stock-synchronization-and-data-integrity)
- [Distributor Data Enrichment](#distributor-data-enrichment)
- [Logging and Monitoring](#logging-and-monitoring)
- [API Reliability and Error Handling](#api-reliability-and-error-handling)
- [Database Migrations](#database-migrations)
- [Important Operational Notes](#important-operational-notes)

---

## Overview

NexusFlow Data Agent automates the collection and synchronization of electronic component supply-chain data.

It retrieves component information and supplier offers from the **Nexar API**, processes and validates the returned data, resolves distributor identities, and synchronizes pricing and availability records with a **Supabase PostgreSQL database**.

The system also includes an offline distributor enrichment workflow that extracts additional company information from distributor websites.

Its main objective is to improve data reliability, prevent duplicate records, and maintain up-to-date supplier information while respecting API rate limits.

## Key Features

- **Automated Data Collection:** Retrieves electronic component and supplier offer information through the Nexar GraphQL API.
- **Batch Processing:** Processes a configurable number of MPNs per execution.
- **Checkpoint Management:** Resumes processing from the last saved position.
- **Strict MPN Validation:** Prevents incorrect component matches while supporting formatting variations.
- **Distributor Deduplication:** Uses deterministic name normalization and matching to avoid duplicate distributor records.
- **Automated Stock Synchronization:** Inserts or updates supplier offers using database-level conflict handling.
- **Distributor Enrichment:** Extracts company information, including founding year, from distributor websites.
- **API Retry Mechanism:** Handles temporary network and server failures with exponential backoff.
- **Execution Logging:** Maintains a summary record for each agent run in Supabase.
- **Database Integrity:** Uses unique constraints, migrations, and controlled default values to maintain consistent records.

## System Architecture

The system consists of two independent workflows:

1. Live Data Synchronization Pipeline
2. Offline Distributor Enrichment Pipeline

### Architecture Diagram

![NexusFlow Data Agent Architecture](docs/data-flow.png)

### 1. Live Data Synchronization Pipeline

The live pipeline retrieves component and supplier information from Nexar and synchronizes it with Supabase.

**Workflow:**

1. **Execution Trigger:** Starts through a manual command or scheduled execution.
2. **MPN Retrieval:** Retrieves component MPNs from the `parts` table in Supabase.
3. **Nexar API Request:** Sends GraphQL queries to retrieve component and supplier offer information.
4. **MPN Validation:** Validates returned component identifiers against the requested MPN.
5. **Result Consolidation:** Merges supplier offers from all matching component results to avoid losing data when Nexar returns multiple records for the same MPN.
6. **Distributor Resolution:** Normalizes distributor names and matches them against existing database records.
7. **Distributor Management:** Reuses existing distributor codes or creates new distributor records when no match is found.
8. **Stock Synchronization:** Inserts or updates supplier offers in the `stock` table.
9. **Execution Tracking:** Updates the run summary in `agent_logs` and maintains the local processing checkpoint.

### 2. Offline Distributor Enrichment Pipeline

This workflow enriches existing distributor records independently of live Nexar synchronization.

It reads distributor records from Supabase and attempts to extract additional company information from their websites.

The `--scrape-founded-year` functionality supports:

- Extracting structured `foundingDate` information from JSON-LD metadata.
- Using explicit textual indicators such as `Founded`, `Established`, `Since`, and `Est.` as a fallback.
- Validating extracted years before updating the database.
- Recording the extraction source and supporting text in `research_notes`.
- Recording `Not found` when no reliable founding year can be extracted, according to the configured project decision.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application and automation logic |
| Nexar GraphQL API | Component, pricing, and supplier data retrieval |
| Supabase | PostgreSQL database and data synchronization |
| REST API Client | Communication with Supabase |
| SQL | Database constraints, schema updates, and migrations |
| APScheduler | Scheduled agent execution |
| JSON | Local checkpoint persistence |
| Python Logging | Execution diagnostics and error reporting |

---

## Project Structure

```text
Scraper-Agent/
│
├── main.py
├── config.py
├── nexar_client.py
├── stock_sync.py
├── distributor_resolver.py
├── parts_resolver.py
├── backfill_distributors.py
├── scheduler.py
├── checkpoint.py
├── checkpoint.json
├── logger.py
│
├── migration_001.sql
├── migration_002.sql
├── migration_003.sql
├── migration_004.sql
├── migration_005.sql
├── migration_006.sql
├── migration_007.sql
│
├── debug_all_parts_lifecycle.py
├── debug_lead_time.py
│
├── requirements.txt
├── .gitignore
└── README.md
```

### Core Modules

| Module | Responsibility |
|---|---|
| `main.py` | Application entry point and execution orchestration |
| `config.py` | Environment configuration and distributor defaults |
| `nexar_client.py` | Nexar API communication and retry handling |
| `stock_sync.py` | MPN validation, result consolidation, and stock upserts |
| `distributor_resolver.py` | Distributor normalization, matching, and creation |
| `parts_resolver.py` | Component record resolution |
| `checkpoint.py` | Batch processing position management |
| `scheduler.py` | Scheduled agent execution |
| `logger.py` | Run-level logging and summary updates |
| `backfill_distributors.py` | Offline distributor data enrichment |

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Sajatronic/SiaCore-AI.git
cd SiaCore-AI
```

If you are using the standalone `scraper-agent` branch, switch to it:

```bash
git checkout scraper-agent
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and provide the required credentials:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_supabase_service_role_key

NEXAR_CLIENT_ID=your_nexar_client_id
NEXAR_CLIENT_SECRET=your_nexar_client_secret
```

Additional configuration values can be added as needed.

**Security Note:** Never commit `.env` files or expose API credentials in source code.

---

## Configuration

The agent uses `config.py` and environment variables to control its behavior.

Important settings include:

| Variable | Description | Default |
|---|---|---|
| `MAX_PARTS_PER_RUN` | Maximum number of MPNs processed per batch | `50` |
| `NEXAR_REQUEST_DELAY_SECONDS` | Delay between Nexar requests | `1.0` |

The agent also uses `NEW_DISTRIBUTOR_DEFAULTS` in `config.py` to define safe initial values for newly created distributors.

Examples include:

- `vetting_status = "Not Vetted"`
- `relationship_tier = "Not Engaged"`
- `years_relationship = 0.0`
- `quality_issues_l12m = 0`

`on_time_delivery_rate` is intentionally left `NULL` when no delivery history exists.

---

## Running the Agent

### Manual Execution

To process a single component immediately:

```bash
python main.py --mpn LM358 --type manual
```

To process a batch of components:

```bash
python main.py --batch --type manual
```

To override the batch size for one execution:

```bash
python main.py --batch --limit 20 --type manual
```

To reset the checkpoint and restart processing from the beginning:

```bash
python main.py --batch --reset-checkpoint
```

### Scheduled Execution

Run the scheduler:

```bash
python scheduler.py
```

The scheduler runs the batch processing workflow periodically.

The default schedule is hourly and can be modified through the `CronTrigger` configuration in `scheduler.py`.

The agent can also be deployed as a persistent service using Docker or a hosting platform such as Railway or Render, provided that persistent storage is configured for the checkpoint file.

---

## Batch Processing and Checkpoint Management

Nexar API requests are subject to rate limits. Therefore, the agent does not process every component in a single execution.

Instead, it uses a controlled batch processing mechanism.

### How It Works

1. Retrieves all MPNs from the `parts` table in Supabase.
2. Orders the records by `id` to maintain a consistent processing sequence.
3. Processes only the configured number of components per execution.
4. Applies a configurable delay between Nexar API requests.
5. Saves the current processing position in `checkpoint.json`.
6. Resumes from the saved position during the next execution.
7. Returns to the beginning after reaching the end of the list.

### Example

If the database contains 500 components and the batch size is 50:

- Each execution processes 50 components.
- Ten executions cover the full list once.
- Subsequent executions continue the round-robin cycle.

### Checkpoint Storage

The `checkpoint.json` file is stored locally alongside the application.

**Important:** Deployments using ephemeral storage must mount a persistent volume for this file. Otherwise, the processing position may reset after a service restart.

Changes to the `parts` table during processing can also affect the relative position of the saved index. This may cause some components to be processed again or delayed until a later cycle.

---

## Distributor Resolution and Deduplication

Distributor deduplication is a core part of the data synchronization process.

The system uses deterministic name normalization and matching rather than creating a new distributor record for every API response.

### Resolution Workflow

1. Receives a distributor name from Nexar.
2. Converts the name to lowercase.
3. Removes configured noise words such as `Inc`, `Ltd`, and `Electronics`.
4. Removes unnecessary symbols and whitespace.
5. Compares the normalized name against existing distributor records.
6. Reuses the existing `D_code` when an exact normalized match is found.
7. Creates a new distributor record only when no match exists.

### New Distributor Defaults

New distributor records receive explicitly configured default values through `NEW_DISTRIBUTOR_DEFAULTS`.

The implementation avoids dynamically assigning `"Unknown"` to every database column, since columns may have different data types, such as Boolean, integer, and date.

New fields must be explicitly configured in `config.py`.

---

## Stock Synchronization and Data Integrity

The `stock_sync.py` module handles the validation and synchronization of supplier offers.

### Strict MPN Matching

The agent validates returned component identifiers before processing their supplier offers.

MPN comparison uses a deterministic normalization function that:

- Converts characters to uppercase.
- Removes non-alphanumeric characters.
- Compares normalized identifiers.

This allows formatting differences such as:

```text
ATTINY13ASSUR
ATTINY13A-SSUR
```

to be treated as equivalent for comparison.

However, genuinely different identifiers remain separate:

```text
EQCO30R5.D
EQCO30R5.D-TRAY
```

The original requested MPN remains unchanged in the database.

### Multiple Results for the Same MPN

Nexar may return multiple component records containing the same MPN.

The agent therefore:

- Collects all component results matching the requested MPN.
- Merges their supplier offer lists.
- Uses the first exact matching component record for the main component information.
- Extracts lifecycle information from the first matching record containing an actual value.

This prevents supplier offers from being silently discarded when they appear in a matching result other than the first one.

### Stock Upsert Strategy

Supplier offers are synchronized using a database upsert operation.

The logical conflict key is:

```text
(mpn, distributer_code, Supplier_SKU, Price_Break_Qty)
```

This is supported by a corresponding database-level unique constraint.

The implementation uses upsert rather than a separate SELECT followed by INSERT or UPDATE, reducing potential race conditions during concurrent executions.

### Supplier SKU Handling

`Supplier_SKU` is cleaned using `.strip()`.

If the SKU is missing or empty, the agent generates a deterministic fallback:

```text
NOSKU-{mpn}-{distributor_code}
```

This helps ensure that the database unique constraint can prevent duplicate records even when the original SKU is unavailable.

### Lifecycle Status

The lifecycle value extracted from Nexar is written to:

```text
Manufacturer_Lifecycle_Status
```

The previous `Lifecycle_Status` column is retained separately.

### Preferred Supplier Flag

The `is_preferred_supplier` field is derived from the distributor's actual `dealt_with` value:

| `dealt_with` | `is_preferred_supplier` |
|---|---|
| `Yes` | `true` |
| `No` | `false` |
| Unknown | `NULL` |

No value is inferred when the distributor's relationship status is unknown.

### Lead Time Handling

Lead time is not estimated when Nexar does not provide a reliable value.

For RFQ offers without an available lead time, the field remains `NULL` and a warning is recorded.

---

## Distributor Data Enrichment

The `backfill_distributors.py` module provides an offline workflow for enriching distributor records using their websites.

### Founding Year Extraction

The `--scrape-founded-year` flag attempts to retrieve a company's founding year.

The extraction process follows two stages:

1. **Structured Data:** Checks JSON-LD metadata for a `foundingDate` property.
2. **Text-Based Fallback:** Searches for explicit indicators such as `Founded`, `Established`, `Since`, and `Est.` followed by a four-digit year.

Extracted years are validated against a reasonable range, starting from 1900 and ending at the current year.

### Data Storage

When a reliable year is found:

- The value is written directly to `company_founded_year`.
- The source and supporting text are recorded in `research_notes`.

When no reliable year is found, the literal value `Not found` is stored according to the project's data-handling decision.

Records containing `Not found` are not automatically retried unless their values are reset to `NULL`.

### URL Normalization

The enrichment workflow also handles website URLs that do not include a scheme.

For example:

```text
tomark.co.uk
```

is normalized to:

```text
https://tomark.co.uk
```

This prevents URL parsing errors caused by missing schemes.

---

## Logging and Monitoring

The agent uses the `agent_logs` table to maintain one summary record per execution.

It does not create a separate database record for every individual log message.

### Run Lifecycle

**1. Execution Start**

A new row is inserted immediately with:

```text
status = running
```

**2. Execution Processing**

Informational messages, warnings, and errors are printed to the terminal and aggregated internally.

**3. Execution Completion**

The same database row is updated with the final execution summary.

### Log Schema

| Field | Description |
|---|---|
| `id` | Unique execution record identifier |
| `run_timestamp` | Execution timestamp |
| `source_name` | Data source identifier |
| `records_fetched` | Number of MPNs processed |
| `records_updated` | Number of stock rows inserted or updated |
| `records_skipped` | Number of distributors requiring manual review |
| `status` | Final execution status |
| `error_message` | Summary of errors, warnings, and additional execution notes |

Supported final statuses include:

- `success`
- `partial_success`
- `failed`

The `error_message` field also includes relevant information such as the number of new and matched distributors, since dedicated database columns are not currently available for these metrics.

---

## API Reliability and Error Handling

The Nexar client implements automatic retries for temporary failures.

### Retry Policy

`search_part` retries up to three times when encountering:

- Network errors.
- Request timeouts.
- HTTP `429` responses.
- HTTP `500`, `502`, `503`, and `504` responses.

The retry delay follows exponential backoff:

| Attempt | Delay |
|---|---|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |

Errors such as HTTP `401`, HTTP `400`, and logical GraphQL errors are raised immediately rather than retried.

After all retry attempts are exhausted, the client raises:

```python
NexarRetryExhaustedError
```

This approach avoids unnecessary retries for failures that are unlikely to be resolved by waiting.

---

## Database Migrations

The project includes SQL migrations for database schema updates and data corrections.

Migrations should be reviewed and applied in their intended numerical order.

| Migration | Purpose |
|---|---|
| `migration_001.sql` | Adds a unique constraint to stock offers, introduces `Manufacturer_Lifecycle_Status`, and enables RLS policies |
| `migration_002.sql` | Merges the previous and new lifecycle columns |
| `migration_003.sql` | Resets `Manufacturer_Lifecycle_Status` to correct previously affected data |
| `migration_004.sql` | Adds the `is_preferred_supplier` Boolean column |
| `migration_005.sql` | Fixes the `parts.id` generation issue using a PostgreSQL sequence and default |
| `migration_006.sql` | Optional historical correction for literal `Not found` values; no longer required for the current workflow |
| `migration_007.sql` | Resets affected founding-year records so URLs previously missing a scheme can be retried |

### Important Database Notes

- The stock unique constraint prevents duplicate supplier offers at the database level.
- Row Level Security (RLS) is enabled on `stock` and `distributer`.
- The agent uses the Supabase service-role key, which bypasses RLS.
- The `parts.id` sequence starts after the highest existing ID to avoid collisions.
- The actual column name `is_preferred_supplier` is lowercase because it was created without quoted identifiers in PostgreSQL.

After migrations that affect stock data, a full synchronization run may be required:

```bash
python main.py --batch --reset-checkpoint
```

---

## Important Operational Notes

Before running the agent in production, consider the following:

1. **Credentials:** Store all API credentials and database keys in environment variables.
2. **Persistent Storage:** Ensure `checkpoint.json` survives application restarts.
3. **API Limits:** Configure batch size and request delays according to your Nexar API subscription.
4. **Database Migrations:** Apply the required migrations before using features that depend on their schema changes.
5. **MPN Source:** Batch processing reads MPNs directly from the Supabase `parts` table, ordered by `id`. It does not depend on a local `parts.txt` file.
6. **Lead Time:** Missing lead-time values are left `NULL` rather than estimated.
7. **Data Integrity:** The system combines application-level validation with database-level unique constraints to reduce duplicate and incorrect records.

---

## Project Goal

NexusFlow Data Agent is designed to provide a reliable foundation for electronics supply-chain data collection and synchronization.

By combining automated API integration, deterministic entity resolution, data validation, distributor enrichment, and controlled database updates, it helps maintain more consistent supplier and inventory information for downstream supply-chain intelligence workflows.