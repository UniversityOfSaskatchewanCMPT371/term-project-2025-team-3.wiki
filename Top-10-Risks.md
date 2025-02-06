### 1. Communication:  
Lack of coordination could lead to the tasks not being completed correctly (lack of detailed requirements) and tasks not being distributed equally. This can also lead to problems that are recognized early not being solved because they are not communicated to other people in the group and addressed. 

Mitigation Plan:  
More pair programming. Create a system for any member of the group to communicate potential issues in design easily in a way that ensures that they are addressed and not forgotten about.
  
### 2. New technology:  
React native, all our testing frameworks, MongoDB, Nest.js and typescript are completely new technologies to nearly everyone on our team.
JavaScript is also new to a few of our team members. This is going to slow down development significantly at the start and likely
lead to lower-quality code that needs to be refactored later. There is a good chance that this lack of knowledge will lead to group
members avoiding working on the project because of the fear of the overwhelming amount of things to learn. This will lead to the people
who do have a better understanding of the topic doing more work. This will cause them to burn out and lead to conflict between the 
people who do work and the people who don't. This could potentially lead to some group members dropping the class, and the project
failing.
  
Mitigation Plan:  
We could work on learning it together. We could also try to limit the technologies each person has to know by assigning different tasks.
Ensure that people have someone to contact if they need help. Make sure to check in on group member's progress and provide support if
needed. Pair programming could help.
  
### 3. Uncertainty of technological limitations:  
The project is built using frameworks such as React Native which is a bare-bones framework that uses the community to build many
packages that are provided by most frameworks (I don't have an example, I just heard it before and assumed it was true). There is 
a lot of uncertainty about how well these technologies will work together. They could lead to problems that lead to ad hoc solutions
that limit the program and are hard to maintain.
  
Mitigation Plan:  
Create spike prototypes. Discuss as a group solutions to conflicts with technologies and develop maintainable solutions. 
  
### 4. Providing offline support:  
The app needs to connect to a database but still work if it is used offline. This is likely to lead to a lot of bugs
that are hard to test for. An example of this is if the program is in a state where suddenly losing connection to wifi could
lead to corruption of data in the database. Providing support for this also expands the scope significantly because it has to be
implemented in each part of the app.
  
Mitigation Plan:  
Creating a thorough plan on how to implement this will reduce the risk significantly.
  
### 5. Building on Expo Emulators:
Building on expo has been quite the challenge. Some of our computers are too slow or sometimes the application crashes and doesn't even start. We are having quite the trouble having an emulator running for an android phone. With some users being able too along with a limited amount of builds with the free trial it becomes very difficult to build many stages of our program
  
Mitigation Plan:
Possibly moving onto building on git or another system or we just start to use the web compiler where it shows our program on a website instead of a phone emulator.
  
### 6. Lack of testing experience:  
Formal testing methods are new to most people in our group. Learning how to follow all of the practices involved in
different types of testing is going to be challenging and it is possible that fear of writing proper unit tests
that meet this class's standards is going to turn into fear of writing code. UI testing also seems like a challenging skill to 
learn because you have to write code to interact with an app. The lack of experience testing will also lead to the code not being written
in a way that is easy to test.
  
Mitigation Plan:  
When tests people create are not thorough enough or don't meet standards, work with the test writer to create better ones.
Pair programming between testers and developers will lead to more testable code.
  
### 7. Providing multiple language support:  
This needs to be planned for from the start of development because it changes how every bit of text on the screen is displayed.
This should also be integrated with native features on each platform to automatically use the default language on the device.
  
Mitigation Plan:  
Plan for it from the start. Make sure everyone knows how to use the module for managing language.
  
### 8. Limited budget for servers means the database use should be limited:  
The database needs to potentially manage thousands of users, but the stakeholders want to self-host the server. This means that
reads and writes need to be limited, but the database will also contain many files containing vaccine info that might be very 
large and include images.
  
Mitigation Plan:  
Try to reduce unnecessary data being sent such as images and store data in compact file formats like txt documents instead of pdf.
  
### 9. Testing for IOS:  
Testing for IOS requires Apple hardware. This will limit testing for Apple hardware. Quickly checking what the app looks like on IOS
during development will be limited to iPhone users.
  
Mitigation Plan:  
The Expo framework provides some tools for running cross-platform tests in the cloud.
  
### 10. Changing stakeholder requirements:  
This is always a possibility.
  
Mitigation Plan:  
Do our best to gain a full understanding of the stakeholders current plans at the beginning.
