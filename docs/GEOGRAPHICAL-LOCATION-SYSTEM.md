# DOTGROUP Worldwide Cascading Geographical Location System

**Status:** Design and integration contract only. No geographical dataset has been imported, no location service is running, and no registration form has been built. Worldwide coverage is not claimed.

**Purpose:** Define the reusable central DOTGROUP geographical location system used by registration and all future services (DoSpace, Do Web, DoChat and others). It must support different administrative structures worldwide and must not be hard-coded to any single country.

**Mandatory rule:** Members never manually type country, state, district or local government fields. All geographical selections use searchable dropdowns loaded from the central location service.

---

## 1. Design principles

1. **One central location service.** All services use the same geographical data and the same APIs.
2. **No manual typing of administrative divisions.** Country and all administrative levels are selected from loaded options.
3. **Dynamic hierarchy.** Each country uses its own recognised administrative structure and depth.
4. **Cascading dependencies.** Each level loads from the previous selection and is cleared when an earlier selection changes.
5. **Data integrity.** Every division has a unique identifier and a parent relationship where applicable.
6. **No invented data.** Missing or unverified data produces an unavailable-data message, not fabricated entries.
7. **Documented sources.** Every dataset records source, version, license and last verification date.
8. **Import-driven expansion.** New countries and divisions can be added through an import/update process without changing registration code.
9. **Reusable service.** The location service is platform-owned; service-specific location databases are prohibited.
10. **Honest coverage claims.** Worldwide coverage is claimed only after datasets are imported, checked and tested.

---

## 2. Registration experience

### 2.1 Country selection

- A searchable dropdown containing countries worldwide.
- The member must select a country from the available list.
- Search by country name, common name and ISO code where supported.
- No free-text country entry.

### 2.2 Dynamic administrative divisions

After country selection, the system automatically loads the officially recognised first-level administrative divisions for that country.

Examples (illustrative only; actual structures come from imported data, not code assumptions):

- **Nigeria:** Country → State → Local Government Area → Community → Town/Locality, where supported.
- **Sierra Leone:** Country → District → Chiefdom → Section → Locality, where supported.
- **Other countries:** their own recognised structures and depths.

The code must not assume that every country uses States, LGAs or Districts.

### 2.3 Cascading dropdowns

- Each dropdown depends on the previous selection.
- Country selected → load first administrative level.
- First level selected → load its children.
- Second level selected → load its children.
- Continue until the available administrative hierarchy is exhausted.
- When an earlier selection changes, clear all dependent lower-level selections and reload the correct options.
- Show loading indicators while options are being fetched.
- Show helpful error messages when data is unavailable.
- Only display administrative levels applicable to the selected country.
- If the available geographical data ends at a particular level, allow registration to continue without inventing another level.

### 2.4 Mobile usability

- Searchable dropdowns must work on small touch screens.
- Large tap targets, clear labels and keyboard/search support.
- Loading states must be visible.
- Error and unavailable-data messages must be readable on mobile.

---

## 3. Central geographical database

All geographical data lives in the central database foundation. Service-specific location databases are not permitted.

### 3.1 Schema layout

Geographical tables live in the central database, either in the `platform` schema or a dedicated `geo` schema. A dedicated `geo` schema is preferred for clarity, with the same access and security rules as other platform data.

Proposed schema map addition:

| Schema | Responsibility |
|---|---|
| `geo` | Countries, administrative division types, administrative divisions, places, data sources, verification and import history. |

### 3.2 Core tables

#### `geo.countries`

| Field | Purpose |
|---|---|
| `id` | Unique identifier (UUID). |
| `iso_alpha2` | ISO 3166-1 alpha-2 code, unique where available. |
| `iso_alpha3` | ISO 3166-1 alpha-3 code, unique where available. |
| `name` | Common country name. |
| `official_name` | Official country name where applicable. |
| `region` | Broad region (for statistics/filtering). |
| `subregion` | Subregion where applicable. |
| `is_active` | Whether the country is available for selection. |
| `created_at` / `updated_at` | Lifecycle timestamps. |

