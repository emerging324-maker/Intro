# Module 1 – Data Source Configuration: Code Explanation

**Project:** Elpis FleetIQ (`C:\Elpis-FleetIQ`)
**Scope:** Module 1 only — Data Source Configuration
**Method:** Read-only inspection of the current repository. No code was modified to produce this document.

> **Rule used throughout:** anything not visible in the current code is marked
> **"Not determinable from the current code."** Nothing here is inferred from
> intent, wireframes or conversation.

---

## STEP 1 — Codebase inventory

### A. Backend — Module 1 files

| File | Size |
|---|---|
| `backend/app/main.py` | 3,864 B |
| `backend/app/core/config.py` | 4,085 B |
| `backend/app/core/database.py` | 2,983 B |
| `backend/app/core/security.py` | 3,598 B |
| `backend/app/database.py` | 572 B |
| `backend/app/models/data_source.py` | 3,564 B |
| `backend/app/models/__init__.py` | 484 B |
| `backend/app/schemas/data_source.py` | 17,495 B |
| `backend/app/services/data_source_service.py` | 24,624 B |
| `backend/app/services/data_source_config_service.py` | 6,335 B |
| `backend/app/api/routes/data_sources.py` | 20,710 B |
| `backend/app/api/routes/health.py` | 3,492 B |

Plus six empty package markers (all 0 bytes): `app/__init__.py`, `app/api/__init__.py`,
`app/api/routes/__init__.py`, `app/core/__init__.py`, `app/schemas/__init__.py`,
`app/services/__init__.py`.

That accounts for all 18 Python files under `backend/app`: 12 non-empty modules
plus these six markers. (`app/models/__init__.py` is **not** in this list — it is
484 bytes and contains a real import.)

---

#### `backend/app/main.py`
- **Purpose:** FastAPI application object; wires routers; runs start-up bootstrap.
- **Why it exists:** single entry point (`uvicorn app.main:app`).
- **Main functions:** `lifespan()` (async context manager), module-level `app = FastAPI(...)`, `OPENAPI_TAGS`.
- **What calls it:** uvicorn; `tests/*` via `from app.main import app`.
- **What it calls:** `init_app_database()`, `settings`, three routers.
- **Dependencies:** FastAPI, `app.core.config`, `app.core.database`, `app.api.routes.*`.
- **Database interaction:** indirectly — `lifespan` calls `init_app_database()`, which creates missing tables in the application database.
- **Module 1 relevance:** essential.

#### `backend/app/core/config.py`
- **Purpose:** all environment-driven settings.
- **Why it exists:** keeps credentials and hostnames out of source code.
- **Main class:** `Settings(BaseSettings)`; module-level `settings = Settings()`.
- **Fields (verified):** `db_host`, `db_port`, `db_user`, `db_password` (`SecretStr`), `db_name`, `app_db_name`, `app_secret_key` (`SecretStr`), `app_name`, `app_version`.
- **Properties:** `_url_for()`, `database_url`, `app_database_url`, `safe_database_description`, `safe_app_database_description`.
- **What calls it:** `core/database.py`, `core/security.py`, routes, `main.py`, tests.
- **Database interaction:** builds URLs only; opens no connection.
- **Module 1 relevance:** essential.

#### `backend/app/core/database.py`
- **Purpose:** creates the two SQLAlchemy engines and the declarative base.
- **Main objects:** `engine`, `SessionLocal`, `get_db()`, `app_engine`, `AppSessionLocal`, `Base`, `get_app_db()`, `init_app_database()`.
- **What calls it:** `main.py`, routes (`get_app_db`, `get_db`), `models/data_source.py` (`Base`), tests.
- **Database interaction:** yes — both engines live here.
- **Module 1 relevance:** essential.

#### `backend/app/core/security.py`
- **Purpose:** encrypt and decrypt stored data-source passwords.
- **Main items:** `CredentialError`, `_cipher()` (`@lru_cache`), `encrypt_secret()`, `decrypt_secret()`.
- **What calls it:** `services/data_source_config_service.py` imports `encrypt_secret`; `tests/test_data_source_crud.py` imports `decrypt_secret`.
- **Database interaction:** none.
- **Module 1 relevance:** essential.

#### `backend/app/database.py`
- **Purpose:** backwards-compatibility shim re-exporting `settings`, `engine`, `SessionLocal`, `get_db`, `DATABASE_URL` from `app.core.*`.
- **Why it exists:** earlier code imported `app.database`; the shim keeps those imports working after the move to `app/core/`.
- **Module 1 relevance:** supporting only. No new code should import it.

#### `backend/app/models/data_source.py`
- **Purpose:** the single ORM model, `DataSourceConfig`, mapping table `data_sources`.
- **Main items:** `SOURCE_TYPE_CODES` tuple, `class DataSourceConfig(Base)`, `__repr__` (deliberately omits the ciphertext).
- **What calls it:** `services/data_source_config_service.py`, `models/__init__.py`, tests.
- **Database interaction:** defines the only table FleetIQ owns.
- **Module 1 relevance:** essential.

#### `backend/app/models/__init__.py`
- **Purpose:** imports `DataSourceConfig` so that importing `app.models` registers it on `Base.metadata`, which is what makes `init_app_database()` able to create it.

#### `backend/app/schemas/data_source.py`
- **Purpose:** every Pydantic request/response model plus shared validation helpers.
- **Main items (verified):** `IDENTIFIER_PATTERN`, `FORBIDDEN_SCHEMAS`, `validate_identifier()`, `SourceTypeCode`, `SourceTypeInfo`, `SourceTypeListResponse`, `ConnectionErrorCode`, `DatabaseConnection`, `ServerInfo`, `TestConnectionResponse`, `ObjectType`, `DiscoverRequest`, `DiscoveredObject`, `DiscoverResponse`, `MAX_PREVIEW_ROWS`, `PreviewRequest`, `ColumnInfo`, `PreviewResponse`, `QualitySummaryRequest`, `ColumnQuality`, `QualitySummaryResponse`, `TableInfo`, `TableListResponse`, `ErrorDetail`, `ErrorResponse`, `DatabaseHealth`, `HealthResponse`, `DataSourceCreate`, `DataSourceUpdate`, `DataSourceStatusUpdate`, `DataSourceResponse`, `DataSourceListResponse`.
- **Database interaction:** none.
- **Module 1 relevance:** essential — this is the API contract.

