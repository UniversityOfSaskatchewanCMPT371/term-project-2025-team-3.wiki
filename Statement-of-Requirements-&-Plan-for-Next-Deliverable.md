## Deliverable 1 

### Requriments for the System
In Deliverable 1, the requirements for our system were to create a Immunization mobile application for parents to use to keep track of their immunizations for their children. The main goals for the app are to have a an offline, clinic information page for local clinic's in the users area. Where they would list the clinics contact information. A vaccine information page that would list the vaccines that are being administered and also the information about them. A clinic map aswell to see clinics in an area of close to the user and also a Personal Data page to log immunizations. These were the requirments given to us by our stakeholder, they also told to use the SHA websites to get all of our information from. 

### Current System State
The current state of our system is small. For this deliverable we have created our Homepage and our Vaccine information page. These were created to test out how our tech stack would function and how we would go about testing our program. 

It is important that we have our homepage created to show our stakeholder it and gain some feedback. Our plan for this deliverable 2 rests on how the feedback and requests from our stakeholder after they view our wireframes and our pages created recently. 

### Testing and Challenges
Testing proved to be difficult for such simple and small code but we created some test cases and a test plan nonetheless. Detailed more thoroughly in the test plan, our goal was to just see how husky and jest would work but in the end didn't use them as much. It was difficult to test lots because the goal of deliverable 1 was to: 
1. Have the IDE working on all the team members systems 
2. Create some simple UI features to show our stakeholders. 



### Moving Forward: Focus for Deliverable 2
1. Creating the local clinic locations page 
     - Create the UI and Page for Local Clinics Map
     - Ensure buttons work and UI is simple
2. figuring out our free and local map API
     - Research on free, offline maps to provide location based features
     - Finding local clinics 
     - Putting local clinics onto our map
3. Enhance Homepage 
     - Improve design based on stakeholder feedback
     - Update simiplicity and design features 
4. Enhance Vaccine information according to Stakeholder
     - Improve design based on stakeholder feedback
     - Provide accurate information from trusted sites
     - Figure out what type of information is needed
5. Create a simple backend to keep our updated information 
     - Develop a way to store critical information 
     - Ensure data that requires updates often can update
     - Connect with the required sites if possible
6. Create our user information page
     - Have users be able to log their vaccines
     - Create buttons + simple UI design
7. Improve testing accross the system 
     - Using HuskyDev and Jest more often to automate testing
     - Fleshed out unit tests for UI files
     - Improved test plan for all developers to understand

  
## Deliverable 2

### Requirements for the System
From deliverable 1 to deliverable 2 we had a vital meeting with our stakeholder that cleared up our requirments and our most important features. Within this meeting we decided to switch to an **online** application. This saves us alot of unnecessary trouble on the having to update the information and fetching it from the website. Instead we all agreed to have a link that sends us to the relevent page for the information we needed.   

Secondly, we got our most important features outlined. The stakeholder would like the nearest clinic information page AND vaccine information page along with a home page to be created and well working by the end of the project. She insisted that we cut out the personal information page because clients did not want to input their own data and instead have it connected by SHA later down the line.

### Current System State
We've got quite a bit of moving pieces now. Clinic data and information has been parsed from the websites and resources given to us by our stakeholder. Our developers have created an ORM for the data. We having also created interfaces for clinic data. Right now we've got our information and the project is ready to move forward and start to put all the pieces together. For documentation we've got Typedoc working for us which is an incredible way for us to write our docs for code and have them outside of our programming files.

### Testing and Challenges
The testers and testing team have done an excellent job of drastically improving the tessting. There is a more robust test document along with a test matrix. We have began to use Maestro for our UI testing along with incorporating Jest for our functional testing. 
 
### Moving Forward: Focus for Deliverable 3
1. Create Clinic information Page
   - Opening, Location, 
2. Create the Vaccine information Page
   - Vaccine specific, lead to links to a page
3. Enchance UI Designs for Usask Colours
   - specified by Stakeholder
