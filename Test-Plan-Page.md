Welcome to the term-project-2025-team-3 wiki!

# Deliverable 1:

Testing for Home Page: When running the folder on editor, the homepage opens without any error and displays the correct information as desired. Ensure that there are five different buttons setup on the homepage named as Vaccine Info, Clinic Information, Booking, Undefine, My Records.

Testing the buttons: While clicking the buttons, the user moves on to the desired window (All buttons are not setup yet).

   - Vaccine-Info Button => After clicking the button, it displays the list of all different vaccines available.

Testing the Search Tab in Vaccine info Button – To ensure that the search tab works perfectly, we test it by inputting the vaccine name. If we input the starting character of the vaccine it should shortlist the vaccines in the list starting with the alphabet or the vaccines containing the alphabet and so on.

Testing Vaccine-info.txx file – Testing the vaccine-info.txx file requires adding or removing vaccine’s name from the vaccine list.

   - Adding a vaccine name to the list of vaccines, saving it and running it on the editor. After clicking the Vaccine Info button on homepage, it should now display the vaccine list with the new vaccine included. -Removing a vaccine name from the list of vaccines, saving it and running it on editor. After clicking the Vaccine info button on homepage, it should now display the new list of vaccine with that vaccine name removed from the list.


# Deliverable 2:

**Testing Overview**:

  Testing Scope:
   - Backend components including databases, services , hooks.

  Exclusion:
   - Frontend testing, UI testing, non-backend testing.

  Test Type:
   - Focusing on integration, performance and functional testing of backend.

**Testing Objective**:

   - Verifying the functionality of backend services - the databases.
   - Testing the performance, scalability and local handling capability of backend.
   - Validate error handling scenarios.

**Testing Strategy**:

   Functional Testing:

   - Unit Testing => Testing the individual functions and methods of backend services and validating they are correct.
   - Database Testing => Testing the integrity and the correctness of the data stored in the database.
   - Validating proper execution of backend rules.

   Performance Testing:
   - Loading Testing => Testing the backend under few and high loads (with large number of requests).

   Database Testing:
   - Ensuring the correct data storage and retrieval along with consistency.
   - Testing efficiency of the database queries(Sqlite) and its performance.
   - Testing the data restoring and is updated correctly in the database.

   Error Handling:
   - Ensuring that proper and consistent error codes are returned. Verifying error logs.

   Integration Testing:
   - Testing interactions with in the backend components - services, databases.
   - Testing multiple functions at a time and ensuring they work and execute correctly.

**Test Matrix**:
   - Detailed test cases and scripts for the functions that defines the inputs, actions and expected results.

**Test Reports**:
   - Test execution results which includes pass and failed tests, logs.

Tools For Testing - Jest (typescript files) for the testing of the functions.




# Deliverable 3:

**Testing Overview**:

  Testing Scope:
   - Frontend components including various UI elements (search bar, buttons, clicks, navigation, and more), and some backend components.

  Exclusion:
   - Non-UI related frontend testing, non-backend testing outside the specified scope.

  Test Type:
   - Focusing on system testing, stress testing, UI testing, and additional integration testing.

**Testing Objective**:

   - Verifying the functionality and usability of the frontend UI, including search bar, buttons, clicks, navigation, and other elements.
   - Testing the performance and scalability of the backend under stress.
   - Ensuring proper integration between frontend and backend components.
   - Validating error handling scenarios in both frontend and backend.

**Testing Strategy**:

   Functional Testing:

   - UI Testing: Using Maestro to test the user interface, ensuring all elements (search bar, buttons, clicks, navigation, etc.) function as 
     expected.
   - Unit Testing: Testing individual functions and methods of backend services, validating correctness.
   - Validating proper execution of backend rules.

   Performance Testing:
   - Stress Testing: Using JMeter to test the backend under various loads, simulating high-traffic scenarios.

   Error Handling:
   - Ensuring proper and consistent error codes are returned in both frontend and backend.
   - Verifying error logs and handling in UI and backend services.

   Integration Testing:
   - System Testing: Using Maestro to test interactions within backend components and between frontend and backend.
   - UI Integration Testing: Testing backend functions through UI interactions (search bar, buttons, clicks, navigation, etc.) to ensure 
     seamless operation.

**Test Matrix**:
   - Test Cases: Detailed test cases and scripts for UI elements and backend functions, defining inputs, actions, and expected results.
   - Test Data: Specific datasets used for testing purposes, covering various scenarios and edge cases.
   - Tester: Assigned personnel responsible for executing each test case and reporting results.