#### `backend/app/services/data_source_service.py`
- **Purpose:** all work performed against a **user-supplied** data source.
- **Constants:** `CONNECT_TIMEOUT_SECONDS = 5`, `STATEMENT_TIMEOUT_MS = 15_000`, `EXACT_COUNT_THRESHOLD = 1_000_000`, `FULL_SCAN_THRESHOLD = 250_000`, `SAMPLE_SIZE = 50_000`, `MAX_PROFILED_COLUMNS = 100`, `NUMERIC_TYPES`, `_RELKIND_TO_OBJECT_TYPE`, `_COUNTABLE_RELKINDS`.
- **Main functions:** `DataSourceError`, `_build_url()`, `_connect_args()`, `open_connection()`, `_classify()`, `_quote()`, `_to_jsonable()`, `_require_schema()`, `_resolve_object()`, `_get_columns()`, `_count_rows()`, **`test_connection()`**, **`discover_objects()`**, **`preview_object()`**, **`quality_summary()`**, `_count_duplicates()`.
- **SQL constants:** `_RESOLVE_OBJECT_SQL`, `_SCHEMA_EXISTS_SQL`, `_COLUMNS_SQL`, `_DISCOVER_SQL`.
- **Database interaction:** opens a short-lived engine per call to the **target** database; disposes it in a `finally` block.
- **Module 1 relevance:** essential.
- **Note:** imports nothing from FastAPI. It raises `DataSourceError`; the router converts it to HTTP.

#### `backend/app/services/data_source_config_service.py`
- **Purpose:** CRUD over saved configurations in the application database.
- **Main functions:** `DataSourceConfigError`, `_name_taken()`, `_duplicate_error()`, `create_data_source()`, `list_data_sources()`, `get_data_source()`, `update_data_source()`, `set_data_source_enabled()`, `delete_data_source()`.
- **Database interaction:** reads/writes `data_sources` through a `Session` passed in by the router.
- **Module 1 relevance:** essential.

#### `backend/app/api/routes/data_sources.py`
- **Purpose:** every Module 1 HTTP endpoint except health.
- **Routers:** `router = APIRouter(prefix="/api/v1/data-sources")` and `legacy_router = APIRouter(prefix="/api/v1/datasources")`.
- **Helpers:** `COMMON_ERRORS`, `ERROR_STATUS`, `_as_http_error()`, `_require_supported()`, `CONFIG_ERROR_STATUS`, `_as_config_http_error()`, `_SOURCE_TYPES`.
- **Endpoint functions:** `list_source_types`, `test_connection`, `discover`, `preview`, `quality_summary`, `list_configured_datasource_tables`, `create_data_source`, `list_data_sources`, `get_data_source`, `update_data_source`, `set_data_source_status`, `delete_data_source`.

#### `backend/app/api/routes/health.py`
- **Purpose:** liveness of the API and of **both** databases.
- **Main functions:** `_probe(engine, target, role)`, `health_check(response)`.
- **Router:** `APIRouter(prefix="/api/v1", tags=["Health"])`.

---

### B. Frontend — Module 1 files

| File | Size |
|---|---|
| `frontend/src/main.tsx` | 343 B |
| `frontend/src/App.tsx` | 1,417 B |
| `frontend/src/api/client.ts` | 5,554 B |
| `frontend/src/types/api.ts` | 5,235 B |
| `frontend/src/types/form.ts` | 1,053 B |
| `frontend/src/components/AppShell.tsx` | 7,434 B |
| `frontend/src/components/ui.tsx` | 9,725 B |
| `frontend/src/pages/DataSourcesPage.tsx` | 20,200 B |
| `frontend/src/components/datasources/SourceTypeSelector.tsx` | 2,906 B |
| `frontend/src/components/datasources/SourceConfigForm.tsx` | 6,492 B |
| `frontend/src/components/datasources/SelectDataTables.tsx` | 8,461 B |
| `frontend/src/components/datasources/PreviewAndQuality.tsx` | 9,534 B |
| `frontend/src/components/datasources/ConfiguredSources.tsx` | 5,089 B |
| `frontend/src/components/datasources/ActivityLogPanel.tsx` | 3,088 B |
| `frontend/src/index.css` | 1,135 B |
| `frontend/src/vite-env.d.ts` | 38 B |

### C. Database — Module 1 files

| File | Belongs to | Purpose |
|---|---|---|
| `database/01_create_mock_schema.sql` | `fleetiq_mock` | Creates the 11 **source** tables. Not FleetIQ's own storage. |
| `database/02_seed_mock_data.sql` | `fleetiq_mock` | Seeds fleet data into those tables. |
| `database/03_create_app_schema.sql` | `fleetiq_app` | Creates `data_sources`, the only table FleetIQ owns. Mirrors `app/models/data_source.py`. |

Files 01 and 02 are **Module 1 relevant only as the thing being connected to**. File 03 is Module 1's own storage.

### D. Shared/infrastructure used by Module 1

| File | Role |
|---|---|
| `backend/.env` | Real values for the 7 settings keys: `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `APP_DB_NAME`, `APP_SECRET_KEY`. |
| `backend/.env.example` | Template with empty secrets. |
| `backend/scripts/init_app_db.py` | Standalone CLI to create application tables; refuses to run if `APP_DB_NAME == DB_NAME`. |
| `frontend/vite.config.ts` | React + Tailwind plugins; **dev proxy** `/api` → `http://127.0.0.1:8000`. |
| `frontend/index.html`, `package.json`, `tsconfig*.json` | Build configuration. |
| `frontend/src/assets/company-logo.png`, `frontend/public/company-logo.png` | Company logo asset. |

