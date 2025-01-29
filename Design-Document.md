## 1. Introduction
### 1.1 Context
This app is designed to help parents in Saskatchewan keep track of their children's immunizations and help them find locations of nearby 
vaccine clinics. To create the front end we are using React Native with Expo. For our server, we are going to be using MongoDB.
 
### 1.2 Scope
The scope of this project is too large to complete all of it and can be adjusted. The main feature that must be implemented is a map that displays nearby clinic info.  
  
1. map that displays nearby clinic info. 

2. Provides an up-to-date vaccine schedule and educational information.  

3. An interface that will provide online appointment booking with reminders.  

4. Links to immunization records.  


## 2. Target Users
People with young children living in Saskatchewan.


## 3. Project Goals
1. Clinic Search: Provide users with accurate clinic location information.
  
2. Future Expansion: Build the app so it can offer booking systems, immunization reminders, and records integration in the future.
  
3. Ease of Use: Make the user interface easy to use for parents.

## 4. Team Overview
## 5. Requirements
### 5.1 Functional Requirements  
1. Display clinic info:  
- Users can view a map of clinics  
- Provide contact details about the clinic  
- Provide up-to-date information  

2. User Interface and Navigation:  
- Users can easily navigate with minimal taps

3. Multiple language support:
- The app supports multiple languages

4. Build to support future features:
- Appointment booking with reminders
- Immunization schedule with push notifications 
- Secure storage of immunization records


### 5.2 Non-Functional Requirements
1. Usability:  
- Clean straightforward design

2. Performance:  
- Data loads quickly
- Does not take up too much memory

3. Scalability:  
- Ability to update clinic info

5. Reliability:  
- App should be able to handle a large amount of users


## 6. System Architecture
1. React Native (Expo): The framework for cross-platform mobile development. It will handle UI components, navigation, and user input.

2. Backend (Node.js or Express): For fetching clinic data and managing other features as they are introduced.

3. MongoDB: Stores clinic information, and potentially user data.

## 7. Testing Strategy
Code Testing:  

- Unit Tests: Useing Jest

- Integration Tests: Useing Maestro

Code Formatting:  

- Require consistent coding style with ESLint.

- Use Lint-staged and Husky for pre-commit checks and automated formatting

Documentation Generation:  
- Use Storybook for documentation


## 8. Timeline and Milestones

Deliverable 1: Due Feb 2 
Working minimal version of system with initial requirements, test
cases and matrix and/or a documented set of focused spike prototypes,
aiming to build understanding and lower technical risks with respect to
tightly scoped subset of technologies (generally one or two
technologies). Reflects work planned for Incremental
Deliverable 2. 
  
Deliverable 2: Due Feb 25  
Fully working incremental deliverable of system with modifications to
support best practices and plans for Incremental Deliverable 2. Identified
work to be accomplished by Incremental Deliverable 3.
  
Deliverable 3: Due Mar 9  
Fully working incremental deliverable of system with added features. 

  
Deliverable 4: Due Mar 23  
Fully working version of system incorporating added features.
  
Deliverable 5: Due Apr 4  
Fully working version of system incorporating all features to be
implemented this semester.


## 9. Git Workflow and Branch Naming Conventions
- We follow the Gitflow workflow
- Branch Naming Conventions:
    - feature/feat_name for features.
    - release/0.X for releases.
    - hotfix/0.X.X for hotfixes.


