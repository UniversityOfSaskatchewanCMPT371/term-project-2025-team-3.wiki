# Deliverable 1

Risk Manager: Alex Friesen
1. Wrote top 10 risks plan:  Est time: 1h30m, Actual time: 45m
- came up with a list of risks with a description and mitigation plan
- went faster than expected because I have spent a lot of time thinking about risks and 
discussing them in the group

2. Reviewed [Feature] Homepage and buttons: 30min

3. Wrote and tested spike/maps-prototype: Est time 4h, Actual time: 12h
- cross platform configuration is hell
- a few of the tests fail but the app works perfectly as intended
  - it is clear that the reason the tests fail is because of limitations of jest

4. Wrote initial version of design document Est time: 45min, Actual time: 45min

5. Pair programming with Marzi: Time: 2h30m

6. Tested Main: Est time: 1h, Actual time 2h30m
- none of the tests work correctly, because jest
- I'm not going to waste any more time trying to fix it

7. Code review with the team Est Time: 1.5h Actual Time: 1h30m

Developer/Tester: Marziyeh Hassani Sangani
1. Set up Expo and Andriod Studio Est Time: 50mins, Actual time: 2hrs 
2. Pair programming with Alex: Time: 2h30m

Developer Lead: Conner Hnatiuk
1. Setup the multilevel logging Est Time: 1 hour Actual Time: 1 hour
   - Setup [Winston](https://github.com/winstonjs/winston) but then realized it does not work with expo/react-native
   - Setup [react-native-logs](https://github.com/mowispace/react-native-logs) instead
2. Created and styled homepage and buttons Est Time: 2 hours Actual Time: 3 hours
   - Created square and rectangular buttons
   - Tried to create navigation test with jest but ran into roadblocks
3. Created a design for the homepage in Figma Est Time: 2 houts Actual Time: 3 hours
4. Created a spike prototype for getting json from a server Est Time: 1 hour Actual Time: 1 hour
5. Code review with the team Est Time: 1.5 hours Actual Time: 1.5 hours
 
Project Manager: Trushank Lakdawala
1. Wrote Docuements on the Github Wiki Est Time: 1 hour Actual Time: 2 Hours 
   - Team Roles 
   - Code Review Form
   - Code Review Guidelines
   - Mini-Milestones
   - Statement of Requirments
2. Organized Jira and assigned tasks
3. Communicated with Stakeholder to set up meetings
4. Overview and Hand-in procedures

Build Master: Colin Retzlaff
1. Setting up Github actions to build project Est time: 2h. Actual time: 4h. (in progress)
2. Organized and moderated code review meeting.
3. Managed and approved feature pull requests into develop branch.
 
Developer/Tester: Nan Shan
1. implementing vaccine feature: Est time 1h, Actual time: 1
2. test plan discussion with test lead: 1 hour

 
Test Lead: Udhav Walia

1. Setup the testing with jest. - had to add jest dependency in the package.json and install jest packages for it to work. 1hr 30 mins.

2. Implemented testing for the deliverable 1: 
   - First tested the system manually to ensure everything works without any error (25 mins).
   - Tested react native components and created test file for vaccine-info.tsx file to test the search bar and remove and add functions for the vaccine list as well as created a testing doc explaining the testing for deliverable_1. (45 mins).

3. Test plan discussions with tester (nan) : 1 hour



# Deliverable 2

Risk Manager/Developer: Alex Friesen

1. Updated test plan: est time: 1h actual time 1h15m
2. [Feature] Location Data #14: est time: 5h, actual time 5h
3. Pair programming with Marzi: time: 2h
4. [Feature] Retrieve and store clinic data #12 est time 8hr, actual time 16hr


Developer: Marziyeh Hassani Sangani
1. Pair programming with Alex: time: 2h
2. [Feature] Scrape and format clinic data #17: est time: 2h, actual time: 4h
3. Test plan for clinic data: est time: 1h, actual time: 2.5


Developer Lead: Conner Hnatiuk

Project Manager: Trushank Lakdawala
 
Tester: Nan Shan

Build Master: Colin Retzlaff

Test Lead: Udhav Walia

| Task | Person Responsible | Estimated Time | Actual Time | Notes |
|------|--------------------|---------------|------------|---------|
| Updated test plan | Alex Friesen | 1h | 1h15m |
| [Feature] Location Data #14 | Alex Friesen | 5h | 5h |
| Pair programming with Marzi | Alex Friesen | 2h | 2h |
| [Feature] Retrieve and store clinic data #12 | Alex Friesen | 8h | 16h |
| Pair programming with Alex | Marziyeh Hassani Sangani | 2h | 2h |
| [Feature] Scrape and format clinic data #17 | Marziyeh Hassani Sangani | 2h | 4h |
| Created issue templates | Conner Hnatiuk | 1h | 2h|
| Created new issues and labels| Conner Hnatiuk | 2h | 3h |
| Redesigned homepage, new subpages | Conner Hnatiuk | 3h | 3h |
| [Feature] Cross Page Header #16 | Conner Hnatiuk | 1h | 1.5h |
| [Feature] Retrieve and store Vaccine PDFs and info #25 (Partial) | Conner Hnatiuk | 6h | 8h |
| Created UI design and plans documents | Conner Hnatiuk | 1.5h | 2h |
| Organizing Documents | Trushank | 5h | 6h |
| Team Organization | Trushank | 1hr | 1.5hr |
| Meetings with special persons | Trushank | 2hr | 1.5hr|
| Updated test document | Nan Shan | 1h | 1h |
| Unit Testing for iVaccineData file | Nan Shan | 1h | 1h |
| Unit Testing for vaccineDataServe | Nan Shan | 3h | 4h |
| Made Test Plan | Udhav Walia | 45 mins | 40 mins | 
|Discussion for Unit Testing with nan | Udhav Walia | 1h | 30 mins |
|Pre-Post Conditions for vaccineController file, ivaccineData.ts , vaccineDataService.ts| Udhav Walia | 1.30 h |2h |
|Changed Vaccine Controller File for tests to run | Udhav Walia | 45 mins | 1hr |
|Created vaccineDataController.test.ts as a part of integration testing| Udhav Walia | 1.30 h | 1.30h|
|Updated the test matrix | Udhav Walia| 15 mins| 15 mins| 

| Name | Total Actual Time |
|------|-------------------|
| Alex Friesen | 24.25h |
| Marziyeh Hassani Sangani | 6h |
| Conner Hnatiuk | 19.5 |
| Trushank | 9h |
| Nan Shan | 6h |
| Udhav Walia | 6h |

# Deliverable 3

Risk Manager/Developer: Alex Friesen
1. [Feature] Search Bar #24: est time: 1h30m, time: 3h
2. Planning / knowledge sharing: time: 30m
3. [Feature] Clinic List Page #9 est time: 8h, time 7h
4. [actions] smoke test #55 est time: 1h, time 2h
5. Created test matrix time: 30m

Developer: Marziyeh Hassani Sangani
1. knowledge sharing with Udhav time: 1h
2. unit testing for searchVaccine estimated time: 30 min, actual time: 3h

Developer Lead: Conner Hnatiuk
1. Knowledge Sharing w/ Alex time: 30min
2. [Feature] Vaccine list page est time: 2h, time: 3h
3. Creating Github issues time: 2h
4. [Feature] Retrieve and store vaccine info time: 4h
5. [Refactor] Home page restyling est time: 1h, time: 3h
6. Refactored the vaccine controller and services for better testing time: 2h
7. Vaccine data hooks for querying est time: 3h, time: 5h
8. Code Review time 1h
9. Writing unit tests est time: 3h, time: 5h

Project Manager: Trushank Lakdawala
 
Tester: Nan Shan

Test Lead: Udhav Walia

| Task | Person Responsible | Estimated Time | Actual Time | Notes |
|------|--------------------|---------------|------------|---------|
| Planning/Knowledge Sharing w/ Conner | Alex Friesen | 30min | 30min |
| Planning/Knowledge Sharing w/ Alex | Conner Hnatiuk | 30min | 30min |
| [Feature] Vaccine list page | Conner Hnatiuk | 2h | 3h |
| Creating Github issues | Conner Hnatiuk | 2h | 2h |
| [Feature] Retrieve and store vaccine info | Conner Hnatiuk | 4h | 4h |
| [Refactor] Home page restyling | Conner Hnatiuk | 1h | 3h |
| Refactored the vaccine controller and services for better testing | Conner Hnatiuk | 2h | 2h |
| Vaccine data hooks for querying | Conner Hnatiuk | 3h | 5h |
| Writing test for vaccineController | Conner Hnatiuk | 1h | 2h |
| Writing test for vaccineData hooks | Conner Hnatiuk | 1h | 1.5h |
| Team meeting, code review | Conner Hnatiuk | 1h | 1h |
| Updated design document and plans | Conner Hnatiuk | 1h | 1.5h |
| Helped team members via messaging and explained code | 3h | 3h |
| Document Writing | Trushank Lakdawala | 3h | 2.5h |
| Meetings | Trushank Lakdawala | 2h | 2h |
| Team Organization | Trushank Lakdawala | 2h | 2h |
| integration test  | Nan Shan  | 2h | 2h |
| stress test | Nan Shan | 1h | 2H | 
| writing test plan | Nan Shan | 30min | 30min |
| testing knowledge sharing with udhav | Nan Shan | 45min | 45min |
| testing planning/knowledge sharing about stress tests and system tests with nan | Udhav Walia | 45 mins | 1 hr 30 mins|
| Integration Testing for clinic-info.tsx and other file | Udhav Walia | 3h | 3h|
|System Testing | Udhav Walia | 1h | 1h|
|Knowledge Sharing | Marizyeh | 1h | 1h |
|unit testing for search Vaccine | Marizyeh | 30 min | 3h |

| Name | Total Actual Time |
|------|-------------------|
| Alex Friesen | 13h |
| Marziyeh Hassani Sangani | 4h |
| Conner Hnatiuk | 25.5 |
| Trushank | 6.5h |
| Nan Shan | 5.25h |
| Udhav Walia | 6.15h |

# Deliverable 4
Risk Manager/Developer: Alex Friesen **total est time: 12h 30m, total time: 11h 45m**  
1. [Feature] Display Clinic Page #78 est time: 4h, time 5h
2. update risk document: est time 1h, time 1h15m
3. [Feature] improve clinic loading performance #79 est time: 5h, time 3h
4. Pair programming and planning with Nan: time 30m
5. [Tests]  Test Clinic page UI: time 2h

Developer: Marziyeh Hassani Sangani  

Developer Lead: Conner Hnatiuk  
1. Troubleshooting and bug fixing PDF storage and downloading pt1. est time: 5h, time: 5h  

Project Manager: Trushank Lakdawala  
 
Tester: Nan Shan  
1. Pair programming and planning with Alex: time 30m

Test Lead: Udhav Walia  


| Task | Person Responsible | Estimated Time | Actual Time | Notes |
|------|--------------------|---------------|------------|---------|
| Troubleshooting and bug fixing PDF storage and downloading pt1 | Conner Hnatiuk | 4h | 5h |
| PDF storage and downloading completed | Conner Hnatiuk | 5h | 5h |
| Merging branches for feature freeze | Conner Hnatiuk | 1h | 2h |
| Fixing typedoc and coverage testing workflows | Conner Hnatiuk | 30 min | 1h | Had to wait for it to build so it took longer |
| Created a test database that will be used when jest is running to test SQL queries | Conner Hnatiuk | 5h | 6h | Had to pivot part way through, Alex helped with good suggestions and ideas |
| [Feature] Display Clinic Page #78 | Alex Friesen | 4h | 5h |                                                                     
| update risk document | Alex Friesen       | 1h             | 1h15m      |
| [Feature] improve clinic loading performance #79 | Alex Friesen       | 5h             | 3h |
| Pair programming and planning with Nan  | Alex Friesen | 30m | 30m  |
| testing plan doc | Nan Shan | 30m |30m |
| testing with jmeter | Nan Shan | 1h | 3h |
| [Tests] Test Clinic page UI | Alex Friesen | 2h | 2h |
| Pair programming and planning with Alex  | Nan       | 30m  | 30m | 
| Pair programming with Marzi | Conner Hnatiuk | 30m | 1h |
| Design document | Conner Hnatiuk | 1h | 1h |
| Finally got mockdb working, created tests and fixed others | Conner Hnatiuk | 2h | 3h |
| Pair programming with Conner | Marizyeh | 30m | 1h |
| Pair programming with alx | Marizyeh | 30m | 30 min |
| Setting button | Marizyeh | 1h | 3h |
| Add fonts | Marizyeh | 1h | 2.5h |
| Add logo and name to header | Marizyeh | 2h | 4h |
| Created ui tests for search vaccine bar and vaccine pdf display | Udhav Walia | 30 m | 30min | 
|Updated the whole system test based on the working of system | Udhav Walia | 30m | 45 min| 
|Discussion with nan regarding updating the old test files | Udhav Walia | 30m | 30 m|
|Worked on the old test files to see why the tests fail | Udhav Walia | 1h | 3hr 50 min |  
| Organizing Documents | Trushank | 2h | 3.5h |
| Team Organization | Trushank | 1hr | 1 hr |
| Meetings | Trushank | 2hr | 2 hr|

| Name | Total Actual Time |
|------|-------------------|
| Alex Friesen | 11.75h |
| Marziyeh Hassani Sangani | 11h |
| Conner Hnatiuk | 24h |
| Trushank | 6.5h |
| Nan Shan | 4h |
| Udhav Walia | 5.35h |


# Deliverable 5: Activity Report

## Summary 

### Project Manager 

| Person Responsible | Estimated Time | Actual Time |
|--------------------|---------------|------------|
| Trushank Lakdawala | 11 hours 30 minutes |  13 hours 30 minutes  |

### Risk Manager (Part-time)

| Person Responsible | Estimated Time | Actual Time |
|--------------------|---------------|------------|
| Alex Friesen | 6 hours 30 minutes |  8 hours 30 minutes  |

### Dev Lead 

| Person Responsible | Estimated Time | Actual Time |
|--------------------|---------------|------------|
| Conner Hnatiuk | 21 hours 30 minutes | 27 hours 45 minutes  |

### Test Lead

| Person Responsible | Estimated Time | Actual Time |
|--------------------|---------------|------------|
| Udhav Walia | 7 hours 30 minutes | 9 hours 35 minutes  |

### Developers/Testers

| Person Responsible | Estimated Time | Actual Time |
|--------------------|---------------|------------|
| Marziyeh | 5 hours 30 minutes | 10 hours 30 minutes  |


### Developers/Testers

| Person Responsible | Estimated Time | Actual Time |
|--------------------|---------------|------------|
| Nan Shan | 11 hours 45 minutes | 9 hours 45 minutes  |


## Personal Activity 

### Conner Hnatiuk

| Task | Person Responsible | Estimated Time | Actual Time | Notes |
|------|--------------------|---------------|------------|---------|
| Meeting with Stakeholder to get json files hosted | Conner Hnatiuk | 30m | 1.5h |
| Back log grooming and creating github issues | Conner Hnatiuk | 1h | 1.5h |
| Added workflow to Stakeholder github to run weekly | Conner Hnatiuk | 30m | 30m | This is on [Charlene's Repo](https://github.com/ThompsonC-collab/immsapp-data), it is where the data will be stored and fetched from. I setup a workflow with a cron job to run once a week to scrape and update the `clinicData.json` and `vaccineData.json` |
| Reviewing and fixing the header problem | Conner Hnatiuk | 1h | 1.5h |
| [Feature] Welcome message | Conner Hnatiuk | 3h | 3.5h | Added a remote location, controller, service, and hooks |
| [Bug/Refactor] Font sizing is dynamic and Updated some colours | Conner Hnatiuk | 2h | 2h |
| [Bug] First time the app is opened the vaccine PDFs don't download | Conner Hnatiuk | 1h | 1h | Fixed with a 500 millisecond timeout |
| [Feature/Bug] Vaccines removed from list now delete | Conner Hnatiuk | 2h | 2h |
| [Refactor] Vaccine "version number" to "timestamp" and remote retrieval | Conner Hnatiuk | 1h | 1h |
| [Refactor] Changed the layout of sub pages | Conner Hnatiuk | 2h | 2h | Made design changes then implemented them |
| [Refactor] Updated colours, fonts and card shadows | Conner Hnatiuk | 1h | 1.5h | Some colours might still be altered after the deliverable|
| Worked on deliverable 5 presentation | Conner Hnatiuk | 30m | 1h |
| Hot-Fixes | Conner Hnatiuk | 30m | 45m |
| Code Review | Conner Hnatiuk | 30m | 30m |
| Wrote unit tests for WelcomeFactController and WelcomeFactService | Conner Hnatiuk | 4h | 6h | It took a lot longer than I expected _BUT_ I did do it over a couple days and different sessions so it all added up |
| Fixed the vaccine search issue as well as other small bugs | Conner Hnatiuk | 1h | 1.5h |
| Final merge resolutions and team assistance | Conner Hnatiuk | 3.5h | 3.5h |

| Total Actual Time | 27.75h |
|-------------------|-----|

### Alex Friesen

| Task | Person Responsible | Estimated Time | Actual Time | Notes |
|------|--------------------|---------------|------------|---------|
| [Feature] clinic distance #123 | Alex | 4h | 5h |
| [Feature] Show closest clinic #125 | Alex | 2h | 3h |
| Code Review | Alex | 30m | 30m | 

| Total Actual Time | 8.5h |
|-------------------|-----|

### Trushank Lakdawala 

| Task | Person Responsible | Estimated Time | Actual Time | Notes |
|------|--------------------|---------------|------------|---------|
| Documents Writing | Trushank | 5h  | 7.30h |
| Team Meetings | Trushank | 3h | 2.5h |
| Code Inspections | Trushank | 30m | 30m |
| Pull Request Reviews | Trushank | 30m | 30m |
| Team Organization | Trushank | 1hr | 1.5hr |
| Hand-in Process | Trushank | 1hr | 1hr |


| Total Actual Time | 13.5h |
|-------------------|-----|


### Nan Shan
 
| Task | Person Responsible | Estimated Time | Actual Time | Notes |
|------|--------------------|---------------|------------|---------|
| Manual testing for android  device| Nan Shan | 2hr | 3hr |
| Manual testing for IOS device | Nan Shan | 2hr | 2hr |
| fixing failed test | Nan Shan | 6hr | 3hr | Plan to fix all failed test, but only have time fix few |
| testing plan | Nan Shan | 30mins | 30mins|
| Code Inspections | Nan Shan| 30mins | 30mins|
| pair testing with Udhav | Nan Shan | 45min | 45min|


| Total Actual Time | 9.75hr |
|-------------------|-----|

### Udhav Walia

| Task | Person Responsible | Estimated Time | Actual Time | Notes |
|------|--------------------|---------------|------------|---------|
|Manual system Test|Udhav Walia|1hr| 1hr 25 min| Ensured the proper working of the system manually across different devices|
|Fixing the vaccine-info.test.tsx file| Udhav Walia| 1 hr| 2hr 40 mins | Fixed the test file (totally changed the file) to ensure it works with the database|
|Fixing the index.text.tsx file | Udhav Walia| 1.30hr | 3hr| fixed the test suite to run with jest but the test cases still show some errors|
|Tried fixing the vaccine-info.test.tsx file| Udhav Walia| 1hr| 2hr 30 mins| Had to change all the file according to the new implementation but some test cases still fail as the feature is not implemented|

| Total Actual Time | 9 hr 35 min |
|-------------------|-----|
### Marizyeh 

| Task | Person Responsible | Estimated Time | Actual Time | Notes |
|------|--------------------|---------------|------------|---------|
| Logo and header | Marziyeh | 4h  | 6h |
| Fixing Color | Marziyeh | 3h  | 4.5h |
| Code review | Marziyeh | 30 min | 30 min|


| Total Actual Time | 10 hours 30 minutes  |
|-------------------|-----|

| Total Actual Time  for ID5| Total Estimated time for ID5  |
|-------------------|-----|
| 65.25h  | 78h |