#### `geo.admin_division_types`

Defines recognised administrative division types, including country-specific types.

| Field | Purpose |
|---|---|
| `id` | Unique identifier (UUID). |
| `country_id` | Optional reference to `geo.countries` (null for shared/generic types). |
| `code` | Short code (for example STATE, PROVINCE, DISTRICT, CHIEFDOM, SECTION, LGA, COMMUNITY, LOCALITY). |
| `name` | Display name of the division type. |
| `depth` | Numeric depth in the hierarchy for that country (1 = first level). |
| `description` | Description of the type and its role. |
| `is_active` | Whether the type is available. |

Rules:
- Division types may be country-specific or shared where appropriate.
- Depth is meaningful within a country, not globally.
- New types can be added through data import/configuration without code changes.

#### `geo.admin_divisions`

Every administrative division, at any level, in any country.

| Field | Purpose |
|---|---|
| `id` | Unique identifier (UUID). |
| `country_id` | Reference to `geo.countries`. |
| `parent_id` | Reference to `geo.admin_divisions` (nullable for first-level divisions). |
| `type_id` | Reference to `geo.admin_division_types`. |
| `name` | Division name. |
| `official_name` | Official name where applicable. |
| `code` | Official code where available. |
| `level` | Depth level within the country (1, 2, 3, ...). |
| `is_active` | Whether the division is available for selection. |
| `metadata` | JSON metadata for source-specific attributes. |
| `created_at` / `updated_at` | Lifecycle timestamps. |

Rules:
- Every division has a unique identifier and a parent relationship where applicable.
- First-level divisions have a null `parent_id` and reference the country.
- Self-referential parent relationships must be validated to avoid cycles.
- Divisions are never hard-coded to a country's structure in application code.
- Inactive divisions are retained for historical/member data integrity and are not offered for new selection.

#### `geo.places`

Cities, towns, communities, villages and localities, attached to the appropriate administrative division.

| Field | Purpose |
|---|---|
| `id` | Unique identifier (UUID). |
| `country_id` | Reference to `geo.countries`. |
| `admin_division_id` | Reference to `geo.admin_divisions` (the deepest applicable division). |
| `place_type` | Type: city, town, community, village, locality, settlement or other. |
| `name` | Place name. |
| `official_name` | Official name where applicable. |
| `latitude` / `longitude` | Optional coordinates where available and verified. |
| `is_active` | Whether the place is available for selection. |
| `metadata` | JSON metadata. |
| `created_at` / `updated_at` | Lifecycle timestamps. |

Rules:
- Places attach to the appropriate administrative division.
- Not every country or division will have place data; absence is valid and must not be invented.
- Coordinate data is optional and must be verified.

#### `geo.data_sources`

Records the sources of geographical data.

| Field | Purpose |
|---|---|
| `id` | Unique identifier (UUID). |
| `name` | Source name (for example GADM, GeoNames, national statistics office, OpenStreetMap). |
| `description` | Description of the source. |
| `url` | Source URL or reference. |
| `license` | License or usage terms. |
| `version` | Source version or release. |
| `imported_at` | When the data was imported. |
| `last_verified_at` | When the data was last verified. |
| `notes` | Notes on scope, limitations and quality. |

#### `geo.data_verification_history`

Records verification, import and update actions for geographical entities.

| Field | Purpose |
|---|---|
| `id` | Unique identifier (UUID). |
| `entity_type` | Type of entity (country, admin_division, place, admin_division_type). |
| `entity_id` | Reference to the affected entity. |
| `source_id` | Reference to `geo.data_sources`. |
| `action` | imported, updated, verified, retired or corrected. |
| `performed_at` | When the action occurred. |
| `performed_by` | Actor or process responsible. |
| `summary` | Human-readable summary of the change. |
| `details` | JSON details, including previous/new values where useful. |

#### `geo.import_runs`

