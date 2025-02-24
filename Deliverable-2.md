**Testing Overview**:

Testing Scope:
 - Backend components including databases, services , hooks.

Exclusion:
 - Frontend testing, UI testing, non-backend testing.

Test Type:
 - Focusing on integration, performance and functional testing of backend.


**Testing Objective**:

 - Verifying the functionality of backend services - the databases and logic.

 - Testing the performance, scalability and local handling capability of backend.

 - Validate error handling scenarios.


**Testing Strategy**:

 Functional Testing:
  - Unit Testing - Testing the individual functions and methods of backend services and validating they are correct.
  - Database Testing - Testing the integrity and the correctness of the data stored in the database.
  - Validating proper execution of backend rules.

 Performance Testing:
  - Loading Testing - Testing the backend under few and high loads (with large number of requests).

 Database Testing:
  - Ensuring the correct data storage and retrieval along with consistency.
  - Testing efficiency of the database queries(Sqlite) and its performance.
  - Testing the data restoring and is updated correctly in the database. 

 Error Handling:
  - Ensuring that proper and consistent error codes are returned. Verifying error logs.

 Integration Testing:
  - Testing interactions with in the backend components - services, databases.
  - Testing multiple functions at a time and ensuring they work and execute correctly.


**Test Cases and Test Scripts**:

 - Detailed test cases and scripts for the functions that defines the inputs, actions and expected results.

**Test Reports**:

 - Test execution results which includes pass and failed tests, logs.

Tools For Testing - Jest (typescript files) for the testing of the functions. 