**Test Reports**:
   - Test execution results including pass and failed tests, logs, and observations.

**Tools For Testing**: 
   - Jest (typescript files) for the testing of the functions.
   - Maestro: For system and UI testing.
   - JMeter: For performance testing.





# Deliverable 4:

**Testing Overview**:

  Testing Scope:
   - Frontend components including various UI elements (map, pdf display, loading time), and some backend components.


  Test Type:
   - Focusing on system testing, load testing, UI testing, and fixing failed test from previous deliverable that failed.

**Testing Objective**:

   - Verifying the functionality and usability of the frontend UI, including map for clinic data, detail information display, navigation, pdf loading for vaccine information and other elements.
   - Testing the performance and scalability of the backend under stress.
   - Testing loading performance for clinic information
   - Testing maps feature 
   - Ensuring proper integration between frontend and backend components.
   - Validating error handling scenarios in both frontend and backend.
   - Identify failed test from previous Deliverable 

**Testing Strategy**:

   Functional Testing:

   - UI Testing: Using Maestro to test the user interface, ensuring all elements (search bar, buttons, clicks, navigation, etc.) function as 
     expected.
   - Unit Testing: Testing individual functions and methods of backend services, validating correctness.
   - Validating proper execution of backend rules.

   Performance Testing:
   - Stress Testing/ load test: Using JMeter to test the backend under various loads, simulating high-traffic scenarios for newly implement feature.

   Error Handling:
   - Ensuring proper and consistent error codes are returned in both frontend and backend.
   - Verifying error logs and handling in UI and backend services.

   Integration Testing:
   - System Testing: Using Maestro to test interactions within backend components and between frontend and backend.
   - UI Integration Testing: Testing backend functions through UI interactions (search bar, buttons, clicks, navigation, etc.) to ensure 
     seamless operation.
   - Review previous failed test, test failed because some function wasnt working

**Test Matrix**:
   - Test Cases: Detailed test cases and scripts for UI elements and backend functions, defining inputs, actions, and expected results.
   - Test Data: Specific datasets used for testing purposes, covering various scenarios and edge cases.
   - Tester: Assigned personnel responsible for executing each test case and reporting results.

**Test Reports**:
   - Test execution results including pass and failed tests, logs, and observations.

**Tools For Testing**: 
   - Jest (typescript files) for the testing of the functions.
   - Maestro: For system and UI testing.
   - JMeter: For performance testing.




# Deliverable 5:

**Testing Overview**:

  Testing Scope: Expanding manual system testing to cover all frontend and backend components, ensuring seamless integration and functionality. Testing the project on different screen sizes for both Android and iOS devices.

  Test Type: Focusing on manual system testing, compatibility testing across devices, fixing failed tests from Deliverable 4.


**Testing Objective**:

  - Verifying system functionality and usability manually.

  - Ensuring proper display and navigation across different screen sizes and resolutions on Android and iOS.

  - Testing and fixing failed tests identified in previous deliverables.

**Testing Strategy**:

   Manual Functional Testing:

   - UI Testing: Performing manual check of all UI elements, ensuring proper functionality (e.g., navigation, map for clinic data, vaccine information display, buttons, etc.).

   - Manual System Testing: Testing interactions between backend components and the frontend.

   Compatibility Testing:

   - Testing UI and functionality across different screen sizes and resolutions (small, medium, large) for Android and iOS devices.

   - Verifying proper scaling, responsiveness, and adaptability of UI elements on various devices.

Error Handling Testing:

   - Checking consistency and accuracy of error codes returned by both frontend and backend.

   - Ensuring correct error logs and handling scenarios manually across the application.

   Integration Testing:

   - Performing manual system testing to ensure proper integration between frontend and backend components.

   Fixing Failed Tests:

   - Addressing and resolving issues identified in previous deliverables.

   - Verifying and re-executing failed tests to ensure functionality.

**Test Matrix**:
   - Test Cases: Detailed test cases and scripts for UI elements and backend functions, defining inputs, actions, and expected results.
   - Test Data: Specific datasets used for testing purposes, covering various scenarios and edge cases.
   - Tester: Assigned personnel responsible for executing each test case and reporting results.

**Test Reports**:
   - Test execution results including pass and failed tests, logs, and observations.

**Tools For Testing**: 
   - Jest (typescript files) for the testing of the functions.
   - No automation tools for Deliverable 5—manual testing approach will be employed.