Tracks data-import and update runs.

| Field | Purpose |
|---|---|
| `id` | Unique identifier (UUID). |
| `source_id` | Reference to `geo.data_sources`. |
| `started_at` / `completed_at` | Run timing. |
| `status` | running, completed, failed or partially completed. |
| `records_processed` | Number of records processed. |
| `records_added` | Number added. |
| `records_updated` | Number updated. |
| `records_retired` | Number retired. |
| `errors` | Error summary or count. |
| `notes` | Notes on scope and outcome. |

### 3.3 Member profile integration

The central member profile stores the selected country and administrative division IDs.

Planned fields on `identity.member_profiles` or a dedicated `identity.member_locations` table:

- `country_id` → `geo.countries.id`
- `admin_division_id` → `geo.admin_divisions.id` (the deepest selected division)
- `place_id` → `geo.places.id` (optional, where a city/town/community/locality is selected)
- `location_path` → ordered list of division IDs from country to deepest division (for quick reads and reporting)
- `location_verified_at` → when the location was confirmed/updated
- `location_source` → self-declared, imported, verified, etc.

Rules:
- Preserve the official hierarchy and location relationships through the division parent chain.
- Store IDs, not free-text names, so renames and corrections do not break member records.
- If a division is retired, retain the historical reference and mark it appropriately rather than deleting member data.
- Use these records for member directories, community organisation, regional statistics and future services.
- Location data is personal data; apply the same privacy, access and retention rules as other profile data.

### 3.4 Indexing and performance

- Index `geo.admin_divisions` by `country_id`, `parent_id`, `type_id`, `level`, `name` and `is_active`.
- Index `geo.places` by `country_id`, `admin_division_id`, `place_type`, `name` and `is_active`.
- Use trigram/full-text search indexes for searchable dropdowns where the database supports them.
- Cache frequently used division lists at the application layer with invalidation on import/update.
- Paginate large result sets; do not return unbounded lists.

### 3.5 Row Level Security

- Geographical reference data is generally read-only for members and services.
- Write access is restricted to import/update processes and authorised administrators.
- Audit all changes to geographical data.
- Member location data follows member-scoped access rules.

---

## 4. Reusable location service

The location system is a central platform service, not a per-service database.

### 4.1 Service responsibilities

- Provide searchable country lists.
- Provide cascading division lists by country and parent.
- Provide place lists by division and type.
- Return division hierarchy and metadata.
- Return division types for a country.
- Provide unavailable-data responses where data is missing.
- Support import, update, verification and retirement workflows for authorised administrators.
- Emit events when geographical data changes, where downstream consumers need them.

### 4.2 Proposed API contract

Illustrative endpoints (final contract to be confirmed during implementation):

- `GET /geo/countries?search=`
- `GET /geo/division-types?countryId=`
- `GET /geo/divisions?countryId=&parentId=&type=&level=&search=&limit=&offset=`
- `GET /geo/divisions/{id}` (including ancestor chain)
- `GET /geo/places?countryId=&divisionId=&type=&search=&limit=&offset=`
- `GET /geo/divisions/{id}/ancestors`
- `POST /geo/import` (authorised, with source and run tracking)
- `POST /geo/divisions/{id}/verify`
- `POST /geo/divisions/{id}/retire`

Rules:
- All responses are structured JSON with stable IDs.
- Search is case-insensitive and supports partial matching.
- Empty or missing data returns a clear `unavailable` status, not invented entries.
- Rate limiting and abuse protection apply.
- No endpoint returns unbounded result sets.
- Location data is read-only for normal members and services.

### 4.3 Frontend component contract

A reusable component (or equivalent) should:

- Render a searchable country dropdown.
- Render dependent dropdowns for each applicable administrative level.
- Clear dependent selections when an earlier selection changes.
- Show loading indicators.
- Show unavailable-data messages.
- Support keyboard and mobile interaction.
- Work with the central API only; no hard-coded country structures.
- Allow registration to continue when the available hierarchy ends.

