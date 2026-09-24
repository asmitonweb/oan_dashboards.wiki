# Architecture: Data Flow from Farmer Registry to Dashboard

This document explains the end-to-end data flow that allows the `oan_dashboards` prototype to seamlessly render live data directly from the Gen2 `farmer-registry-coss-v3` backend.

## System Architecture Diagram

```mermaid
flowchart TD
    subgraph Gen2 Docker Stack
        DB[(Farmer Registry DB\n'farmer_registry_db')]
    end

    subgraph oan_dashboards (Next.js)
        subgraph Backend (Elysia API)
            Router[Elysia Router\n'/api/charts/:chartId']
            Builder[Query Builder\n'prepareChartSql']
            QueryMap[SQL Queries\n'lib/chart-queries.ts']
            
            PoolA[Default Pool\n'ati_fp_dashboard']
            PoolB[Farmer Pool\n'farmer_registry_db']
        end
        
        subgraph Frontend (React)
            UI[Dashboard UI\nCharts & KPIs]
            Filters[Filter Sidebar\nDropdowns]
        end
    end

    %% Data Flow
    Filters -- "Selected Regions/Zones" --> UI
    UI -- "GET /api/charts/farmersByZone" --> Router
    Router -- "Lookup Query String" --> QueryMap
    Router -- "Inject Filters" --> Builder
    
    Builder -- "If query contains\ng2p_register_farmers" --> PoolB
    Builder -- "Otherwise (Catalogs/A2C)" --> PoolA
    
    PoolB -- "SELECT ... FROM\ng2p_register_farmers" --> DB
    DB -- "Raw Rows (JSON)" --> PoolB
    PoolB --> Router
    Router -- "200 OK + JSON" --> UI
```

## Step-by-Step Data Flow

### 1. Database Storage (The Source of Truth)
The farmer data lives inside the Gen2 `farmer-registry-coss-v3` Docker stack. Specifically, it resides in a PostgreSQL container (`farmer-registry-postgres` on port `5432`). 
Inside this instance, there is a database called `farmer_registry_db` containing the core `g2p_register_farmers` table. All farmer attributes (gender, age, land size) and geographic locations (stored as a JSON blob named `geo_code_hierarchy_json`) are fetched directly from here.

### 2. Connection Management (`lib/config.ts` & `lib/database.ts`)
When `oan_dashboards` starts up, it reads the `.env` file. It establishes **two separate connection pools** using the `pg` library:
* `pool`: Connects to the local mock database (`ati_fp_dashboard`) using `DATABASE_URL`. This is used for Catalogs, A2C, and DevOps mock data.
* `farmerPool`: Connects directly to the Gen2 database (`farmer_registry_db`) using `FARMER_DATABASE_URL`.

### 3. SQL Query Definitions (`lib/chart-queries.ts`)
For the backend to know what data to fetch, we defined raw SQL strings in `CHART_QUERIES`. For the Registries dashboard, we created a specialized Common Table Expression (CTE) named `GEN2_SCOPE`:
```sql
WITH rp AS (
  SELECT
    f.internal_record_id,
    (SELECT elem->>'level_value_id' FROM jsonb_array_elements(f.geo_code_hierarchy_json->'hierarchy') elem WHERE elem->>'level_mnemonic' = 'region' LIMIT 1) AS region,
    f.gender,
    'Mixed Farming' AS farming_type
  FROM g2p_register_farmers f
)
```
This query flattens the complex Gen2 schema into a simple, tabular format (`rp`) that perfectly mimics the old Odoo structure the dashboard UI expects.

### 4. Elysia API Interception & Routing (`server/elysia-app.ts`)
When you load the dashboard in your browser, the Next.js frontend makes an HTTP request to the internal Elysia backend (e.g., `GET /api/charts/farmerKpis?region=ET04`).

1. **Query Lookup**: Elysia grabs the SQL string from `CHART_QUERIES`.
2. **Filter Injection**: Elysia parses the URL parameters (like `region=ET04`) and dynamically replaces the `--- DYNAMIC_FILTERS ---` placeholder in the SQL string with standard PostgreSQL `WHERE` clauses (e.g., `AND rp.region = 'ET04'`).
3. **Dynamic Database Routing**: This is the crucial integration piece. Elysia inspects the SQL string. 
   - If the string contains the text `g2p_register_farmers`, Elysia intelligently routes the query to `farmerPool`.
   - If it doesn't (like the Crop charts), it routes it to the local `pool`.

### 5. Execution and Rendering
The executed query returns the aggregated data. Elysia packages it into a standard JSON response (`{ success: true, data: [...] }`) and sends it back to the React frontend. The frontend charting libraries (like Recharts or D3) consume this JSON and paint the visual graphs you see on the screen.
