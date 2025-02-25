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
- For organized Data - Using `SQLite` on device with a custom `ORM`
- For single variables - Using `AsyncStorage` on device
- For PDF files - using the `Filesystem` library
2. Two hosted JSON files to maintain the list of vaccines and clinics in a simple but manageable way.

### Application Structure

The application logic and UI will be built using 5 primary class types: services, controllers, hooks, interfaces and components. There are also database classes but those are slightly more removed. 

**Services** will consist of any calls to external APIs or URLs and the functions to support them. These could involve fetching data and saving it within the application or sending data from within the application to an external destination. Service classes also would be used to interact with databases or internal storage.

**Controllers** will import the services and act as a bridge between the data and hooks. A controller's main function is to apply the business logic to the data, leveraging the functions exposed within the service or interact with the hooks allowing for modified data to be passed to the UI. This might include comparing data gotten from two service functions or calling an API endpoint, modifying the received data and then inserting it into the local database. It also might involve taking a user action from a hook and applying the intended logic or data to that action.

**Hooks** these will provide links between the controllers and components, allowing for the components to access logic and data. This could be in the form of a `useEffect` function or a `useState`. Hooks implement code friendly to the react components and can also implement dynamic creations of components.

**Interfaces** are akin to contracts, they allow for code to be written on either side and implementations to be updated without breaking other code. These are vital for making it more modular and informing other developers of the planned parameters and return values.

**Component** is something that will be visible within the UI, these are the front facing portions created from HTML style attributes. These will utilize the hooks to send and retrieve data from the user. 

### Comparison Tables

Listed are some tables which provide comparisons of components and their use cases to help distinguish what should go where.

|Component | Responsibility|
|----------|---------------|
|Service | Fetches data from API |
Controller | Manages fetching logic and caches data |
Hook | Provides React-friendly access to weather data |
Interface | Creates a 'contract' defining how component will behave | 
Component | Uses the hook to display weather |

|	| Service | Controller |
|-------|---------|------------|
| **Purpose** |Handles business logic and external interactions (APIs, databases, etc.)	| Manages interactions between services and UI/components |
**Responsibilities** | Fetching, processing, caching data; interacting with APIs | Calling services, applying logic, and updating UI/state |
**Access** | Can be called by multiple controllers or components | Typically used by UI components or hooks |
**Structure** | Stateless or stateful class with reusable methods | A class that orchestrates service calls and processes responses |
**Visibility** | Internal logic (fetching, processing) stays inside	| Exposes structured methods to UI/hooks |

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