---

## 5. Data accuracy and sources

### 5.1 Source requirements

- Use reliable, documented geographical datasets.
- Prefer authoritative sources: national statistics offices, ISO, UN, recognised open datasets (for example GADM, GeoNames, OpenStreetMap) where license and quality permit.
- Record the data source, version, license and last verification date for every dataset and change.
- Do not invent missing states, districts, LGAs, chiefdoms, communities or localities.
- Where reliable information is unavailable, show an appropriate unavailable-data message instead of inventing locations.
- Keep source metadata with the data so consumers can assess trust and currency.

### 5.2 Data import and update process

Design the process so new countries and geographical divisions can be added without changing registration code:

1. Select and document a reliable source.
2. Record the source in `geo.data_sources`.
3. Run an import into staging or a controlled environment.
4. Validate counts, hierarchy integrity, parent relationships and duplicate names.
5. Review exceptions and unavailable-data cases.
6. Publish to production through an approved process.
7. Record the import run in `geo.import_runs`.
8. Record changes in `geo.data_verification_history`.
9. Notify downstream consumers if event-driven updates are needed.
10. Keep rollback and correction procedures documented.

Rules:
- Imports must be idempotent where possible.
- Retire outdated divisions rather than deleting them when member data depends on them.
- Corrections must be audited.
- No import should silently change member location assignments.

---

## 6. Security and privacy

- Geographical reference data is generally public read-only reference data.
- Write access is restricted to authorised import/update processes and administrators.
- Audit all changes.
- Member location selections are personal data and follow member-scoped access rules.
- Do not expose unnecessary personal location data in public directories.
- Rate limit search endpoints.
- Validate all inputs and prevent injection.
- Keep secrets and credentials out of import scripts and repositories.

---

## 7. Testing requirements

Test at least the following before claiming coverage:

1. **Nigeria:** Country → State → LGA (and deeper levels where data exists).
2. **Sierra Leone:** Country → District → Chiefdom (and deeper levels where data exists).
3. **A country with a different administrative structure** (not Nigeria/Sierra Leone).
4. **A country with fewer administrative levels** than Nigeria/Sierra Leone.
5. **Changing a country after selecting lower-level divisions** clears dependent selections and reloads correctly.
6. **Missing or unavailable geographical data** shows an appropriate unavailable-data message and allows continuation where appropriate.
7. **Mobile dropdown usability** on small screens.
8. **Hierarchy integrity:** no cycles, correct parent-child relationships, unique IDs.
9. **Search performance and pagination** on large datasets.
10. **Import/update process** adds a new country/division without code changes.
11. **Member location persistence** stores IDs and preserves hierarchy.
12. **Access control** prevents unauthorized writes.

Do not claim worldwide coverage until the geographical dataset has actually been imported, checked and tested.

---

## 8. Integration with other services

- DoSpace, Do Web, DoChat and all future services use the central location service and central data only.
- No service creates its own location database or hard-codes country structures.
- Services may cache location reference data with invalidation on updates.
- Member location data is read through central identity/profile services, not by querying another service's private tables.
- Location-based community organisation, directories and regional statistics use the central records.

---

## 9. Stage and implementation notes

- This document defines the design and integration contract.
- The actual database tables, service implementation, data import and frontend components are built with the central foundation in Stage 3 and later.
- No geographical dataset is imported in Stage 1 or Stage 2.
- No worldwide coverage is claimed until import, verification and testing are complete.
- The homepage (Stage 2) does not collect location data.

---

## 10. Open decisions

1. Preferred geographical data sources and licenses for the first import.
2. Whether to include place-level data (cities/towns/communities/villages/localities) in the first release or start with administrative divisions only.
3. Retention and privacy rules for member location data.
4. Whether location-based features (directories, statistics) are in scope for early services.
5. Approval process for adding new countries/divisions.
6. Performance and caching targets for searchable dropdowns.
7. Whether to support offline/low-connectivity loading strategies.
