# Plan: Dashboard Microservice Architecture (OpenG2P)

## Goal Description
The Superset pivot has been cancelled. The new architectural directive is a true microservice pattern:
1. `oan_dashboards` will be strictly a React/Next.js frontend.
2. The `farmer-registry-coss-v3` stack will expose a dedicated `farmer-registry-dashboard-api` microservice.
3. This API will leverage the standard OpenG2P architecture (Python/FastAPI) and query the optimized reporting views we generated (`fr_rpt_farmer`, `fr_rpt_land`, etc.).

---

## High-Level Architecture

```mermaid
flowchart LR
    subgraph "oan_dashboards (Frontend Hub)"
        UI["Next.js React UI"]
        Charts["D3/Victory Engine"]
        UI --> Charts
    end

    subgraph "farmer-registry-coss-v3 (Backend Stack)"
        API["dashboard-api\n(Python / FastAPI)"]
        DB[("farmer_registry_db\nPostgreSQL")]
        API -- "Query (SQLAlchemy/asyncpg)" --> DB
    end

    subgraph "Other Registries"
        OtherAPI["...-dashboard-api"]
    end

    UI -- "HTTP GET /api/v1/charts" --> API
    UI -. "HTTP GET" .-> OtherAPI
```

---

## Proposed Changes

### Component 1: `farmer-registry-coss-v3` (The Backend)
We will create a brand new FastAPI microservice dedicated to answering chart aggregation queries. By querying the materialized `fr_rpt_*` views, the API will be lightning-fast.

#### [NEW] `docker/dashboard-api/Dockerfile`
A standard Python container running Uvicorn + FastAPI.
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### [NEW] `docker/dashboard-api/main.py`
A FastAPI application that exposes endpoints for the frontend charts. We will port the SQL queries from `oan_dashboards` but point them at the materialized `fr_rpt_farmer` and `fr_rpt_crop` views instead of doing dynamic JSON unpacking.
```python
from fastapi import FastAPI
import asyncpg

app = FastAPI()

@app.get("/api/v1/charts/{chart_id}")
async def get_chart_data(chart_id: str, region: str = None):
    # Execute SQL against fr_rpt_farmer / fr_rpt_land
    pass
```

#### [MODIFY] `docker-compose.yml`
We will register the new microservice so it spins up alongside the registry APIs.
```yaml
  farmer-registry-dashboard-api:
    build:
      context: docker/dashboard-api
    container_name: farmer-registry-dashboard-api
    environment:
      - DATABASE_URL=postgresql://postgres:postgres@postgres:5432/farmer_registry_db
    ports:
      - "8005:8000"
    depends_on:
      - postgres
```

---

### Component 2: `oan_dashboards` (The Frontend)
We will strip out the Elysia SQL backend. The Next.js frontend will become a dumb UI layer that merely fetches JSON payloads from the external microservices.

#### [DELETE] `server/elysia-app.ts` and `lib/chart-queries.ts`
We no longer need the internal SQL engine or the database configuration.

#### [MODIFY] `lib/api-client.ts`
We will redirect the frontend data fetching hooks to point to the new external APIs based on the dashboard type.
```typescript
const DASHBOARD_API_ROUTING = {
  "farmer": "http://localhost:8005/api/v1/charts",
  "catalog": "http://localhost:8006/api/v1/charts",
  // etc...
}
```

## User Review Required
> [!IMPORTANT]
> This represents a massive decoupling. 
> 1. We will use **Python / FastAPI** for the new `dashboard-api` to match the OpenG2P backend ecosystem.
> 2. We will utilize the `fr_rpt_` materialized views we just generated to make the charts incredibly fast.
> 
> Do you approve this architecture? If so, I will begin scaffolding the FastAPI microservice inside `farmer-registry-coss-v3`!
