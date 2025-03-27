
# important!!!
Update this counter:
next available test id: `165`

Also important, add the tests to the test matrix that is linked in the `documents` channel in Discord (just search for test matrix)



## Table of Contents
- [Unit Tests](#unit-tests)
  - [[Feature] Location Data #14](#tests-for-feature-location-data-14)
  - [[Feature] Retrieve and store clinic data #12](#tests-for-feature-retrieve-and-store-clinic-data-12)
  - [[Feature] Search Bar #24](#unit-tests-for-feature-search-bar-24)
  - [myorm Decorators Tests](#myorm-decorators-tests)
  - [myorm Base-Entity Tests](#myorm-base-entity-tests)
  - [iVaccineData Tests](#ivaccinedata-tests)
  - [vaccineDataServiceAddition Tests](#vaccinedataserviceaddition-tests)
  - [vaccineDataController Tests](#vaccinedatacontroller-tests-1)
- [Integration Tests](#integration-tests)
  - [vaccineDataController Tests (deprecated)](#vaccinedatacontroller-tests-deprecated-due-to-implementation-changes)
- [Smoke/System Tests](#smokesystem-tests)
  - [Smoke Test: Clinic Info](#smoke-test-clinic-info)
  - [Smoke Test: Home](#smoke-test-home)
  - [Smoke Test: Vaccine Info](#smoke-test-vaccine-info)
- [System Tests](#system-tests)
  - [System Test: Search Clinics](#system-test-search-clinics)

---

## Unit tests

### Tests for [Feature] Location Data #14

| Test ID | Test Name             | Description                                                            | Purpose                                                | Status  | Written By    | File                                         | Tested By      | Time         |
|---------|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|---------------|----------------------------------------------|----------------|-------------|
| 1       | test isEnabled true  | Verifies that `isEnabled()` returns true when location services are enabled. | Confirm correct behavior when services are available.  | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts`    | Alex Friesen   | 2025-03-04  |
| 2       | test isEnabled false | Verifies that `isEnabled()` returns false when location services are disabled. | Confirm correct behavior when services are not available. | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts`    | Alex Friesen   | 2025-03-04  |


#### Location.getLocation
| Test ID | Test Name                   | Description                                                                            | Purpose                                                           | Status  | Written By    | File                                         | Tested By      | Time         |
|---------|-----------------------------|----------------------------------------------------------------------------------------|-------------------------------------------------------------------|---------|---------------|----------------------------------------------|----------------|-------------|
| 3       | test getLocation success   | Returns user’s coordinates when a valid last known location is available.              | Validate retrieval of location data.                              | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts`    | Alex Friesen   | 2025-03-04  |
| 4       | test getLocation failure   | Throws a `LocationAccessError` when last known location is unavailable.                | Ensure proper error handling when location data is inaccessible.  | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts`    | Alex Friesen   | 2025-03-04  |


#### LocationData.requestPermission
| Test ID | Test Name                          | Description                                                                   | Purpose                                                 | Status  | Written By    | File                                         | Tested By      | Time         |
|---------|------------------------------------|-------------------------------------------------------------------------------|---------------------------------------------------------|---------|---------------|----------------------------------------------|----------------|-------------|
| 5       | test requestPermission granted     | Returns true when location permission is granted.                            | Validate successful permission request.                 | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts`    | Alex Friesen   | 2025-03-04  |
| 6       | test requestPermission denied      | Returns false when location permission is denied.                            | Validate correct handling of permission denial.         | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts`    | Alex Friesen   | 2025-03-04  |

### Tests for LocationData.compareLocations

| Test ID | Test Name                                       | Description                                                                                 | Purpose                                            | Status | Written By    | File                                        | Tested By     | Time       |
|---------|-------------------------------------------------|---------------------------------------------------------------------------------------------|----------------------------------------------------|--------|---------------|---------------------------------------------|---------------|------------|
| 159     | should return 0 for identical coords            | Validates that comparing identical coordinates returns 0.                                  | Confirm no distance between identical points.    | Passed | Alex Friesen  | `services/__tests__/LocationData.test.ts`   | Alex Friesen  | 2025-03-26 |
| 160     | calculates distance correctly                   | Validates that comparing [0, 0] and [0, 180] returns a value between 20014 km and 20016 km.    | Confirm accurate distance computation.           | Passed | Alex Friesen  | `services/__tests__/LocationData.test.ts`   | Alex Friesen  | 2025-03-26 |
| 161     | should throw error for out of range latitude    | Checks that an out of range latitude (ex. 100) throws an error.                             | Ensure proper input validation for latitude.       | Passed | Alex Friesen  | `services/__tests__/LocationData.test.ts`   | Alex Friesen  | 2025-03-26 |
| 162     | should throw error for out of range longitude   | Checks that an out of range longitude (ex. 200) throws an error.                            | Ensure proper input validation for longitude.      | Passed | Alex Friesen  | `services/__tests__/LocationData.test.ts`   | Alex Friesen  | 2025-03-26 |




#### useLocation hook
| Test ID | Test Name                                                        | Description                                                                                                           | Purpose                                                                 | Status  | Written By    | File                                         | Tested By      | Time         |
|---------|------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|---------|---------------|----------------------------------------------|----------------|-------------|
| 7       | location is enabled and returns a location                      | Verifies that when location is enabled, the hook returns a valid location.                                           | Validate successful location retrieval when services are enabled.       | Passed  | Alex Friesen | `hooks/__tests__/useLocation.test.ts`        | Alex Friesen   | 2025-03-04  |
| 8       | location is disabled, and request permission fails              | Verifies that when location is disabled and permission request fails, the hook returns an error ("location access disabled") and no location. | Ensure proper error handling when the service is disabled and permission fails. | Passed  | Alex Friesen | `hooks/__tests__/useLocation.test.ts`        | Alex Friesen   | 2025-03-04  |
| 9       | location is enabled and location returns an error               | Verifies that when location is enabled but retrieving the location throws an error, the hook returns the corresponding error message.            | Test error handling for location retrieval failures even when enabled.  | Passed  | Alex Friesen | `hooks/__tests__/useLocation.test.ts`        | Alex Friesen   | 2025-03-04  |
| 10      | location is disabled, but user enables it on request            | Verifies that if the initial check fails but the user enables location via a permission request, the hook returns a valid location ([42, -71]) with no error. | Ensure the hook correctly updates its state when permissions change.    | Passed  | Alex Friesen | `hooks/__tests__/useLocation.test.ts`        | Alex Friesen   | 2025-03-04  |
| 11      | location is disabled, request permission succeeds and location returns an error | Verifies that when location is initially disabled, permission is later granted, but the location retrieval fails (throwing an error), the hook returns that error. | Validate proper error reporting when permission is granted but retrieval fails. | Passed  | Alex Friesen | `hooks/__tests__/useLocation.test.ts`        | Alex Friesen   | 2025-03-04  |


---

## Tests for [Feature] Retrieve and store clinic data #12

### `ClinicData.storeClinics`
| Test ID | Test Name                   | Description                                                                            | Purpose                                              | Status  | Written By    | File                                           | Tested By      | Time         |
|---------|-----------------------------|----------------------------------------------------------------------------------------|------------------------------------------------------|---------|---------------|------------------------------------------------|----------------|-------------|
| 12      | test storeClinics success  | Verifies that storing clinics does not throw an error and saves the timestamp.         | Ensure correct storage and timestamp updating.       | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |

---

### `ClinicData.getClinics`
| Test ID | Test Name                               | Description                                                                     | Purpose                                                          | Status  | Written By    | File                                           | Tested By      | Time         |
|---------|-----------------------------------------|---------------------------------------------------------------------------------|------------------------------------------------------------------|---------|---------------|------------------------------------------------|----------------|-------------|
| 13      | test getClinics success                 | Returns a `ClinicArray` when data is available.                                | Validate successful retrieval of stored clinics.                 | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |
| 14      | test getClinics throws EmptyStorageError | Throws `EmptyStorageError` if no clinic data is stored.                         | Ensure proper error handling when there is no local clinic data. | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |

---

### `ClinicData.searchClinics`
| Test ID | Test Name                                                | Description                                                                 | Purpose                                                               | Status  | Written By    | File                                           | Tested By      | Time         |
|---------|----------------------------------------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------|---------|---------------|------------------------------------------------|----------------|-------------|
| 15      | test searchClinics returns valid matches (searchValue & column) | Returns matching clinics when valid search parameters are provided.         | Ensure proper SQL query and filtering based on column matching.       | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |
| 16      | test searchClinics returns valid matches (searchValue only)     | Returns matching clinics when only `searchValue` is provided.               | Validate search multiple text columns.                                 | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |
| 17      | test searchClinics empty storage                                | Throws `EmptyStorageError` when there is no clinic data.                    | Verify error handling in the absence of local data.                    | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |
| 18      | test searchClinics invalid column                               | Throws `InvalidArgumentError` if provided column is not valid.              | Ensure errors prevent invalid column params.                           | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |

---

### `ClinicData.getTimeStamp`
| Test ID | Test Name                     | Description                                                 | Purpose                                                 | Status  | Written By    | File                                           | Tested By      | Time         |
|---------|-------------------------------|-------------------------------------------------------------|---------------------------------------------------------|---------|---------------|------------------------------------------------|----------------|-------------|
| 19      | test getTimeStamp success     | Returns a valid Date object when timestamp exists.          | Confirm successful retrieval of stored timestamp.       | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |
| 20      | test getTimeStamp empty storage | Throws `EmptyStorageError` when no timestamp is found.       | Ensure error handling if timestamp is missing.          | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |

---

### `ClinicData.isValidTextColumn`
| Test ID | Test Name                     | Description                                      | Purpose                                               | Status  | Written By    | File                                           | Tested By      | Time         |
|---------|-------------------------------|--------------------------------------------------|-------------------------------------------------------|---------|---------------|------------------------------------------------|----------------|-------------|
| 21      | test isValidTextColumn true  | Returns true for a valid text column name.       | Verify function correctly identifies columns.         | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |
| 22      | test isValidTextColumn false | Returns false for an invalid column name.        | Ensure invalid column names are rejected.             | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |

---

### `ClinicData.getTextColumns`
| Test ID | Test Name                             | Description                                            | Purpose                                     | Status  | Written By    | File                                           | Tested By      | Time         |
|---------|---------------------------------------|--------------------------------------------------------|---------------------------------------------|---------|---------------|------------------------------------------------|----------------|-------------|
| 23      | test getTextColumns returns valid columns | Returns an array of valid text column names.           | Ensure text-column parsing logic is correct. | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |

---

### `ClinicData.isStorageEmpty`
| Test ID | Test Name                                  | Description                                                        | Purpose                                                | Status  | Written By    | File                                           | Tested By      | Time         |
|---------|--------------------------------------------|--------------------------------------------------------------------|--------------------------------------------------------|---------|---------------|------------------------------------------------|----------------|-------------|
| 24      | test isStorageEmpty true (no rows)         | Returns true when no clinic rows exist.                            | Confirm detection of empty db table.                  | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |
| 25      | test isStorageEmpty true (no timestamp)    | Returns true when timestamp is missing.                            | Validate missing timestamp means "storage empty".     | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |
| 26      | test isStorageEmpty false                  | Returns false when db has rows and timestamp.                      | Ensure it works when it is not empty.                 | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |

---

### `ClinicData.emptyStorage`
| Test ID | Test Name                        | Description                                        | Purpose                                                  | Status  | Written By    | File                                           | Tested By      | Time         |
|---------|----------------------------------|----------------------------------------------------|----------------------------------------------------------|---------|---------------|------------------------------------------------|----------------|-------------|
| 27      | test emptyStorage removes all data | Clears all clinic entries and timestamp.           | Ensure database and timestamp are properly cleared.      | Passed  | Alex Friesen | `services/__tests__/clinicDataServices.ts`      | Alex Friesen   | 2025-03-04  |

---

## Hook Tests: `useClinicData`
| Test ID | Test Name                                   | Description                                                                                        | Purpose                                                           | Status  | Written By    | File                                          | Tested By      | Time         |
|---------|---------------------------------------------|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|---------|---------------|-----------------------------------------------|----------------|-------------|
| 28      | test returns remote data if available       | Fetches remote data and updates local storage when empty.                                         | Validate successful remote retrieval.                             | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-04  |
| 29      | test fetch fails sets serverAccessFailed    | If fetch fails, sets `serverAccessFailed` to `true` and uses local data if available.             | Confirm it uses local data.                                       | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-04  |
| 30      | test fetch returns not ok sets serverAccessFailed | If response is not in the 200s, sets `serverAccessFailed` to `true`.                                   | Ensure handling of non-OK status codes.                           | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-04  |
| 31      | test no URL provided skips fetching         | Does not fetch remote data if `url` is not provided.                                              | Verify skipping of unnecessary network requests.                  | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   |             |
| 32      | test searches with searchValue only         | Calls `searchClinics(searchValue)`.                                                               | Validate query execution.                                         | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-04  |
| 33      | test searches with searchValue and column   | Calls `searchClinics(searchValue, searchColumn)`.                                                 | Verify searching with specific column filter.                     | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-04  |
| 34      | test calls getClinics if no search criteria | Calls `getClinics` if no `searchValue` or `searchColumn`.                                         | Ensure default retrieval logic.                                   | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-04  |
| 35      | test handles error from clinicService       | If `getClinics` throws, sets `error`.                                                             | Confirm error handling in service failures.                       | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-04  |
| 36      | test stores remote if remote is more recent | If fetched remote data is newer, calls `storeClinics`.                                            | Ensure local storage is updated only when needed.                 | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-04  |
| 37      | test skips storing remote if local is more recent | If local data is newer, does not store remote data.                                               | Validate that local data remains unchanged.                       | Passed  | Alex Friesen | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-04  |
| 163      | test sorts clinics by distance when location is available  | Clinics are sorted by distance from the user when location is available.                                | Verify correct sorting (invalid coordinates go last).               | Passed  | Alex Friesen  | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-26   |
| 164      | test does not sort clinics if location services are disabled | Clinics remain in original order when location access is disabled.                                     | Ensure sorting is skipped if location services fail.                | Passed  | Alex Friesen  | `hooks/__tests__/clinicData.test.ts`          | Alex Friesen   | 2025-03-26   |

---

## `base-entity.test.ts`

### `BaseEntity.verifyPrototype`
| Test ID | Test Name                                     | Description                                                       | Purpose                                                           | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|-----------------------------------------------|-------------------------------------------------------------------|-------------------------------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 38      | test with undefined _columns                  | Throws `InvalidEntityError` if `_columns` is undefined.           | Verify that entity definition fails without `_columns`.           | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 39      | test with undefined _primaryKey               | Throws `InvalidEntityError` if `_primaryKey` is undefined.        | Validate that entity must define a primary key.                   | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 40      | test with undefined _tableName                | Throws `InvalidEntityError` if `_tableName` is undefined.         | Confirm that an entity must specify a table name.                 | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 41      | test with all columns defined                 | Does not throw if `_columns`, `_primaryKey`, `_tableName` are valid. | Ensure `verifyPrototype` succeeds for a well-defined entity.      | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |

---

### `BaseEntity.save`
| Test ID | Test Name                                               | Description                                                                 | Purpose                                                                     | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|---------------------------------------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 42      | test insert with string column                         | Inserts a record with a string column and auto-increments primary key if needed. | Validate correct `INSERT` logic for string fields.                          | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 43      | test insert with list column                           | Inserts a record with an array/list column (serialized as JSON).           | Confirm list columns are handled and stored properly.                       | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 44      | test insert with user defined primary key              | Inserts a record when the primary key is explicitly set by the user.       | Verify correct handling of custom primary keys.                             | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 45      | test update of existing record                         | Updates an existing record if a matching primary key already exists in db. | Ensure `UPDATE` logic is triggered when recordExists = 1.                   | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 46      | test saving entity with non-nullable column undefined  | Throws `InvalidEntityError` if a required field is `undefined`.            | Validate enforcement of non nullable constraints.                           | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |

---

### `BaseEntity.convertToObj`
| Test ID | Test Name                                                         | Description                                                                                  | Purpose                                                                     | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|-------------------------------------------------------------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 47      | test with simple object                                          | Converts a basic query result into entity instances.                                         | Confirm basic mapping from raw db rows to objects.                          | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 48      | should throw an error if queryResult does not match structure    | Throws `InvalidEntityError` if columns in db row do not match expected properties.           | Validate structural requirements for conversion.                            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 49      | stores arrays correctly                                          | Correctly converts json array columns into arrays.                                           | Confirm that list columns are built properly.                               | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 50      | should return an empty array if queryResult is empty            | Returns `[]` when no rows are retrieved.                                                    | Ensure graceful handling of empty query results.                            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 51      | should handle multiple rows correctly                            | Properly maps all returned rows into an array of entity instances.                           | Confirm that multiple rows are mapped into multiple objects.                | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |

---

### `BaseEntity.find`
| Test ID | Test Name              | Description                                                                                  | Purpose                                                 | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|------------------------|----------------------------------------------------------------------------------------------|---------------------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 52      | test with list column | Retrieves rows containing arrays (stored as json strings) and converts them to arrays.       | Ensure arrays are converted.                            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 53      | test with string column | Retrieves rows containing string columns.                                                   | Validate string fields are mapped correctly.           | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 54      | test with number columns | Retrieves rows containing number columns.                                                  | Confirm number fields are mapped correctly.            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 55      | test with nullable columns | Retrieves rows containing nullable columns.                                               | Verify handling of `null` and non-null fields.         | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 56      | test with empty result   | Returns an empty array when there are no matching rows in db.                               | Ensure it handles zero matching records correctly.     | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |

---

### `BaseEntity.queryObjs`
| Test ID | Test Name                                                        | Description                                                                             | Purpose                                                       | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|------------------------------------------------------------------|-----------------------------------------------------------------------------------------|---------------------------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 57      | should replace $table and return entity objects                 | Replaces `$table` in the query with the actual table name and returns objects.          | Validate $table replacement and object conversion.            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 58      | should return an empty array if no rows match                   | Returns an empty array when the query has no rows.                                      | Check that an empty result returns an empty array.            | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 59      | should pass multiple parameters correctly                       | Passes all parameters to the query and returns matching records.                        | Confirm correct replacement of multiple query parameters.     | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 60      | should throw InvalidEntityError if prototype is missing a table name | Throws if `_tableName` is undefined.                                                   | Ensure an entity cannot query without a table name.           | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |

---

### `BaseEntity.query`
| Test ID | Test Name                                                    | Description                                                | Purpose                                                     | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|--------------------------------------------------------------|------------------------------------------------------------|-------------------------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 61      | should replace $table and return result from the database    | Replaces `$table` and returns raw db rows.                | Validate dynamic table substitution for raw queries.        | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 62      | should handle no matching rows and return an empty array     | Returns `[]` if no records match.                          | Confirm empty results do not cause errors.                  | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 63      | should pass multiple parameters and return data              | Passes all parameters to the query and returns matching records. | Verify proper parameter replacement.                         | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 64      | should throw InvalidEntityError if prototype is not complete | Throws if `_tableName` is undefined.                      | Ensure an entity cannot query without a table name.          | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |

---

### `BaseEntity.count`
| Test ID | Test Name                                                | Description                                                    | Purpose                                       | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|----------------------------------------------------------|----------------------------------------------------------------|-----------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 65      | should return the correct count when the table has records | Returns the number of records in the table if any.           | Validate that `COUNT(*)` queries work.        | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 66      | should return 0 when the table is empty                  | Returns 0 if there are no records.                            | Ensure `COUNT(*)` = 0 for empty tables.       | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 67      | should throw InvalidEntityError if the prototype is not defined | Throws if `_tableName` is undefined.                         | Confirm table name is required to count rows. | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |

---

### `BaseEntity.clear`
| Test ID | Test Name                                   | Description                                   | Purpose                                                           | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|---------------------------------------------|-----------------------------------------------|-------------------------------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 68      | should delete all records from the table    | Uses `DELETE FROM <table>` to remove all rows. | Validate that the table is cleared as requested.                  | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 69      | should throw an error if _tableName is undefined | Throws `InvalidEntityError` if `_tableName` is missing. | Confirm that incomplete entities return descriptive errors.       | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |

---

### `BaseEntity.getColumns`
| Test ID | Test Name                                                       | Description                                                        | Purpose                                                | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|-----------------------------------------------------------------|--------------------------------------------------------------------|--------------------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 70      | should return a list of column names                           | Returns an array reflecting the entity’s `_columns` definition.    | Ensure entity column metadata is accessible.           | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 71      | should return an empty array when there are no columns         | Returns `[]` if `_columns` is empty.                               | Validate that an entity can have no columns.           | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |
| 72      | should throw InvalidEntityError if the prototype is not defined | Throws if `_tableName` or `_columns` is undefined.                 | Confirm valid entity definition is required.           | Passed  | Alex Friesen | `myorm/__tests__/base-entity.test.ts`            | Alex Friesen   | 2025-03-04  |

---

## `decorators.test.ts`

### `@Entity`
| Test ID | Test Name                                                      | Description                                                                   | Purpose                                                              | Status  | Written By    | File                                        | Tested By      | Time         |
|---------|----------------------------------------------------------------|-------------------------------------------------------------------------------|----------------------------------------------------------------------|---------|---------------|---------------------------------------------|----------------|-------------|
| 73      | Test with one primary column                                   | Creates table with single primary column using `AUTOINCREMENT`.              | Validate entity definition with one primary field.                  | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 74      | Test with primary column and other columns                     | Creates table with primary column plus additional text/list columns.         | Ensure multiple columns are generated correctly.                      | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 75      | Test with no columns defined                                   | Throws `InvalidEntityError` if no columns exist.                             | Validate that at least one column (a primary key) is required.        | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 76      | Test with multiple primary keys defined                        | Throws `InvalidEntityError` if more than one primary key is flagged.         | Ensure only one primary column can exist.                             | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 77      | Test immutable entity with different fields (should drop table) | Drops the existing table if the schema has changed (fields differ) under `immutable`. | Confirm schema change triggers table recreation in immutable mode. | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 78      | Test immutable entity with matching fields (should not drop table) | Skips dropping table if the schema matches exactly in `immutable` mode.          | Verify unchanged schema remains intact.                               | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |

---

### `@Column`, `@PrimaryGeneratedColumn`, and `@List`
| Test ID | Test Name                                           | Description                                                                    | Purpose                                                       | Status  | Written By    | File                                        | Tested By      | Time         |
|---------|-----------------------------------------------------|--------------------------------------------------------------------------------|---------------------------------------------------------------|---------|---------------|---------------------------------------------|----------------|-------------|
| 79      | test with text column                               | Defines a `TEXT` column using `@Column({ tsType: String })`.                   | Validate text column metadata is registered.                  | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 80      | throws error when neither tsType nor type is provided | Throws `InvalidEntityError` if `@Column` lacks a type specification.           | Ensure columns must have an explicit type.                    | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 81      | test with primary column                            | Declares a column as primary when `isPrimary = true`.                          | Confirm a primary key can be identified via `@Column`.        | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 82      | test with @PrimaryGeneratedColumn                   | Automatically sets `INTEGER PRIMARY KEY AUTOINCREMENT`.                        | Verify special decorator for auto-increment primary keys.     | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 83      | test with list column                               | Declares a column as a list (JSON-serialized) when `isList = true`.            | Confirm array columns are recognized and stored as json.      | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 84      | test with @List                                     | Similar to `@Column({ isList: true })`, sets a column to store an array using json. | Validate convenience decorator for lists.                 | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 85      | test with nullable column                           | Allows `NULL` in column definitions when `isNullable = true`.                  | Ensure optional/nullable columns are properly declared.        | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |
| 86      | test with custom name                               | Uses a custom column name in db by specifying `name: "custom_id"`.             | Confirm custom naming works for db columns.                   | Passed  | Alex Friesen | `myorm/__tests__/decorators.test.ts`        | Alex Friesen   | 2025-03-04  |

---

### Unit Tests for [Feature] Search Bar #24

| Test ID | Test Name                              | Description                                                                                                  | Purpose                                                               | Status  | Written By    | File                                              | Tested By      | Time         |
|---------|----------------------------------------|--------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|---------|---------------|---------------------------------------------------|----------------|-------------|
| 87      | renders placeholder                    | Renders the SearchBar component and checks for the placeholder text "Custom".                                | Confirm that the component displays the correct placeholder.          | Failed  | Alex Friesen | `components/__tests__/search-bar.test.tsx`       | Alex Friesen   | 2025-03-04  |
| 88      | calls onChangeText when text changes   | Simulates a text change event and verifies that onChangeText is called with the correct value "Hello".        | Verify that the onChangeText works correctly.                         | Failed  | Alex Friesen | `components/__tests__/search-bar.test.tsx`       | Alex Friesen   | 2025-03-04  |
| 89      | calls onSubmitEditing with current text | Simulates submitting the SearchBar input and checks that onSubmitEditing is called with "SubmitTest".         | Confirm that onSubmitEditing receives the correct text.               | Failed  | Alex Friesen | `components/__tests__/search-bar.test.tsx`       | Alex Friesen   | 2025-03-04  |
| 90      | usesc value                            | Checks that the SearchBar component correctly displays the provided value "ProvidedValue".                    | Verify that the component properly uses the given value.              | Failed  | Alex Friesen | `components/__tests__/search-bar.test.tsx`       | Alex Friesen   | 2025-03-04  |

---

#### iVaccineData Tests

| Test ID | Test Name                    | Description                                                         | Purpose                                       | Status  | Written By | File                                                   |
|---------|------------------------------|---------------------------------------------------------------------|-----------------------------------------------|---------|-----------|--------------------------------------------------------|
| 91      | downloadVaccinePDF          | Verifies the method that downloads a vaccine PDF.                   | Should download a vaccine PDF                 | Passed  | Nan Shan   | `interface/__tests__/iVaccineData.test.ts`            |
| 92      | compareExternalPDFs         | Verifies the method that compares external PDFs.                    | Should compare external PDFs                  | Passed  | Nan Shan   | `interface/__tests__/iVaccineData.test.ts`            |
| 93      | updateLocalPDFFilenames     | Verifies the method that updates local PDF filenames.               | Should update local PDF filenames            | Passed  | Nan Shan   | `interface/__tests__/iVaccineData.test.ts`            |
| 94      | storeVaccineListLocal       | Verifies the method that stores the vaccine list locally.           | Should store vaccine list locally            | Passed  | Nan Shan   | `interface/__tests__/iVaccineData.test.ts`            |
| 95      | storeVaccineListVersionLocal | Verifies the method that stores the vaccine list version locally.   | Should store vaccine list version locally    | Passed  | Nan Shan   | `interface/__tests__/iVaccineData.test.ts`            |
| 96      | getVaccineListVersionLocal  | Verifies the method that fetches the local version of the vaccine list. | Should get the local version of the vaccine list | Passed  | Nan Shan   | `interface/__tests__/iVaccineData.test.ts`            |
| 97      | getVaccineListRemote        | Verifies the method that fetches the vaccine list from remote.      | Should get the vaccine list from remote      | Passed  | Nan Shan   | `interface/__tests__/iVaccineData.test.ts`            |
| 98      | vaccineQuery                | Verifies the method that queries vaccines.                          | Should query vaccines                         | Passed  | Nan Shan   | `interface/__tests__/iVaccineData.test.ts`            |

---

#### vaccineDataServiceAddition Tests

| Test ID | Test Name                              | Description                                                                                                  | Purpose                                         | Status  | Written By | File                                                                  |
|---------|----------------------------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------|---------|-----------|-----------------------------------------------------------------------|
| 99      | test get remote vaccine list version   | Retrieves the remote vaccine list version                                                                    | Should get the correct remote version           | Failed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 100     | test get vaccine list remote           | Retrieves the remote vaccine list                                                                            | Should get the correct remote vaccine list      | Failed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 101     | test store vaccine list locally        | Stores the vaccine list locally                                                                              | Should store the vaccine list correctly         | Passed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 102     | test compare external PDFs             | Compares external PDFs                                                                                       | Should get correct comparison result            | Failed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 103     | test get local PDF filenames           | Retrieves local PDF filenames                                                                                | Should return the local PDF filenames correctly | Failed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 104     | test update local PDF filenames        | Updates local PDF filenames with product ID, English filename, and French filename                           | Should update the PDF filenames correctly       | Failed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 105     | test get vaccine sheets in English     | Retrieves vaccine sheets in English                                                                          | Should return vaccine sheets in English         | Passed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 106     | test store vaccine list version locally | Stores the vaccine list version locally                                                                      | Should store version correctly                  | Passed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 107     | test get vaccine list version locally  | Retrieves the local vaccine list version                                                                     | Should get the correct local version            | Passed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 108     | test handle missing local vaccine list version | Handles missing local vaccine list version                                                                 | Should handle missing local vaccine list version| Passed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 109     | test download vaccine PDF              | Downloads a vaccine PDF with product and format IDs                                                          | Should return the file URI                       | Failed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              |
| 110     | test handle download vaccine PDF failure | Handles download vaccine PDF failure                                                                         | Should handle download vaccine PDF failure      | Failed  | Nan Shan   | `services/__tests__/vaccineDataServiceAddition.test.ts`              

### `VaccineDataService.vaccineQuery()`
| Test ID | Test Name                                                | Description                                                                  | Purpose                                                                          | Status  | Written By       | File                                                         | Tested By         | Time         |
|---------|----------------------------------------------------------|------------------------------------------------------------------------------|----------------------------------------------------------------------------------|---------|------------------|--------------------------------------------------------------|-------------------|-------------|
| 141     | should return vaccines matching the search input       | Queries for a vaccine by name and expects a match                              | Ensures vaccine queries return correct results                      | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 142     | should return everything when no input is provided      | Queries with no input and expects all vaccines to be returned                  | Ensures default behavior returns all vaccines                       | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 143     | should return vaccines matching search input with a specific column | Queries for vaccines using a specific column                                  | Ensures search works in different fields                            | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 144     | should return vaccines sorted by starting date (desc)   | Queries for vaccines sorted by starting date in descending order               | Ensures sorting works correctly                                     | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 145     | should return no vaccines if no match is found         | Queries with an invalid vaccine name                                          | Ensures query handles no results gracefully                        | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 146     | should return vaccines when searching in French        | Queries in French for vaccines                                                | Ensures multi-language support                                     | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 147     | should be case insensitive for vaccine name search      | Queries with lowercase input                                                  | Ensures case insensitivity                                         | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 148     | should support partial matching of vaccine names        | Queries with a partial vaccine name                                           | Ensures partial matches are supported                              | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 149     | should return vaccines ordered alphabetically (asc)     | Queries for vaccines sorted alphabetically                                    | Ensures sorting works correctly (A-Z)                              | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 150     | should return vaccines ordered alphabetically (desc)    | Queries for vaccines sorted in reverse alphabetical order                     | Ensures sorting works correctly (Z-A)                              | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 151     | should return vaccines ordered by starting date (asc)   | Queries for vaccines sorted by starting date in ascending order               | Ensures sorting works correctly                                    | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 152     | should return results when searching by associated diseases in French | Queries in French using associated diseases field                           | Ensures multi-language field queries work                          | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 153     | should return no results if language is mismatched     | Queries in English for a French-only term                                    | Ensures language separation is respected                           | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 154     | should return results for partial disease names        | Queries using a partial match on associated diseases                         | Ensures partial matches work in different fields                   | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |
| 155     | should return vaccines when searching for case-insensitive input | Queries with a lowercase disease name                                      | Ensures case insensitivity in field-based queries                  | Passed  | Conner Hnatiuk   | `services/__tests__/vaccineDataService-testdb.test.ts`      | Conner Hnatiuk   | 2025-03-23  |

---

## vaccineDataController Tests

#### `VaccineDataController.updateVaccines()`
| Test ID | Test Name                                                | Description                                                                  | Purpose                                                                          | Status  | Written By       | File                                                         | Tested By         | Time         |
|---------|----------------------------------------------------------|------------------------------------------------------------------------------|----------------------------------------------------------------------------------|---------|------------------|--------------------------------------------------------------|-------------------|-------------|
| 111     | should update 1 vaccine successfully                     | Updates a single vaccine pdf, expects it to be successful.                   | Ensure a single vaccine updates correctly                                        | Passed  | Conner Hnatiuk   | `controllers/__tests__/vaccineDataController.test.ts`         | Conner Hnatiuk   | 2025-03-08  |
| 112     | should update 10 vaccines successful                     | Updates a 10 vaccine pdfs, expects it to be successful.                      | Ensure multiple vaccines update correctly                                        | Passed  | Conner Hnatiuk   | `controllers/__tests__/vaccineDataController.test.ts`         | Conner Hnatiuk   | 2025-03-08  |
| 113     | should fail to update 10 vaccines gracefully            | Fails to update 10 tests                                                    | Ensure multiple vaccines can fail gracefully                                     | Passed  | Conner Hnatiuk   | `controllers/__tests__/vaccineDataController.test.ts`         | Conner Hnatiuk   | 2025-03-08  |
| 114     | should fail to update 5 vaccines gracefully and succeed updating 5 vaccines | Updates 5 vaccines and fails 5 update                                      | Ensure that multiple can fail while still allowing for others to succeed          | Passed  | Conner Hnatiuk   | `controllers/__tests__/vaccineDataController.test.ts`         | Conner Hnatiuk   | 2025-03-08  |
| 115     | Should fail to update 1 vaccine and fail gracefully      | Failes to update 1 vaccine                                                  | Ensures the update fails gracefully and doesn't crash                             | Passed  | Conner Hnatiuk   | `controllers/__tests__/vaccineDataController.test.ts`         | Conner Hnatiuk   | 2025-03-08  |
| 116     | Should fail to update the second PDF but update the first one successfully | One vaccine updates but the second one doesn't                             | Ensures that one updates even though another fails                                | Passed  | Conner Hnatiuk   | `controllers/__tests__/vaccineDataController.test.ts`         | Conner Hnatiuk   | 2025-03-08  |

#### `VaccineDataController.vaccineListUpToDate()`
| Test ID | Test Name                                                           | Description                                                                                 | Purpose                                                                                     | Status  | Written By     | File                                                         | Tested By       | Time         |
|---------|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|---------|---------------|--------------------------------------------------------------|-----------------|-------------|
| 117     | should return false indicating vaccine list out of date            | Checks what happens as the local version is out of date                                    | Ensures that false is recieved when local version is out of date                            | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts`         | Conner Hnatiuk | 2025-03-08  |
| 118     | should return true indicating vaccine list is up to date           | Checks what happens as the local version is up to date                                     | Ensures that true is recieved when local version is up to date                              | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts`         | Conner Hnatiuk | 2025-03-08  |
| 119     | should throw error, the remote version number is less than local   | Checks what happens as the local version is newer than the remote                          | Ensures that an error is thrown when local is newer than remote, should not be the case     | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController.test.ts`         | Conner Hnatiuk | 2025-03-08  |

#### `VaccineDataController.searchVaccines()`
| Test ID | Test Name                                                           | Description                                                                                 | Purpose                                                                                     | Status  | Written By     | File                                                         | Tested By       | Time         |
|---------|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|---------|---------------|--------------------------------------------------------------|-----------------|-------------|
| 137     | should return vaccines matching the search input   | Checks what happens when the search is given an input                          | Ensures that the proper values are returned    | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController-testdb.test.ts`         | Conner Hnatiuk | 2025-03-23  |
| 138     | should return everthing with no input   | Checks what happens when the search is given no input                          | Ensures that the proper values are returned    | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController-testdb.test.ts`         | Conner Hnatiuk | 2025-03-23  |
| 139     | should return vaccines matching the search input with a specific field   | Checks what happens when the search is given an input with a field                          | Ensures that the proper values are returned    | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController-testdb.test.ts`         | Conner Hnatiuk | 2025-03-23  |
| 140     | should return vaccines with matching disease   | Checks what happens when the search is by disease                      | Ensures that the proper values are returned    | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController-testdb.test.ts`         | Conner Hnatiuk | 2025-03-23  |
| 141     | should return no vaccines if no match is found   | Checks what happens when the search is given a value with no match                        | Ensures that the proper values are returned    | Passed  | Conner Hnatiuk | `controllers/__tests__/vaccineDataController-testdb.test.ts`         | Conner Hnatiuk | 2025-03-23  |

## MapEmbed Component
| Test ID | Test Name                                           | Description                                                                              | Purpose                                                                                     | Status | Written By    | File                                   | Tested By     | Time        |
|---------|-----------------------------------------------------|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------|---------------|----------------------------------------|---------------|-------------|
| 128     | throws error when no location is provided           | Checks that an error is thrown when no location is provided                              | Ensures proper error handling for missing location data                                     | Passed | Alex Friesen  | `components/__tests__/map.test.tsx`    | Alex Friesen  | 2025-03-13  |
| 129     | renders correctly with name and address            | Verifies that the HTML contains the correct URL     | Ensures URL generation works with name/address input               | Passed | Alex Friesen  | `components/__tests__/map.test.tsx`    | Alex Friesen  | 2025-03-13  |
| 130     | renders correctly with latitude and longitude       | Verifies that the HTML contains the correct URL when given a latitude and longatude| Ensures URL generation works with coordinates                                  | Passed | Alex Friesen  | `components/__tests__/map.test.tsx`    | Alex Friesen  | 2025-03-13  |



---

## Integration Tests

### vaccineDataController Tests (deprecated due to implementation changes)
| Test ID | Test Name                                         | Description                                                                                                                                 | Purpose                                                                                             | Status  | Written By   | File                                                          |
|---------|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|---------|-------------|---------------------------------------------------------------|
| 120     | should return true if vaccine list is updated     | checks if the vaccine list is updated successfully or not (also checks if vaccineListUpToDate and updateVaccineList functions are called)   | should return true to ensure the vaccine list is updated correctly after getting the data and updating the list of vaccines              | Failed  | Udhav Walia | `controllers/__tests_/vaccineDatacontroller.test.ts`          |
| 121     | Should handle errors in the updateVaccines        | To check if the error was logged correctly in logger.error                                                                                  | The error is logged and the method returns true                                                     | Passed  | Udhav Walia | `controllers/__tests__/vaccineDataController.test.ts`         |
| 122     | Should check if vaccine list is up to date        | Checks if the vaccineListUpToDate works correctly                                                                                           | Should return false as both the versions are different and list is not up to date                   | Passed  | Udhav Walia | `controllers/__tests__/vaccineDataController.test.ts`         |

---

### Smoke/System Tests

| Test ID | Test Name                | Description                                                                                                   | Purpose                                                                                       | Status  | Written By    | File                                         | Tested By      | Time         |
|---------|--------------------------|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|---------|---------------|----------------------------------------------|----------------|-------------|
| 123     | Smoke Test: Clinic Info  | Launches the app, taps on "Clinic Information", and asserts that an element with the word `clinic` is visible. | Verify the Clinic Information screen is accessible and displays correct info.                 | Passed  | Alex Friesen | maestro/smoke-tests/clinic-info.yaml         | Alex Friesen   | 2025-03-04  |
| 124     | Smoke Test: Home         | Launches the app and asserts that "Clinic Information" and "Vaccine Info" are visible.                         | Verify that the home screen displays Clinic Information and Vaccine Info.                     | Passed  | Alex Friesen | maestro/smoke-tests/home.yaml                | Alex Friesen   | 2025-03-04  |
| 125     | Smoke Test: Vaccine Info | Launches the app, taps on "Vaccine Info", and asserts that the characters `flu` is visible.                    | Verify the Vaccine Info screen is accessible and displays flu information.                    | Passed  | Alex Friesen | maestro/smoke-tests/vaccine-info.yaml        | Alex Friesen   | 2025-03-04  |

### System Tests

| Test ID | Test Name                  | Description                                                                                                                    | Purpose                                                                  | Status  | Written By    | File                                 | Tested By      | Time         |
|---------|----------------------------|-------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|---------|---------------|---------------------------------------|----------------|-------------|
| 126     | System Test: Search Clinics | Launches the app, navigates to Clinic Information, searches for "Swift Current", and verifies the search result is visible.  | Verify that the search functionality works correctly for clinics.       | Passed  | Alex Friesen | maestro/search-clinics.yaml          | Alex Friesen   | 2025-03-04  |
| 127 | System Test: system-test.yaml | Launches the app, checks all the buttons are visible on the screen homepage , tapsonn Clinic-info button and checks if the search bar and the clinic centre are available, Tests the search bar for clinic info and checks if the centre narrows down according to search and goes back to homepage, goes to vaccine-info page and checks if everything is visible on the page and tests the search functionality for vaccine info list and goes back to homepage.| Ensures the system works perfectly including the search functionality and the display of clinic and vaccine lists. | Passed  | Udhav Walia | maestro/system-tests/system-test.yaml | Udhav Walia | 2025-03-09 |
| 127     | System Test: system-test.yaml      | Launches the app, checks that all homepage buttons are visible, taps the Clinic-info button, verifies the search bar and clinic centre, tests search functionality for both clinic and vaccine info, and returns to the homepage. | Ensures the system works perfectly including search functionality and display of clinic and vaccine lists. | Passed  | Alex Friesen | maestro/system-tests/system-test.yaml | Alex Friesen | 2025-03-22 |
| 131     | System Test: View Clinic by Address | Launches the app, navigates to Clinic Info, taps on Search, inputs "gama medical center", taps on the matching result, and verifies that clinic details are visible. | Verify that searching by clinic address returns the correct results.      | Passed | Alex Friesen | maestro/view-clinic-by-addr.yml        | Alex Friesen | 2025-03-22 |
| 132     | System Test: View Clinic by City    | Launches the app, navigates to Clinic Info, taps on Search, inputs "Swift Current", taps on the matching result, and verifies that clinic details are visible. | Verify that searching by clinic city returns the correct results.         | Passed | Alex Friesen | maestro/view-clinic-by-city.yml        | Alex Friesen | 2025-03-22 |
| 133     | System Test: View Clinic by Name    | Launches the app, navigates to Clinic Info, taps on Search, inputs "Abderdeen", taps on the matching result, and verifies that clinic details are visible. | Verify that searching by clinic name returns the correct results.         | Passed | Alex Friesen | maestro/view-clinic-by-name.yml        | Alex Friesen | 2025-03-22 |
|156 | System Test: Search Vaccines | launches the app, navigates to vaccine-info, taps on search, input a vaccine name listed  and makes sure that vaccine name is visible | Verifies the search functionality for vaccines list | Passed | Udhav Walia | maestro/search-vaccines.yaml | Udhav Walia | 2025-03-23 | 
|157 | System Test: Vaccine Pdfs | launches the app, navigates to vaccine-info, taps on vaccine "Rotavirus", taps on "Rotavirus", and makes sure that vaccine's pdf is listed under the vaccine name and it displays the information" | Verifies that the vaccine pdf for each vaccine is displayed under that vaccine name | Passed | Udhav Walia | maestro/vaccines-pdfs.yaml | Udhav Walia | 2025-03-23 | 
|158 | System Test: system-test.yaml| Updated the system test according to the new working of the system. Launches the app, checks all the buttons are visible on the screen homepage , taps on Clinic-info button and checks if the search bar and the clinic centre are available, Tests the search bar for clinic info and checks if the centre narrows down according to search and goes back to homepage, goes to vaccine-info page and checks if everything is visible on the page and tests the search functionality for vaccine info list and goes back to homepage. taps on the vaccine info, taps on the vaccine list and check the pdf is being displayed for the particular vaccine, goes back taps on clinic info, taps on clinic centre and checks that the information such as Contact Info, Vaccination Services , Hours of operations is being listed in the centre and scrolls down and taps on view larger map to see if we get directed to the google maps and shows the location for that particular clinic on map | Ensures the proper functionality and working of the system | Passed | Udhav Walia | maestro/system-tests/system-test.yaml | Udhav Walia | 2025-03-23 |  