### E. Testing/verification files

| File | Covers |
|---|---|
| `backend/conftest.py` | 106 bytes; exists so pytest puts `backend/` on `sys.path`. |
| `backend/tests/test_health.py` | Health endpoint. |
| `backend/tests/test_source_types.py` | Source-types endpoint. |
| `backend/tests/test_validation.py` | Validation and error handling. |
| `backend/tests/test_data_sources_integration.py` | Test/discover/preview/quality against the local source database. |
| `backend/tests/test_data_source_crud.py` | Saved-configuration CRUD and encryption round-trip. |
| `backend/tests/test_tables_endpoint.py` | The legacy `/api/v1/datasources/{name}/tables` endpoint. |
| `frontend/scripts/screenshot.mjs` | Headless screenshot + console-error capture. Verification tooling, not application code. |

### F. Files that are NOT part of Module 1

- `frontend/module1-full.png` — a screenshot artifact.
- `frontend/README.md`, `frontend/.oxlintrc.json`, `frontend/.gitignore` — scaffold leftovers.
- `Docs/*` — reference material (wireframes, KPI PDF, EREMOS export script). **Not code.**
- `backend/app/database.py` — present but superseded; a compatibility shim only.

---

## STEP 2 — Backend explanation

### Application startup

1. uvicorn imports `app.main`, which builds `settings` (reading `.env` via an **absolute** path derived from `Path(__file__).resolve().parents[2]`).
2. Importing `app.core.database` creates **both** engines immediately.
3. `FastAPI(... lifespan=lifespan ...)` is constructed.
4. On start-up, `lifespan()`:
   - raises `RuntimeError` if `settings.app_db_name == settings.db_name` (refusing to put FleetIQ's tables inside the source database);
   - calls `init_app_database()`, which imports `app.models` and runs `Base.metadata.create_all(bind=app_engine)`;
   - logs the **safe** descriptions (`user@host:port/db`, never a password).
5. Three routers are registered: `health_router`, `data_sources_router`, `legacy_router`.

### SQLAlchemy setup — two engines

```python
engine      = create_engine(settings.database_url,     pool_pre_ping=True, future=True)   # source
app_engine  = create_engine(settings.app_database_url, pool_pre_ping=True, future=True)   # application
```

A **third** kind of connection exists and is not an engine at module level: connections to a user-supplied source are built per request inside `data_source_service.open_connection()` and disposed afterwards.

### Error handling

Two error types, each mapped in the router:

| Service exception | Raised by | Mapped by | Status codes used |
|---|---|---|---|
| `DataSourceError(code, message)` | `data_source_service` | `_as_http_error()` via `ERROR_STATUS` | 400, 404, 422, 502, 503, 504 |
| `DataSourceConfigError(code, message)` | `data_source_config_service` | `_as_config_http_error()` via `CONFIG_ERROR_STATUS` | 404, 409, 422 |

Both produce a body of the shape `{"detail": {"error_code": ..., "message": ...}}`.

`_classify()` in `data_source_service.py` converts driver exceptions into typed codes, first by PostgreSQL SQLSTATE (`28P01`, `28000`, `3D000`, `3F000`, `42P01`, `42501`, `57014`) and otherwise by inspecting the lower-cased message text. **The raw driver message is never returned to the caller.**

---

## STEP 3 — API endpoints (as actually implemented)

12 endpoints exist. **11 match the list in the request; one extra endpoint exists that was not listed.**

### 1. `GET /api/v1/health`
- **Purpose:** API liveness + both databases.
- **Request body:** none.
- **Response:** `HealthResponse` — `status`, `service`, `version`, `timestamp`, `database`, `application_database`.
- **Validation:** none.
- **Service:** none; calls `_probe()` twice, directly on `engine` and `app_engine`.
- **Database touched:** both — `SELECT current_setting('server_version')`.
- **Modifies data:** no.
- **Error cases:** on `SQLAlchemyError` the probe returns `connected: false` and the handler sets **503**. The driver message is not included.

### 2. `GET /api/v1/data-sources/types`
- **Purpose:** the five selectable source types.
- **Request body:** none.
- **Response:** `SourceTypeListResponse` — `total`, `available_count`, `types[]`.
- **Service:** none. Returns the module-level constant `_SOURCE_TYPES`.
- **Database touched:** **none.**
- **Modifies data:** no.
- **Note:** only `EREMOS_DATABASE` has `is_available: true`; the other four carry `availability_note` and an empty `capabilities` list.

### 3. `POST /api/v1/data-sources/test-connection`
- **Request body:** `DatabaseConnection` (flat, not nested) — `source_name`, `source_type`, `host`, `port`, `database`, `schema`, `username`, `password`.
- **Response:** `TestConnectionResponse` — `success`, `message`, `elapsed_ms`, `tested_at`, `error_code`, `server`.
- **Validation:** Pydantic; then `_require_supported()`.
- **Service:** `data_source_service.test_connection()`.
- **Database touched:** the **user-supplied** target, one short-lived read-only connection.
- **Modifies data:** no.
- **Error cases:** a failed connection returns **HTTP 200** with `success: false` and a typed `error_code` — the *test* completed; its *result* was failure. An unsupported source type returns **400**.

### 4. `POST /api/v1/data-sources/discover`
- **Request body:** `DiscoverRequest` — `{ connection, include_views }` (**nested**).
- **Response:** `DiscoverResponse` — `source_name`, `schema_name`, `object_count`, `objects[]`, `elapsed_ms`.
- **Service:** `data_source_service.discover_objects()`.
- **Database touched:** user-supplied target (`pg_class`/`pg_namespace`, plus `COUNT(*)` per countable object).
- **Modifies data:** no.
- **Error cases:** 404 `SCHEMA_NOT_FOUND`; 502/503 for auth/unreachable; 400 unsupported type.

### 5. `POST /api/v1/data-sources/preview`
- **Request body:** `PreviewRequest` — `{ connection, object_name, limit }`; `limit` is `ge=1, le=MAX_PREVIEW_ROWS` where `MAX_PREVIEW_ROWS = 20`.
- **Response:** `PreviewResponse` — `columns[]`, `rows[]`, `row_count_returned`, `limit_applied`, `elapsed_ms`.
- **Service:** `data_source_service.preview_object()`.
- **Modifies data:** no. **No raw SQL is accepted** — only an object name, which is validated and then resolved against the catalogue.
- **Error cases:** 404 `OBJECT_NOT_FOUND`; 422 for a non-identifier name or a limit above 20.

### 6. `POST /api/v1/data-sources/quality-summary`
- **Request body:** `QualitySummaryRequest` — `{ connection, object_name, duplicate_check_columns? }`.
- **Response:** `QualitySummaryResponse` — `total_rows`, `total_rows_is_estimate`, `column_count`, `analysed_rows`, `sampled`, `sampling_note`, `duplicate_row_count`, `duplicate_check_columns`, `duplicate_note`, `columns[]`, `computed_at`, `elapsed_ms`.
- **Service:** `data_source_service.quality_summary()`.
- **Modifies data:** no.
- **Error cases:** 422 `INVALID_INPUT` if a named duplicate column does not exist on the object.

### 7. `POST /api/v1/data-sources`
- **Request body:** `DataSourceCreate` — connection fields plus `enabled` and `description`.
- **Response:** `DataSourceResponse` (**201**). Contains **no password field of any kind**; it carries `has_password: bool`.
- **Service:** `data_source_config_service.create_data_source()`.
- **Database touched:** **`fleetiq_app.data_sources`** — INSERT.
- **Modifies data:** **yes** — and only in the application database.
- **Error cases:** **409** `DUPLICATE_NAME` (case-insensitive, checked in Python *and* caught again from `IntegrityError`); 422 invalid fields.

### 8. `GET /api/v1/data-sources`
- **Query parameter:** `enabled: bool | None`.
- **Response:** `DataSourceListResponse` — `total`, `sources[]`.
- **Service:** `list_data_sources()`; ordered by `DataSourceConfig.id`.
- **Modifies data:** no.

### 9. `GET /api/v1/data-sources/{source_id}`
- **Response:** `DataSourceResponse`. **Error:** 404 `NOT_FOUND`.

### 10. `PUT /api/v1/data-sources/{source_id}`
- **Request body:** `DataSourceUpdate` — every field optional.
- **Service:** `update_data_source()`, which uses `payload.model_dump(exclude_unset=True)` and explicitly `pop`s `"password"` so a raw password is never assigned to a column.
- **Password rule:** re-encrypted **only** `if payload.password is not None`.
- **Errors:** 404 `NOT_FOUND`, 409 `DUPLICATE_NAME`.

### 11. `PATCH /api/v1/data-sources/{source_id}/status`
- **Request body:** `DataSourceStatusUpdate` — `{ enabled: bool }`, `extra="forbid"`.
- **Service:** `set_data_source_enabled()`. Touches only the `enabled` column.
- **Errors:** 404; 422 if `enabled` is missing.

### 12. `DELETE /api/v1/data-sources/{source_id}`
- **Response:** **204**, no body.
- **Service:** `delete_data_source()` — deletes the row from `fleetiq_app` only.
- **Errors:** 404.

### 13. EXTRA endpoint — not in the requested list but present in the code

**`GET /api/v1/datasources/{datasource_name}/tables`** (note: `datasources`, no hyphen; `legacy_router`).

- **Purpose:** convenience listing of tables in the database configured in `.env`, requiring no credentials in the request.
- **Behaviour:** 404 unless `datasource_name == settings.db_name`; otherwise builds a `DatabaseConnection` from `settings` and calls `discover_objects(..., include_views=False)`.
- **Response:** `TableListResponse`.
- **Note:** its `detail` on 404 is a **plain string**, unlike the typed-dict errors elsewhere.
- It also declares `db: Session = Depends(get_db)` — a source-database session — which the body does not use.

---

## STEP 4 — Frontend explanation

### Actual component hierarchy (verified)

```
main.tsx
  └── App                       (src/App.tsx, default export)
        └── AppShell            (src/components/AppShell.tsx)
              ├── HealthIndicator      (local to AppShell, not exported)
              ├── NAV_GROUPS           (exported constant)
              └── children:
                    ├── DataSourcesPage        when activeKey === 'data-sources'
                    │     ├── SourceTypeSelector
                    │     ├── SourceConfigForm
                    │     ├── SelectDataTables
                    │     ├── PreviewAndQuality
                    │     ├── ConfiguredSources
                    │     └── ActivityLogPanel
                    └── ModulePlaceholder      for every other nav key
```

`ui.tsx` provides shared primitives used by all of the above: `cn`, `Card`, `Spinner`, `Alert`, `Badge`, `EmptyState`, `StatTile`, `Button`, `Field`, `TextInput`, `PasswordInput`, `TextArea`, `Checkbox`, and the `Tone` type.

### `src/pages/DataSourcesPage.tsx` — the orchestrator

**State (all `useState`), verified from the file:**

| Group | State |
|---|---|
| Source types | `types`, `typesLoading`, `typesError` |
| Form | `form` (`ConnectionFormState`), `editingId` |
| Test | `testing`, `testResult`, `testError`, `testedFingerprint` |
| Discover | `objects`, `discovering`, `discoverError`, `selectedObjects`, `activeObject` |
| Preview | `preview`, `previewLoading`, `previewError`, `previewLimit` |
| Quality | `quality`, `qualityLoading`, `qualityError` |
| Saved list | `saved`, `savedLoading`, `savedError`, `busyId` |
| Save | `saving`, `saveError`, `saveNotice` |
| Validation display | `touched` (`Set<string>`), `attemptedSave` |
| Activity | `activity`, plus `activityId` (`useRef`) |

**Derived values (`useMemo`):** `selectedType`, `errors`, `visibleErrors`.
**Plain derived consts:** `connectionReady`, `currentFingerprint`, `testIsCurrent`, `connectionVerified`, `typeUnavailable`, `testDisabledReason`, `discoverDisabledReason`, `saveDisabledReason`.
**`useCallback`:** `log`, `loadSaved`, `buildConnection`, `runPreview`.
**`useEffect`:** one, on mount — loads source types and the saved list.

**Handlers:** `onChange`, `handleSelectType`, `handleTest`, `handleDiscover`, `handlePreviewObject`, `handleLimitChange`, `handleQuality`, `handleSave`, `handleEdit`, `handleCancelEdit`, `handleToggleEnabled`, `handleDelete`.

### React concepts actually used

- **`useState`** — all state above.
- **`useEffect`** — one mount effect.
- **`useMemo`** — `selectedType`, `errors`, `visibleErrors`.
- **`useCallback`** — `log`, `loadSaved`, `buildConnection`, `runPreview`.
- **`useRef`** — `activityId`, a counter that must not trigger re-render.
- **`useId`** — inside `ui.tsx` (`Field`, `Checkbox`) for label/input association.
- **Controlled form state** — `form` plus `onChange(patch)`.
- **Touched state** — `touched` + `attemptedSave` gate which errors are displayed.
- **Conditional rendering** — loading / error / empty / populated in every panel.
- **Edit vs save mode** — `editingId === null` decides create vs update.
- **Enable/disable and delete** — `handleToggleEnabled`, `handleDelete` (with `window.confirm`).

**Not used anywhere in the current code:** React Router, Redux, Context, TanStack Query, `useReducer`. Navigation is a single `useState` in `App.tsx`.

---

## STEP 5 — Frontend → backend flows

### 1. Test Connection
```
Button "Test Connection" (SourceConfigForm, onTest)
  → DataSourcesPage.handleTest()            guard: testDisabledReason
  → buildConnection()                       form → ConnectionPayload (port → Number)
  → client.testConnection(connection)
  → POST /api/v1/data-sources/test-connection   (Vite proxy → :8000)
  → FastAPI validates body as DatabaseConnection
  → routes.test_connection() → _require_supported()
  → service.test_connection()
  → open_connection(): create_engine + connect_timeout=5,
      options "-c statement_timeout=15000 -c default_transaction_read_only=on"
  → SELECT current_setting('server_version'), current_database(),
           current_user, EXISTS(information_schema.schemata …)
  → engine.dispose()
  → TestConnectionResponse (HTTP 200 even on failure)
  → setTestResult(), setTestedFingerprint(currentFingerprint), log(...)
```

### 2. Discover
```
"Discover" (SelectDataTables) → handleDiscover()   guard: discoverDisabledReason
  → client.discoverObjects(connection, true)
  → POST /discover  → service.discover_objects()
  → _require_schema() then _DISCOVER_SQL over pg_class/pg_namespace
  → per object _count_rows(): estimate first; exact COUNT(*) under 1,000,000;
    views return null
  → setObjects(result.objects)
```

### 3. Preview
```
"Preview" on a row → handlePreviewObject(name)
  → setActiveObject, clear quality → runPreview(name, previewLimit)
  → POST /preview → service.preview_object()
  → _resolve_object() (catalogue lookup) → _get_columns()
  → SELECT * FROM "schema"."object" LIMIT :row_limit   (identifiers quoted, limit bound)
  → rows passed through _to_jsonable()
  → setPreview(result)
```
Changing the row-count selector calls `handleLimitChange`, which re-runs the preview for the same object.

### 4. Quality Summary
```
"Run Quality Check" → handleQuality()    guard: activeObject must be set
  → POST /quality-summary → service.quality_summary()
  → _resolve_object, _get_columns, _count_rows
  → full scan if total_rows ≤ 250,000, else a LIMIT 50,000 sub-select (sampled=true)
  → one aggregate query: count(*), count(col) per column, min/max for NUMERIC_TYPES
  → _count_duplicates(): GROUP BY the chosen columns; skipped when sampled
  → setQuality(result)
```

### 5. Save Source
```
Form submit → handleSave()
  → setAttemptedSave(true)   ← makes all outstanding errors visible
  → guard saveDisabledReason
  → editingId === null ?
        createSavedSource(...)  → POST /api/v1/data-sources        → 201
      : updateSavedSource(id, …) → PUT /api/v1/data-sources/{id}
  → service create/update → encrypt_secret(password) → INSERT/UPDATE in fleetiq_app
  → on success: clear password, reset touched/attemptedSave,
    clear testResult + testedFingerprint, reload saved list
```

### 6. Edit Source
```
"Edit" in ConfiguredSources → handleEdit(source)
  → setEditingId(source.id); form fields hydrated from the row,
    password: '' (stored passwords are never sent to the browser)
  → clears testResult, testedFingerprint, objects, activeObject, preview, quality
```

### 7. Enable/Disable
```
"Enable"/"Disable" → handleToggleEnabled(source)
  → setBusyId → setSavedSourceEnabled(id, !enabled)
  → PATCH /{id}/status → set_data_source_enabled() → UPDATE enabled
  → loadSaved()
```

### 8. Delete
```
"Delete" → handleDelete(source)
  → window.confirm(...)  ← cancel aborts
  → deleteSavedSource(id) → DELETE /{id} → 204
  → if editingId === source.id then handleCancelEdit()
  → loadSaved()
```

---

## STEP 6 — Database architecture

| Question | Answer |
|---|---|
| Which is the SOURCE database? | **`fleetiq_mock`** (`DB_NAME`) |
| Which belongs to FleetIQ? | **`fleetiq_app`** (`APP_DB_NAME`) |
| Which contains fleet data? | `fleetiq_mock` — 11 tables from `01_create_mock_schema.sql` / `02_seed_mock_data.sql` |
| Which contains saved configuration? | `fleetiq_app` — one table, `data_sources` |
| Which does Test Connection access? | The **user-supplied** target in the request body. Today that happens to be `fleetiq_mock`, but the code uses whatever was typed. |
| Which does Save Configuration modify? | **`fleetiq_app` only.** |

Both databases live on the same PostgreSQL server (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` are shared); only the database **name** differs.

### The `data_sources` table

| Column | Type | Notes |
|---|---|---|
| `id` | Integer | **Primary key**, autoincrement |
| `source_name` | String(100) | NOT NULL |
| `source_type` | String(32) | NOT NULL |
| `host` | String(255) | NOT NULL |
| `port` | Integer | NOT NULL |
| `database` | String(63) | NOT NULL |
| `schema_name` | String(63) | NOT NULL, server default `public` |
| `username` | String(63) | NOT NULL |
| `password_encrypted` | Text | NOT NULL — **Fernet ciphertext** |
| `enabled` | Boolean | NOT NULL, server default `true` |
| `description` | Text | nullable |
| `created_at` | timestamptz | NOT NULL, server default `now()` |
| `updated_at` | timestamptz | NOT NULL, server default `now()`, `onupdate=func.now()` |

**Constraints:** `ck_data_sources_source_type` (must be one of the five codes), `ck_data_sources_port` (1–65535), `ck_data_sources_name_not_blank`, `ck_data_sources_host_not_blank`.
**Index:** `uq_data_sources_source_name_lower` — **unique on `lower(source_name)`**, enforcing case-insensitive uniqueness in the database itself.

### The two paths

```
React ──HTTP──► FastAPI ──app_engine──► fleetiq_app
                                          └── data_sources     (read + write)

React ──HTTP──► FastAPI ──per-request short-lived engine──► user-supplied target
                          (host/port/db/user/password from the request body)
                                          └── source tables    (read only)
```

---

## STEP 7 — Password / security flow

1. **Where it enters:** typed into `PasswordInput` in `SourceConfigForm`; held in React state as `form.password`. Sent in the JSON body of test/discover/preview/quality and of create/update.
2. **Is it stored?** Only for **saved** configurations, and only as ciphertext in `data_sources.password_encrypted`. Test/discover/preview/quality store nothing.
3. **How encrypted:** `encrypt_secret()` in `core/security.py` uses **Fernet** from the `cryptography` package (AES-128-CBC with an HMAC-SHA256 signature — authenticated, so tampered ciphertext is rejected).
4. **Key source:** `settings.app_secret_key` (`SecretStr`), from `APP_SECRET_KEY` in `.env`. The key is **not** stored in the database.
5. **Returned by APIs?** **No.** `DataSourceResponse` has no password field; it exposes `has_password: bool` only.
6. **In frontend state?** Yes, transiently, while the user is typing (`form.password`). It is cleared after a successful save. `SavedDataSource` in `types/api.ts` has no password field.
7. **During Edit:** `handleEdit` sets `password: ''`. The backend never sends the stored password, so the form cannot pre-fill it.
8. **During Test Connection:** used for one short-lived connection, then discarded. Not persisted.
9. **During Save:** create always encrypts. Update re-encrypts **only if** `payload.password is not None`; `update_data_source()` also `pop`s `"password"` from the dumped dict so it can never be assigned to a column directly.
10. **Known limitations, visible in the code:**
    - The key sits in `.env` on the same machine as the database. That is better than plaintext; it is not a secrets manager.
    - Changing `APP_SECRET_KEY` makes existing stored passwords undecryptable — **there is no re-encryption routine in the code**.
    - Anyone who can run the application can decrypt stored passwords; this is inherent to needing them back.
    - `test-connection` will connect to **any** host and port supplied. There is **no host allowlist and no authentication on the API itself** in the current code.
    - `DataSourceConfig.__repr__` deliberately omits the ciphertext, so it cannot leak through a log line.
    - `decrypt_secret()` exists in `security.py` but **no application read path calls it**; it is exercised by `tests/test_data_source_crud.py`.

---

## STEP 8 — Validation

### Frontend (`DataSourcesPage.tsx`)
`errors` is computed by `useMemo`: `source_name`, `host`, `database`, `username` required; `port` must be an integer 1–65535; `schema` must match `IDENTIFIER = /^[A-Za-z_][A-Za-z0-9_$]{0,62}$/`; `password` required **only when `editingId === null`**.

### Backend / Pydantic (`schemas/data_source.py`)
`DatabaseConnection`: `source_name` 1–100 chars; `host` 1–255; `port` `ge=1, le=65535`; `database` 1–63; `db_schema` aliased to the JSON key **`schema`**; `username` 1–63; `password` as `SecretStr`; `model_config = ConfigDict(populate_by_name=True, extra="forbid")`. Field validators reject blank strings and run `validate_identifier()`; `FORBIDDEN_SCHEMAS` rejects `pg_catalog`, `information_schema`, `pg_toast`. `PreviewRequest.limit` is capped at `MAX_PREVIEW_ROWS = 20`.

### Database
The four CHECK constraints and the unique `lower(source_name)` index listed in STEP 6 — enforced even if a write bypassed the API.

### Workflow validation
Computed gating strings, each rendered as a disabled reason:
- `testDisabledReason` — type unavailable / incomplete fields / no password.
- `discoverDisabledReason` — type unavailable / `!connectionVerified`.
- `saveDisabledReason` — outstanding errors / type unavailable.

### "Tested connection becomes invalid when connection fields change" — yes, present

`fingerprintOf(form)` joins `source_type`, `host`, `port`, `database`, `schema`, `username`, `password` with `'|'`. On a successful test, `testedFingerprint` is set to that value. `testIsCurrent = testedFingerprint === currentFingerprint`, and `connectionVerified = Boolean(testResult?.success) && testIsCurrent`. Editing any connection field changes the fingerprint, so the previous success stops counting: Discover re-disables and the form is passed `testResult={testIsCurrent ? testResult : null}` so the green banner disappears. The `'|'` separator prevents two different field combinations producing the same string.

### Touched-field / save-attempt display gating — yes, present

`touched` (a `Set<string>`, updated in `onChange` from `Object.keys(patch)`) and `attemptedSave` (set true at the top of `handleSave`, *before* the guard) feed `visibleErrors`. If `attemptedSave` is true, all errors show; otherwise only errors for touched fields. **`errors`, not `visibleErrors`, still drives `saveDisabledReason`** — display is gated, validation is not weakened. Both are reset after a successful save and in `handleCancelEdit`.

---

## STEP 9 — File-by-file table

| File | Layer | Purpose | Important functions/components | Talks to |
|---|---|---|---|---|
| `app/main.py` | Backend entry | App object, lifespan, routers | `lifespan`, `app` | core.database, routes |
| `app/core/config.py` | Config | Settings from `.env` | `Settings`, `database_url`, `app_database_url` | `.env` |
| `app/core/database.py` | Data access | Two engines, `Base`, bootstrap | `get_db`, `get_app_db`, `init_app_database` | PostgreSQL |
| `app/core/security.py` | Security | Fernet encrypt/decrypt | `encrypt_secret`, `decrypt_secret` | config |
| `app/models/data_source.py` | Model | `data_sources` table | `DataSourceConfig` | `fleetiq_app` |
| `app/schemas/data_source.py` | Contract | All request/response models | ~30 models, `validate_identifier` | routes, services |
| `app/services/data_source_service.py` | Service | Work on a user-supplied source | `test_connection`, `discover_objects`, `preview_object`, `quality_summary` | target database |
| `app/services/data_source_config_service.py` | Service | CRUD on saved configs | `create/list/get/update/set_enabled/delete` | `fleetiq_app` |
| `app/api/routes/data_sources.py` | HTTP | 11 + 1 endpoints | `router`, `legacy_router` | both services |
| `app/api/routes/health.py` | HTTP | Health | `_probe`, `health_check` | both engines |
| `src/api/client.ts` | Frontend transport | Only place the browser calls the API | `ApiError`, `request`, 11 exported calls | FastAPI |
| `src/pages/DataSourcesPage.tsx` | Frontend page | Workflow state machine | 12 handlers, 3 `useMemo` | client, 6 components |
| `src/components/AppShell.tsx` | Frontend shell | Header + nav + health | `AppShell`, `NAV_GROUPS`, `HealthIndicator` | client (`getHealth`) |
| `src/components/ui.tsx` | Frontend primitives | Shared widgets | `Card`, `Button`, `Alert`, `PasswordInput`… | — |

### `src/api/client.ts`

**What it does** — wraps `fetch` for a base of `/api/v1`, normalises every backend error shape into one `ApiError`.

**Important code**
- `ApiError` → carries `status` and `errorCode`.
- `describeError(body, status)` → handles the three shapes: `{detail:{error_code,message}}`, `{detail:"text"}`, and FastAPI's 422 `{detail:[{loc,msg}]}` (joined into `field: message`).
- `request<T>()` → returns `undefined` for **204**; throws `ApiError("Could not reach the Elpis FleetIQ API…", 0, 'API_UNREACHABLE')` when `fetch` itself rejects.
- Eleven exported calls: `getHealth`, `getSourceTypes`, `testConnection`, `discoverObjects`, `previewObject`, `qualitySummary`, `listSavedSources`, `createSavedSource`, `updateSavedSource`, `setSavedSourceEnabled`, `deleteSavedSource`.

**Database interaction** — none. The browser has no database driver.

### `src/components/SourceConfigForm.tsx`
Controlled presentational component. Receives `value`, `errors`, `onChange`, `onTest`, `testing`, `testResult`, `testError`, `onSave`, `saving`, `saveDisabledReason`, `editingId`, `onCancelEdit`, `typeLabel`. Holds **no** state of its own except the reveal toggle inside `PasswordInput`. Its password hint text changes depending on whether `editingId` is set.

### `src/components/datasources/ActivityLogPanel.tsx`
Renders `ActivityEntry[]`. Its own header states it is **session activity, not ingestion telemetry**. There is **no ingestion-log endpoint in the backend**, so this panel shows only actions performed on this page during the current session; the list is lost on reload.

---

# STEP 10 — How I Would Explain Module 1 to My Manager

**The problem.** FleetIQ cannot analyse a fleet until it knows where the data is. Before this module, there was no way for anyone to point the product at a database.

**What we built.** A configuration screen where a Process Engineer registers a data source and proves it works *before* committing to it. The product supports five source types; only the PostgreSQL/EREMOS-style database type is functional today. The other four are shown honestly as future capabilities rather than as forms that would fail.

**What happens when they enter PostgreSQL details.** The details go from the browser to our FastAPI backend. The browser never talks to PostgreSQL directly — it has no database driver at all. The backend opens a short-lived, **read-only** connection to the database they named, asks it a few questions, and closes it.

**Why we test the connection first.** A wrong host or password is the most common failure, and it is cheap to catch. Discovery stays disabled until a test has succeeded — and if the engineer edits any connection field afterwards, that success is invalidated, so nobody can save a configuration that was never tested in the state they are saving.

**Why we discover tables.** We read the database's own catalogue rather than assuming any table names. Nothing is hard-coded, so the same code works against a different database unchanged.

**Why we preview.** Seeing real rows and real column types is how an engineer confirms they picked the right table. We cap it at 20 rows, and we accept only a table name — never raw SQL.

**Why we run a quality check.** It reports row counts, missing values per column, duplicates and numeric ranges, so data problems surface now instead of at KPI time. It is bounded: objects up to 250,000 rows are scanned fully, larger ones are sampled and clearly labelled as sampled.

**Where the configuration is saved.** In FleetIQ's own database, `fleetiq_app`, in a table called `data_sources`. It never goes into the source database. That separation is what lets the saved configuration survive when the source is swapped for a real EREMOS server.

**How credentials are protected.** The password is encrypted with an authenticated cipher before it is stored, using a key held in the server environment and never in the database. No API response contains a password in any form — the API only reports whether one is stored.

**Why no MQTT simulator controls here.** Module 1 configures data sources. A simulator is a demo data producer, not a data source the engineer configures. Putting its controls here would confuse the two.

**The boundary.** Module 1 ends at "the configuration is saved". It computes no KPIs, trains no models, and runs no ingestion pipeline.

**What comes next.** Fleet configuration, the KPI catalogue, signal mapping, thresholds — and a real ingestion pipeline, at which point the activity panel can become a genuine ingestion log.

---

# STEP 11 — Module 1 Learning Path

**1. `backend/.env.example` and `app/core/config.py`**
Understand the seven settings and, crucially, that `DB_NAME` and `APP_DB_NAME` are two different databases.
*Before moving on:* you can say which setting points at fleet data and which at FleetIQ's own storage.

**2. `app/core/database.py`**
Two engines, one `Base`, and `init_app_database()`.
*Before moving on:* you can explain why a user-supplied source is **not** reached through either engine.

**3. `app/main.py`**
Startup order, the `RuntimeError` guard, three routers.
*Before moving on:* you can trace a URL to the router that owns it.

**4. `app/schemas/data_source.py`**
The contract. Note the `schema` alias and `extra="forbid"`.
*Before moving on:* you can write a valid request body by hand.

**5. `app/models/data_source.py` + `database/03_create_app_schema.sql`**
One table, its constraints, and the case-insensitive unique index.
*Before moving on:* you can name every column and say which holds ciphertext.

**6. `app/core/security.py`**
Small file. Why encryption and not hashing.
*Before moving on:* you can explain what breaks if `APP_SECRET_KEY` changes.

**7. `app/services/data_source_config_service.py`**
The simpler service: plain CRUD.
*Before moving on:* you can explain how a blank password leaves the stored one untouched.

**8. `app/api/routes/data_sources.py`**
Both routers and the two error-mapping tables.
*Before moving on:* you can explain why a failed test returns 200 but a failed discover returns 503.

**9. `app/services/data_source_service.py`** — the hardest file
Short-lived engines, `_classify()`, identifier quoting, counting strategy, sampling, duplicates.
*Before moving on:* you can explain why identifiers are resolved against the catalogue before being interpolated.

**10. `frontend/src/api/client.ts` and `src/types/api.ts`**
One transport function and the mirrored contract.
*Before moving on:* you can match each exported call to its endpoint.

**11. `frontend/src/pages/DataSourcesPage.tsx`**
All state, the fingerprint mechanism, the touched/attemptedSave gating.
*Before moving on:* you can explain what re-enables and re-disables Discover.

**12. The six child components, then `AppShell.tsx` and `ui.tsx`**
Presentational; they hold almost no state.

**13. `backend/tests/`**
The tests are executable documentation of the intended behaviour.

---

# Things I Should NOT Say About Module 1

Each statement below is contradicted by the current code.

1. **"Module 1 performs predictive maintenance."** No model, training, scoring or prediction code exists anywhere in `backend/app/`.
2. **"Module 1 computes KPIs."** Nothing computes a KPI. The quality summary profiles raw source data (nulls, duplicates, min/max) — that is data profiling, not a KPI.
3. **"The frontend connects directly to PostgreSQL."** The browser has no database driver; `src/api/client.ts` issues HTTP only, and `vite.config.ts` proxies `/api` to FastAPI.
4. **"The simulator is configured in Module 1."** There is no simulator code or control in `frontend/src/` or `backend/app/`.
5. **"Saved source configuration is stored in `fleetiq_mock`."** It is written to `fleetiq_app.data_sources`; `main.py` raises a `RuntimeError` at start-up if the two database names are equal.
6. **"Module 1 ingests or copies data from the source."** No row is copied. Preview is a bounded live read; nothing is persisted from the source.
7. **"The API can return a stored password."** No response model has a password field; `DataSourceResponse` exposes only `has_password: bool`.
8. **"Passwords are hashed."** They are **encrypted** (Fernet), because they must be recoverable to reconnect. Hashing would be one-way.
9. **"Module 1 supports MQTT / File Upload / API sources."** Those four types are returned with `is_available: false`, and `_require_supported()` rejects them with **400** on every workflow endpoint. *(Note: `create_data_source` does **not** call `_require_supported`, so a configuration of another type can still be **saved** as metadata — but it cannot be tested, discovered, previewed or profiled.)*
10. **"You can run custom SQL from Module 1."** No endpoint accepts SQL. Preview takes an object name that is validated and resolved against the catalogue; the Custom Query tab is rendered disabled.
11. **"Module 1 modifies the source database."** Every source connection sets `default_transaction_read_only=on`, and only `SELECT`/catalogue reads are issued.
12. **"The Ingestion Status & Logs panel shows ingestion telemetry."** No ingestion endpoint exists. The panel shows session activity and is lost on reload.
13. **"Discovery uses a hard-coded list of tables."** It reads `pg_class`/`pg_namespace` at request time.
14. **"Row counts are always exact."** Above `EXACT_COUNT_THRESHOLD` (1,000,000) the estimate is used and flagged with `row_count_is_estimate`; views return `null`.
15. **"The quality summary always scans the whole table."** Above 250,000 rows it samples 50,000 and sets `sampled: true`.
16. **"Duplicate detection always runs."** It is skipped when sampled, when the row count is unknown, above the threshold, or when a column type has no equality operator — `duplicate_row_count` is then `null` with a `duplicate_note`.
17. **"The API is secured."** There is **no authentication or authorisation on any endpoint**, and no host allowlist on `test-connection`.
18. **"There are 11 endpoints."** There are **12**: the 11 commonly listed plus `GET /api/v1/datasources/{datasource_name}/tables` on `legacy_router` (note the un-hyphenated path).

---

## Not determinable from the current code

- Whether a real EREMOS server exists, its schema, or its credentials. The code only ever connects to what a caller supplies.
- Any production deployment topology (reverse proxy, TLS, process manager). Only the Vite dev proxy is configured.
- Log destination and retention: `main.py` obtains `logging.getLogger("fleetiq")` but no handler or level is configured in the repository.
- Any migration strategy beyond `create_all`. `init_app_database()` creates missing tables; it does not alter existing ones, and no Alembic setup is present.
