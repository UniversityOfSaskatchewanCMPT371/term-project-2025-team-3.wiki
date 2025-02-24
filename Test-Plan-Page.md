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

   **Functional Testing**:
     - Unit Testing - Testing the individual functions and methods of backend services and validating they are correct.
     - Database Testing - Testing the integrity and the correctness of the data stored in the database.
     - Validating proper execution of backend rules.

   **Performance Testing**:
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