[md table generator](https://tablesgenerator.com/markdown_tables)

# Deliverable 2

## Table of Contents
- [Unit Tests](#unit-tests)
  - [[Feature] Location Data #14](#tests-for-feature-location-data-14)
  - [[Feature] Retrieve and store clinic data #12](#tests-for-feature-retrieve-and-store-clinic-data-12)
  - [[Feature] Search Bar #24](#unit-tests-for-feature-search-bar-24)
  - [myorm Decorators Tests](#myorm-decorators-tests)
  - [myorm Base-Entity Tests](#myorm-base-entity-tests)
  - [iVaccineData Tests](#ivaccinedata-tests)
  - [vaccineDataServiceAddition Tests](#vaccinedataserviceaddition-tests)
  - [vaccineDataController Tests](#vaccineDataController-ts)
- [Integration Tests](#integration-tests)
  - [vaccineDataController Tests](#vaccinedatacontroller-tests)
- [Smoke/System Tests](#smokesystem-tests)
  - [Smoke Test: Clinic Info](#smoke-test-clinic-info)
  - [Smoke Test: Home](#smoke-test-home)
  - [Smoke Test: Vaccine Info](#smoke-test-vaccine-info)
- [System Tests](#system-tests)
  - [System Test: Search Clinics](#system-test-search-clinics)




## Unit tests

### Tests for [Feature] Location Data #14

| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test isEnabled true   | Verifies that `isEnabled()` returns true when location services are enabled. | Confirm correct behavior when services are available.  | Passed  | Alex Friesen   | `services/__tests__/LocationData.test.ts` | Alex Friesen   | 2025-03-04       |
| test isEnabled false  | Verifies that `isEnabled()` returns false when location services are disabled. | Confirm correct behavior when services are not available.| Passed  | Alex Friesen   | `services/__tests__/LocationData.test.ts` | Alex Friesen   | 2025-03-04       |




#### Location.getLocation
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test getLocation success    | Returns user’s coordinates when a valid last known location is available.   | Validate retrieval of location data.                           | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts` | Alex Friesen   | 2025-03-04       |
| test getLocation failure    | Throws a `LocationAccessError` when last known location is unavailable.             | Ensure proper error handling when location data is inaccessible. | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts` | Alex Friesen   | 2025-03-04       |


#### LocationData.requestPermission
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test requestPermission granted     | Returns true when location permission is granted.                    | Validate successful permission request.                     | Passed  | Alex Friesen   | `services/__tests__/LocationData.test.ts` | Alex Friesen   | 2025-03-04       |
| test requestPermission denied      | Returns false when location permission is denied.                    | Validate correct handling of permission denial.             | Passed  | Alex Friesen   | `services/__tests__/LocationData.test.ts` | Alex Friesen   | 2025-03-04       |

#### useLocation hook
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| location is enabled and returns a location                                 | Verifies that when location is enabled, the hook returns a valid location. | Validate successful location retrieval when services are enabled.     | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  | Alex Friesen   | 2025-03-04       |
| location is disabled, and request permission fails                         | Verifies that when location is disabled and permission request fails, the hook returns an error ("location access disabled") and no location. | Ensure proper error handling when the service is disabled and permission fails. | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  | Alex Friesen   | 2025-03-04       |
| location is enabled and location returns an error                          | Verifies that when location is enabled but retrieving the location throws an error, the hook returns the corresponding error message. | Test error handling for location retrieval failures even when enabled. | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  | Alex Friesen   | 2025-03-04       |
| location is disabled, but user enables it on request                       | Verifies that if the initial check fails but the user enables location via a permission request, the hook returns a valid location ([42, -71]) with no error. | Ensure the hook correctly updates its state when permissions change.  | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  | Alex Friesen   | 2025-03-04       |
| location is disabled, request permission succeeds and location returns an error | Verifies that when location is initially disabled, permission is later granted, but the location retrieval fails (throwing an error), the hook returns that error. | Validate proper error reporting when permission is granted but retrieval fails. | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  | Alex Friesen   | 2025-03-04       |


## Tests for [Feature] Retrieve and store clinic data #12

### `ClinicData.storeClinics`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test storeClinics success | Verifies that storing clinics does not throw an error and saves the timestamp. | Ensure correct storage and timestamp updating. | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |

---

### `ClinicData.getClinics`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test getClinics success                    | Returns a `ClinicArray` when data is available.                             | Validate successful retrieval of stored clinics.                | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |
| test getClinics throws EmptyStorageError   | Throws `EmptyStorageError` if no clinic data is stored.                     | Ensure proper error handling when there is no local clinic data.| Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |

---

### `ClinicData.searchClinics`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test searchClinics returns valid matches (searchValue & column) | Returns matching clinics when valid search parameters are provided.    | Ensure proper SQL query and filtering based on column matching. | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |
| test searchClinics returns valid matches (searchValue only)     | Returns matching clinics when only `searchValue` is provided.          | Validate search multiple text columns.           | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |
| test searchClinics empty storage                                | Throws `EmptyStorageError` when there is no clinic data.               | Verify error handling in the absence of local data.          | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |
| test searchClinics invalid column                               | Throws `InvalidArgumentError` if provided column is not valid.         | Ensure errors prevent invalid column params.  | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |

---

### `ClinicData.getTimeStamp`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test getTimeStamp success         | Returns a valid Date object when timestamp exists.     | Confirm successful retrieval of stored timestamp.| Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |
| test getTimeStamp empty storage   | Throws `EmptyStorageError` when no timestamp is found. | Ensure error handling if timestamp is missing.   | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |

---

### `ClinicData.isValidTextColumn`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test isValidTextColumn true    | Returns true for a valid text column name.  | Verify function correctly identifies columns. | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |
| test isValidTextColumn false   | Returns false for an invalid column name.   | Ensure invalid column names are rejected.  | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |

---

### `ClinicData.getTextColumns`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test getTextColumns returns valid columns | Returns an array of valid text column names. | Ensure text-column parsing logic is correct. | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |

---

### `ClinicData.isStorageEmpty`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test isStorageEmpty true (no rows)         | Returns true when no clinic rows exist.         | Confirm detection of empty db table.                 | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |
| test isStorageEmpty true (no timestamp)    | Returns true when timestamp is missing.         | Validate missing timestamp means "storage empty".    | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |
| test isStorageEmpty false                  | Returns false when db has rows and timestamp.   | Ensure it works when it is not empty.          | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |

---

### `ClinicData.emptyStorage`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test emptyStorage removes all data | Clears all clinic entries and timestamp. | Ensure database and timestamp are properly cleared. | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts` | Alex Friesen   | 2025-03-04       |

---

## Hook Tests: `useClinicData`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test returns remote data if available         | Fetches remote data and updates local storage when empty.                                    | Validate successful remote retrieval.                | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    | Alex Friesen   | 2025-03-04       |
| test fetch fails sets serverAccessFailed      | If fetch fails, sets `serverAccessFailed` to `true` and uses local data if available.        | Confirm it uses local data.                      | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    | Alex Friesen   | 2025-03-04       |
| test fetch returns not ok sets serverAccessFailed | If response is not in the 200s, sets `serverAccessFailed` to `true`.                                | Ensure handling of non-OK status codes.              | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    | Alex Friesen   | 2025-03-04       |
| test no URL provided skips fetching           | Does not fetch remote data if `url` is not provided.                                        | Verify skipping of unnecessary network requests.     | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    |
| test searches with searchValue only           | Calls `searchClinics(searchValue)`.                                                         | Validate query execution.                    | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    | Alex Friesen   | 2025-03-04       |
| test searches with searchValue and column     | Calls `searchClinics(searchValue, searchColumn)`.                                          | Verify searching with specific column filter.        | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    | Alex Friesen   | 2025-03-04       |
| test calls getClinics if no search criteria   | Calls `getClinics` if no `searchValue` or `searchColumn`.                                  | Ensure default retrieval logic.                      | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    | Alex Friesen   | 2025-03-04       |
| test handles error from clinicService         | If `getClinics` throws, sets `error`.                                                       | Confirm error handling in service failures.          | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    | Alex Friesen   | 2025-03-04       |
| test stores remote if remote is more recent   | If fetched remote data is newer, calls `storeClinics`.                                     | Ensure local storage is updated only when needed.    | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    | Alex Friesen   | 2025-03-04       |
| test skips storing remote if local is more recent | If local data is newer, does not store remote data.                                      | Validate that local data remains unchanged.          | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`    | Alex Friesen   | 2025-03-04       |


## `base-entity.test.ts`

### `BaseEntity.verifyPrototype`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test with undefined _columns                 | Throws `InvalidEntityError` if `_columns` is undefined.     | Verify that entity definition fails without `_columns`.             | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test with undefined _primaryKey              | Throws `InvalidEntityError` if `_primaryKey` is undefined.  | Validate that entity must define a primary key.                     | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test with undefined _tableName               | Throws `InvalidEntityError` if `_tableName` is undefined.   | Confirm that an entity must specify a table name.                   | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test with all columns defined                | Does not throw if `_columns`, `_primaryKey`, `_tableName` are valid. | Ensure `verifyPrototype` succeeds for a well-defined entity.        | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |

---

### `BaseEntity.save`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test insert with string column                   | Inserts a record with a string column and auto-increments primary key if needed. | Validate correct `INSERT` logic for string fields.                | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test insert with list column                     | Inserts a record with an array/list column (serialized as JSON).               | Confirm list columns are handled and stored properly.            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test insert with user defined primary key        | Inserts a record when the primary key is explicitly set by the user.           | Verify correct handling of custom primary keys.                   | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test update of existing record                   | Updates an existing record if a matching primary key already exists in db.     | Ensure `UPDATE` logic is triggered when recordExists = 1.         | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test saving entity with non-nullable column undefined | Throws `InvalidEntityError` if a required field is `undefined`.  | Validate enforcement of non nullable constraints.                 | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |

---

### `BaseEntity.convertToObj`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test with simple object                                                 | Converts a basic query result into entity instances.                                    | Confirm basic mapping from raw db rows to objects.          | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should throw an error if queryResult does not match structure           | Throws `InvalidEntityError` if columns in db row do not match expected properties.       | Validate structural requirements for conversion.            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| stores arrays correctly                                                 | Correctly converts json array columns into arrays.                                   | Confirm that list columns are built properly.       | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should return an empty array if queryResult is empty                    | Returns `[]` when no rows are retrieved.                                                | Ensure graceful handling of empty query results.            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should handle multiple rows correctly                                   | Properly maps all returned rows into an array of entity instances.                      | Confirm that multiple rows are mapped into multiple objects.| Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |

---

### `BaseEntity.find`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| test with list column  | Retrieves rows containing arrays (stored as json strings) and converts them to arrays.         | Ensure arrays are converted.                                   | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test with string column| Retrieves rows containing string columns.                                                      | Validate string fields are mapped correctly.                      | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test with number columns | Retrieves rows containing number columns.                                                   | Confirm number fields are mapped correctly.                      | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test with nullable columns | Retrieves rows containing nullable columns.                                                | Verify handling of `null` and non-null fields.            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| test with empty result   | Returns an empty array when there are no matching rows in db.                                 | Ensure it handles zero matching records correctly.               | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |

---

### `BaseEntity.queryObjs`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| should replace $table and return entity objects                             | Replaces `$table` in the query with the actual table name and returns objects.  | Validate $table replacement and object conversion.      | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should return an empty array if no rows match                               | Returns an empty array when the query has no rows.                      | Check that an empty result returns an empty array.         | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          |
| should pass multiple parameters correctly                                   | Passes all parameters to the query and returns matching records.               | Confirm correct replacement of multiple query parameters.         | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should throw InvalidEntityError if prototype is missing a table name        | Throws if `_tableName` is undefined.                                           | Ensure an entity cannot query without a table name.   | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |

---

### `BaseEntity.query`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| should replace $table and return result from the database      | Replaces `$table` and returns raw db rows.               | Validate dynamic table substitution for raw queries.         | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should handle no matching rows and return an empty array       | Returns `[]` if no records match.                                                | Confirm empty results do not cause errors.                   | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should pass multiple parameters and return data                | Passes all parameters to the query and returns matching records.                | Verify proper parameter replacement.                        | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should throw InvalidEntityError if prototype is not complete   | Throws if `_tableName` is undefined.                                            | Ensure an entity cannot query without a table name.             | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |

---

### `BaseEntity.count`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| should return the correct count when the table has records| Returns the number of records in the table if any.                   | Validate that `COUNT(*)` queries work.                       | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should return 0 when the table is empty                   | Returns 0 if there are no records.                                  | Ensure `COUNT(*)` = 0 for empty tables.                      | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should throw InvalidEntityError if the prototype is not defined | Throws if `_tableName` is undefined.                                | Confirm table name is required to count rows.                | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |

---

### `BaseEntity.clear`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| should delete all records from the table   | Uses `DELETE FROM <table>` to remove all rows.            | Validate that the table is cleared as requested. | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should throw an error if _tableName is undefined | Throws `InvalidEntityError` if `_tableName` is missing.      | Confirm that incomplete entities return descriptive errors.    | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |

---

### `BaseEntity.getColumns`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| should return a list of column names              | Returns an array reflecting the entity’s `_columns` definition.           | Ensure entity column metadata is accessible.                  | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should return an empty array when there are no columns | Returns `[]` if `_columns` is empty.                                     | Validate that an entity can have no columns.       | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |
| should throw InvalidEntityError if the prototype is not defined | Throws if `_tableName` or `_columns` is undefined.                       | Confirm valid entity definition is required.                  | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`          | Alex Friesen   | 2025-03-04       |

---

## `decorators.test.ts`

### `@Entity`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| Test with one primary column                           | Creates table with single primary column using `AUTOINCREMENT`.                        | Validate entity definition with one primary field.                 | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| Test with primary column and other columns             | Creates table with primary column plus additional text/list columns.                  | Ensure multiple columns are generated correctly.                         | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| Test with no columns defined                           | Throws `InvalidEntityError` if no columns exist.                                       | Validate that at least one column (a primary key) is required.           | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| Test with multiple primary keys defined                | Throws `InvalidEntityError` if more than one primary key is flagged.                   | Ensure only one primary column can exist.                                | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| Test immutable entity with different fields (should drop table) | Drops the existing table if the schema has changed (fields differ) under `immutable`.  | Confirm schema change triggers table recreation in immutable mode.     | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| Test immutable entity with matching fields (should not drop table) | Skips dropping table if the schema matches exactly in `immutable` mode.               | Verify unchanged schema remains intact.                                  | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |

---

### `@Column`, `@PrimaryGeneratedColumn`, and `@List`
| Test Name                                         | Description                                                                         | Purpose                                                           | Status  | Written By    | File                                        |
|---------------------------------------------------|-------------------------------------------------------------------------------------|-------------------------------------------------------------------|---------|--------------|---------------------------------------------|
| test with text column                              | Defines a `TEXT` column using `@Column({ tsType: String })`.                          | Validate text column metadata is registered.                      | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| throws error when neither tsType nor type is provided | Throws `InvalidEntityError` if `@Column` lacks a type specification.                | Ensure columns must have an explicit type.                        | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| test with primary column                           | Declares a column as primary when `isPrimary = true`.                               | Confirm a primary key can be identified via `@Column`.            | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| test with @PrimaryGeneratedColumn                  | Automatically sets `INTEGER PRIMARY KEY AUTOINCREMENT`.                             | Verify special decorator for auto-increment primary keys.         | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| test with list column                              | Declares a column as a list (JSON-serialized) when `isList = true`.                 | Confirm array columns are recognized and stored as json.          | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| test with @List                                    | Similar to `@Column({ isList: true })`, sets a column to store an array using json.    | Validate convenience decorator for lists.                         | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| test with nullable column                          | Allows `NULL` in column definitions when `isNullable = true`.                       | Ensure optional/nullable columns are properly declared.           | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |
| test with custom name                              | Uses a custom column name in db by specifying `name: "custom_id"`.                  | Confirm custom naming works for db columns.                       | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04       |


-----

### Unit Tests for [Feature] Search Bar #24

| Test Name                              | Description                                                                                                  | Purpose                                                    | Status  | Written By   | File                                      | Tested By     | Time         |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|---------|--------------|-------------------------------------------|---------------|--------------|
| renders placeholder                    | Renders the SearchBar component and checks for the placeholder text "Custom".                              | Confirm that the component displays the correct placeholder. | Failed  | Alex Friesen | components/__tests__/search-bar.test.tsx  | Alex Friesen  | 2025-03-04   |
| calls onChangeText when text changes   | Simulates a text change event and verifies that onChangeText is called with the correct value "Hello".         | Verify that the onChangeText works correctly.  | Failed  | Alex Friesen | components/__tests__/search-bar.test.tsx  | Alex Friesen  | 2025-03-04   |
| calls onSubmitEditing with current text | Simulates submitting the SearchBar input and checks that onSubmitEditing is called with "SubmitTest".         | Confirm that onSubmitEditing receives the correct text.     | Failed  | Alex Friesen | components/__tests__/search-bar.test.tsx  | Alex Friesen  | 2025-03-04   |
| usesc value                            | Checks that the SearchBar component correctly displays the provided value "ProvidedValue".                   | Verify that the component properly uses the given value.    | Failed  | Alex Friesen | components/__tests__/search-bar.test.tsx  | Alex Friesen  | 2025-03-04   |



-----


#### iVaccineData.test.ts

| Test Name                   | Description                                                                 | Purpose                                                        | Status  | Written By | File                 |
|-----------------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------|---------|------------|----------------------|
| downloadVaccinePDF	| Verifies the method that downloads a vaccine PDF.	| Should download a vaccine PDF	| Passed	| Nan Shan	| interface/__tests__/iVaccineData.test.ts |
| compareExternalPDFs	| Verifies the method that compares external PDFs.	| Should compare external PDFs	| Passed	| Nan Shan	| interface/__tests__/iVaccineData.test.ts |
|updateLocalPDFFilenames |	Verifies the method that updates local PDF filenames.	| Should update local PDF filenames	| Passed	| Nan Shan	| interface/__tests__/iVaccineData.test.ts |
| storeVaccineListLocal	| Verifies the method that stores the vaccine list locally.	| Should store vaccine list locally	| Passed	| Nan Shan	| interface/__tests__/iVaccineData.test.ts |
| storeVaccineListVersionLocal	| Verifies the method that stores the vaccine list version locally.	| Should store vaccine list version locally	| Passed	| Nan Shan	| interface/__tests__/iVaccineData.test.ts |
| getVaccineListVersionLocal	| Verifies the method that fetches the local version of the vaccine list.	| Should get the local version of the vaccine list	| Passed	| Nan Shan	| interface/__tests__/iVaccineData.test.ts | 
| getVaccineListRemote	| Verifies the method that fetches the vaccine list from remote.	| Should get the vaccine list from remote	| Passed	| Nan Shan	| interface/__tests__/iVaccineData.test.ts |
| vaccineQuery	| Verifies the method that queries vaccines.	| Should query vaccines	| Passed	| Nan Shan	| interface/__tests__/iVaccineData.test.ts |


---


#### vaccineDataServiceAddtion.test.ts

| Test Name                   | Description                                                                 | Purpose                                                        | Status  | Written By | File                 |
|-----------------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------|---------|------------|----------------------|
| test get remote vaccine list version | Retrieves the remote vaccine list version | Should get the correct remote version | Failed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test get vaccine list remote | Retrieves the remote vaccine list | Should get the correct remote vaccine list | Failed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test store vaccine list locally | Stores the vaccine list locally | Should store the vaccine list correctly | Passed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test compare external PDFs | Compares external PDFs | Should get correct comparison result | Failed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test get local PDF filenames | Retrieves local PDF filenames | Should return the local PDF filenames correctly | Failed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test update local PDF filenames | Updates local PDF filenames with product ID, English filename, and French filename | Should update the PDF filenames correctly | Failed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test get vaccine sheets in English | Retrieves vaccine sheets in English | Should return vaccine sheets in English | Passed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test store vaccine list version locally | Stores the vaccine list version locally | Should store version correctly | Passed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test get vaccine list version locally | Retrieves the local vaccine list version | Should get the correct local version | Passed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test handle missing local vaccine list version | Handles missing local vaccine list version | Should handle missing local vaccine list version | Passed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test download vaccine PDF | Downloads a vaccine PDF with product and format IDs | Should return the file URI | Failed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |
| test handle download vaccine PDF failure | Handles download vaccine PDF failure | Should handle download vaccine PDF failure | Failed | Nan Shan | services/__tests__/vaccineDataServiceAddition.test.ts |


## `vaccineDataController.ts`

#### `VaccineDataController.updateVaccines()`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| should update 1 vaccine successfully  | Updates a single vaccine pdf, expects it to be successful.   | Ensure a single vaccine updates correctly                       | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts` | Conner Hnatiuk   | 2025-03-08       |
| should update 10 vaccines successful  | Updates a 10 vaccine pdfs, expects it to be successful.   | Ensure multiple vaccines update correctly                       | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts` | Conner Hnatiuk   | 2025-03-08       |
| should fail to update 10 vaccines gracefully  | Fails to update 10 tests   | Ensure multiple vaccines can fail gracefully                    | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts` | Conner Hnatiuk   | 2025-03-08       |
| should fail to update 5 vaccines gracefully and succeed updating 5 vaccines  | Updates 5 vaccines and fails 5 update   | Ensure that multiple can fail while still allowing for others to succeed                   | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts` | Conner Hnatiuk   | 2025-03-08       |
| Should fail to update 1 vaccine and fail gracefully  | Failes to update 1 vaccine   | Ensures the update fails gracefully and doesn't crash                  | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts` | Conner Hnatiuk   | 2025-03-08       |
| Should fail to update the second PDF but update the first one successfully  | Ones vaccines updates but the second one doesn't   | Ensures that one updates even though another fails                  | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts` | Conner Hnatiuk   | 2025-03-08       |

#### `VaccineDataController.vaccineListUpToDate()`
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 | Tested By     | Time                      |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|----------------|---------------------------|
| should return false indicating vaccine list out of date  | Checks what happens as the local version is out of date   | Ensures that false is recieved when local version is out of date                 | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts` | Conner Hnatiuk   | 2025-03-08       |
| should return true indicating vaccine list is up to date  | Checks what happens as the local version is up to date  | Ensures that true is recieved when local version is up to date                 | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts` | Conner Hnatiuk   | 2025-03-08       |
| should throw error, the remote version number is less than local  | Checks what happens as the local version is newer than the remote | Ensures that an error is thrown when a local is newer than remote, should not be the case                 | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts` | Conner Hnatiuk   | 2025-03-08       |
---








## Integration tests

### Tests for vaccineDataController.test.ts (deprecated due to implementation changes)
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|
| should return true if vaccine list is updated | checks if the vaccine list is updated successfully or not(also checks if vaccineListUpToDate and updateVaccineList functions are called) | should return true to ensure the vaccine list is updated correctly after getting the data and updating the list of vaccines | Failed | Udhav Walia | controllers/__tests_/vaccineDatacontroller.test.ts |
| Should handle errors in the updateVaccines   | To check if the error was logged correctly in logger.error | The error is logged and the method returns true  | Passed | Udhav Walia  | controllers/__tests__/vaccineDataController.test.ts |
| Should check if vaccine list is up to date | Checks if the vaccineListUpToDate works correctly | Should return false as both the versions are different and list is not up to date | Passed | Udhav Walia | controllers/__tests__/vaccineDataController.test.ts |

---
### Smoke/System Tests

| Test Name                | Description                                                                                                   | Purpose                                                      | Status  | Written By   | File                                      | Tested By     | Time         |
|--------------------------|---------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|---------|--------------|-------------------------------------------|---------------|--------------|
| Smoke Test: Clinic Info  | Launches the app, taps on "Clinic Information", and asserts that an element with the word `clinic` is visible. | Verify the Clinic Information screen is accessible and displays correct info. | Passed  | Alex Friesen | maestro/smoke-tests/clinic-info.yaml      | Alex Friesen  | 2025-03-04   |
| Smoke Test: Home         | Launches the app and asserts that "Clinic Information" and "Vaccine Info" are visible.                         | Verify that the home screen displays Clinic Information and Vaccine Info.      | Passed  | Alex Friesen | maestro/smoke-tests/home.yaml             | Alex Friesen  | 2025-03-04   |
| Smoke Test: Vaccine Info | Launches the app, taps on "Vaccine Info", and asserts that the characters `flu` is visible. This is simple because the current state of the system is very limited so it is hard to test, but soon it won't be.          | Verify the Vaccine Info screen is accessible and displays flu information.      | Passed  | Alex Friesen | maestro/smoke-tests/vaccine-info.yaml       | Alex Friesen  | 2025-03-04   |

### System Tests

| Test Name                  | Description                                                                                                                    | Purpose                                                      | Status  | Written By   | File                                     | Tested By     | Time         |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|---------|--------------|------------------------------------------|---------------|--------------|
| System Test: Search Clinics | Launches the app, navigates to Clinic Information, searches for "Swift Current", and verifies the search result is visible. | Verify that the search functionality works correctly for clinics. | Passed  | Alex Friesen | maestro/search-clinics.yaml              | Alex Friesen  | 2025-03-04   |




...