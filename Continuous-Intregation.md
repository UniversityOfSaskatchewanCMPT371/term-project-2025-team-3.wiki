# Deliverable 2

### Team 3 Continuous integration

Our development cycle relies on our GitFlow, and the uses of branches properly to organize releases and workflow. 

1) Our "main" branch is our finalized branch that is used as our finished product to create a pull request to main, 2 people must review and accept it.

   - Our successful builds will be tagged byt "IDx" for the respected deliverable

2) Our "develop" branch is where our developers push code to be reviewed and experimented with before we finalize the push to "main" 

   - To check automated testing, features implemented along with proper building with all components. 

3) Our "test-feature" branch is where tests are created and where the testers can work with the code as they need too.

   - Unit tests, Integration tests and other checks are created here

4) Lastly all of our features have a branch of their own which is named "feature-xxx" and the developer can program however they need without interfering with other branches. 



# Deliverable 3

### Team 3 Continuous integration

Our development cycle relies on our GitFlow, and the uses of branches properly to organize releases and workflow. 

1) Our "main" branch is our finalized branch that is used as our finished product to create a pull request to main, 2 people must review and accept it.

   - Our successful builds will be tagged byt "IDx" for the respected deliverable. 
   - Smoke tests must pass to move on this stage

2) Our "develop" branch is where our developers push code to be reviewed and experimented with before we finalize the push to "main" 

   - To check automated testing, features implemented along with proper building with all components. 
   - Ensure Smoke Tests occur 

3) Our "testing" branch is where tests are pushed to be reviewed and tested together before they are pushed to `main`.
   - Unit tests, Integration tests and other checks are created here 

4) All of our tests for specific files have a branch of their own names "tests/xxx"

5) Lastly all of our features have a branch of their own which is named "feature/xxx" and the developer can program however they need without interfering with other branches. 

6) "hot-fix" is a branch that does hot-fixes to code that needs it

7) "revert-XX-[feature]" is a branch we use when we need to revert a change that we wanted to pull

8) "chore" are branches that include very simple changes that are more of a chore to do
    - Documentation of code, simple UI fixes

# Deliverable 4

### Team 3 Continuous integration

Our development cycle relies on our GitFlow, and the uses of branches properly to organize releases and workflow. 

1) Our "main" branch is our finalized branch that is used as our finished product to create a pull request to main, 2 people must review and accept it.

   - Our successful builds will be tagged byt "IDx" for the respected deliverable. 
   - Smoke tests must pass to move on this stage

2) Our "develop" branch is where our developers push code to be reviewed and experimented with before we finalize the push to "main" 

   - To check automated testing, features implemented along with proper building with all components. 
   - Ensure Smoke Tests occur 

3) Our "testing" branch is where tests are pushed to be reviewed and tested together before they are pushed to `main`.
   - Unit tests, Integration tests and other checks are created here 

4) All of our tests for specific files have a branch of their own names "tests/xxx"

5) Lastly all of our features have a branch of their own which is named "feature/xxx" and the developer can program however they need without interfering with other branches. 

6) "hot-fix" is a branch that does hot-fixes to code that needs it

7) "revert-XX-[feature]" is a branch we use when we need to revert a change that we wanted to pull

8) "chore" are branches that include very simple changes that are more of a chore to do
    - Documentation of code, simple UI fixes

9) A workflow which ensures that typedoc can build prior to a merge into main

10) Typedoc workflow which will auto build typedoc pages as well as coverage testing and host it on the github pages site