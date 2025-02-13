[md table generator](https://tablesgenerator.com/markdown_tables)

# Deliverable 2


## Unit tests

### Tests for [Feature] Location Data #14

#### LocationData.isEnabled
<table border="1" cellspacing="0" cellpadding="4">
  <thead>
    <tr>
      <th>Test Name</th>
      <th>Description</th>
      <th>Purpose</th>
      <th>Status</th>
      <th>Written By</th>
      <th>File</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>test isEnabled true</td>
      <td>Verifies that <code>isEnabled()</code> returns true when location services are enabled.</td>
      <td>Confirm correct behaviour when services are available.</td>
      <td>Passed</td>
      <td>Alex Friesen</td>
      <td>services/__tests__/LocationData.test.ts</td>
    </tr>
    <tr>
      <td>test isEnabled false</td>
      <td>Verifies that <code>isEnabled()</code> returns false when location services are disabled.</td>
      <td>Confirm correct behaviour when services are not available.</td>
      <td>Passed</td>
      <td>Alex Friesen</td>
      <td>services/__tests__/LocationData.test.ts</td>
    </tr>
  </tbody>



#### Location.getLocation
| Test Name                   | Description                                                                 | Purpose                                                        | Status  | Written By | File                 |
|-----------------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------|---------|------------|----------------------|
| test getLocation success    | Returns user’s coordinates when a valid last known location is available.   | Validate retrieval of location data.                           | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts` |
| test getLocation failure    | Throws a `LocationAccessError` when last known location is unavailable.             | Ensure proper error handling when location data is inaccessible. | Passed  | Alex Friesen | `services/__tests__/LocationData.test.ts` |


#### LocationData.requestPermission
| Test Name                          | Description                                                          | Purpose                                                     | Status  | Written By | File                 |
|------------------------------------|----------------------------------------------------------------------|-------------------------------------------------------------|---------|------------|----------------------|
| test requestPermission granted     | Returns true when location permission is granted.                    | Validate successful permission request.                     | Passed  | Alex Friesen   | `services/__tests__/LocationData.test.ts` |
| test requestPermission denied      | Returns false when location permission is denied.                    | Validate correct handling of permission denial.             | Passed  | Alex Friesen   | `services/__tests__/LocationData.test.ts` |

#### useLocation hook
| Test Name                                                                  | Description                                                                                  | Purpose                                                               | Status  | Written By | File                 |
|----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|---------|------------|----------------------|
| location is enabled and returns a location                                 | Verifies that when location is enabled, the hook returns a valid location. | Validate successful location retrieval when services are enabled.     | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  |
| location is disabled, and request permission fails                         | Verifies that when location is disabled and permission request fails, the hook returns an error ("location access disabled") and no location. | Ensure proper error handling when the service is disabled and permission fails. | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  |
| location is enabled and location returns an error                          | Verifies that when location is enabled but retrieving the location throws an error, the hook returns the corresponding error message. | Test error handling for location retrieval failures even when enabled. | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  |
| location is disabled, but user enables it on request                       | Verifies that if the initial check fails but the user enables location via a permission request, the hook returns a valid location ([42, -71]) with no error. | Ensure the hook correctly updates its state when permissions change.  | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  |
| location is disabled, request permission succeeds and location returns an error | Verifies that when location is initially disabled, permission is later granted, but the location retrieval fails (throwing an error), the hook returns that error. | Validate proper error reporting when permission is granted but retrieval fails. | Passed  | Alex Friesen   | `hooks/__tests__/useLocation.test.ts`  |


## System tests

### Tests for ____
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|
| Data 2   | Data 3   | Data 1   | Data 1   | Data 1   | Data 1   |
| Data 5   | Data 6   | Data 4   | Data 4   | Data 4   | Data 1   |
| Data 8   | Data 9   | Data 7   | Data 7   | Data 7   | Data 1   |


## UI Tests
### Tests for ____
| Test Name             | Description                                                            | Purpose                                                | Status  | Written By | File                 |
|-----------------------|------------------------------------------------------------------------|--------------------------------------------------------|---------|------------|----------------------|
| Data 2   | Data 3   | Data 1   | Data 1   | Data 1   | Data 1   |
| Data 5   | Data 6   | Data 4   | Data 4   | Data 4   | Data 1   |
| Data 8   | Data 9   | Data 7   | Data 7   | Data 7   | Data 1   |



...