4. Incorporate database into system 
   - Ensure ORM functions properly
5. Improve Testing overall 
   - Create more testing for database intregation 
   - More UI testing

## Deliverable 3

### Requirements for the System
For this deliverable it was imperative that we had created our UI Pages for the clinic information and vaccine information. Since we had all of our data scraping accumulated and Alex's ORM created we are free to create our UI systems. We met with our stakeholder once to show her the designs and she was enthusiastic about the results. Although she gave us some improvements on colours and cleaning up on design elements such as where to put certain design aspects on the respected pages. 

With such a short deadline from ID2 to ID3 we kept our scope for this deliverable short to allow team members to have time to do other courses. 

### Current System State 
We have created our Clinic information page and it is ready to show to our stakeholder. Although we are having some troubles finding correct information, we are just putting in the information we have for the time being. Our Vaccine information page is still in the works as the hosting of the pages still needs to be figured out with help of the IT team from the college of nursing. 

### Testing and Challenges
Our testers have done an incredible job at creating a variety of unit tests for this system. It does help that our developers are now testers aswell after the loss of our Buildmaster. They have created more smoke tests along with unit tests for their own code they write. Some Maestro testing has taken place to help us ensure our UI system is well made.

### Moving Forward: Focus for Deliverable 4
1. Collaborate with Stakeholders
   - Host PDF's needed with help from Shiv
   - Get help about design from design team
2. Find Accurate Information
   - Figure out what information to put onto the pages
3. Finish Vaccine Information Page
   - Hosting these PDF's
   - Display them neatly for the user
4. Finalize Design Plans
   - Homepage needs to be polished
   - Likewise with Vaccine + Clinic Pages
5. Utilize Maestro Testing
   - Use Maestro for even more UI testing
   - Ensure smoke tests are created

## Deliverable 4 Statement of Requirements
### Introduction 
This document will outline the functional and non-function requirements the system had to meet for deliverable 4. Along with that the testing strategies for the components finished during the deliverable.  

### Functional Requirements 
   - Implemented The Clinic Information Page
      - Must Display: Clinic Name, Address, Hours, Contact
      - [Feature] Display Clinic Page #78
      - Ease of use UI elements and colours to the resquest of the stakeholder
   - Implemented The Vaccine Information Page 
      - Must Display: Vaccine Name, Description, Dosage
      - Must show the PDF for the vaccine document from external website
      - [Feature] Display Vaccine Page/PDF #89
### Non-Functional Requirements
   - Improved Design Elements Colouring/Fonts/Logo 
      - Collaboration with design team led us in the right direction 
      - Use USASK green and light gray for primary colours
      - Use Myriad Pro for the font overall the app. 
      - Switch from SHA Logo to College of Nursing logo
      - [Feature] Add Font #81
      - [Feature] Add Color Pallet #80
    - Peformance 
      - Display only a few clinics at a time instead of all of them at once. 
      - [Feature] Improve Clinic Loading Performance
### Current System State 
    - The Clinic Information page and Vaccine Information page are properly implemented along with stakeholder-approved design. Recent improvments have enchanced clinic information loading peformance. Fonts and colours have been updated to its proper style on the homepage aswell. Maestro testing has also been created along with unit tests that the developers make for their own functions. Stress testing on the loading of PDF's and clinics have been implmemented. 
### Testing
    - Testing strategies
        - Unit Tests: Written by developers for their own code and functions 
        - Smoke Tests: writtem by developers and testers together for the overall system to be deployed in the "develop" branch
        - UI Testing: Done using Maestro to do automatic UI testing 
        - SQLite Testing: Done using mockups of a database
### Challenges 
    - With a team of six, and a busy end of yeat schedule our time is limited for this deliverable once again. The way we counteract this is ensuring our scope and overall requirements of the system with the stakeholder. Those being having the Clinic Information Page and Vaccine Information Page working correctly. Along with this we need to have continued cooperation with the College of Nursing to host the PDF's. 


