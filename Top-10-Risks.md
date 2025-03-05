### 1. Lack of Communication:  Probability: high, Severity: medium  
Lack of coordination could lead to the tasks not being completed correctly (lack of detailed requirements) and tasks not being distributed equally. This can also lead to problems that are recognized early not being solved because they are not communicated to other people in the group and addressed. 

Mitigation Plan:  
More pair programming. Make sure specific group members are not being ignored or forgotten about, you can do this by asking yourself if there is anybody who is affected by this meeting that was not invited. It sounds stupid, but it is a problem. Use GitHub issues to communicate issues and have them addressed.

Contingency plan: 
This is a problem that is continuously affecting the project but is at risk of becoming endemic, so the contingency plan includes the mitigation plan. The contingency plan will also include increasing the number of group meetings. These meetings must be structured and serve a clear purpose.
  
### 2. Challenges Learning and Using New technology: Probability: high, Severity: high
React native, all our testing frameworks, Nest.js and typescript are completely new technologies to nearly everyone on our team.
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

Contingency Plan:
This is also similar to the mitigation plan, but if worse comes to worse and time is very limited, the best option is to re-assign people to parts of the project that they are the most capable of (while still spreading the workload evenly). After the deliverable is done ensure that pair programming is used to help spread knowledge.

  
### 3. Technological limitations:  Probability: high, Severity high  
The project is built using frameworks such as React Native which is a bare-bones framework that uses the community to build many
packages that are provided by most frameworks (I don't have an example, I just heard it before and assumed it was true). There is 
a lot of uncertainty about how well these technologies will work together. They could lead to problems that lead to ad hoc solutions
that limit the program and are hard to maintain.
  
Mitigation Plan:  
Create spike prototypes. Discuss as a group solutions to conflicts with technologies and develop maintainable solutions. 

Contingency Plan:
Find alternative technologies, and implement them. If the problem is a technology that is needed to meet a specific requirement we could see if there is another way to get the functionality the stakeholder needs without it, by working with the stakeholder to find the solution. 

  
### 4. Stress caused by limited time: Severity: medium, Risk: high  
The first deliverable demonstrated just how stressful due dates in a large group project can be. Problems with technology multiplied the stress. Personal conflicts between people are also much more likely when people are under high stress. Another problem that leads to limited time in a large project is that everyone is waiting for someone else to tell them what to do.
  
Mitigation Plan:  
Start early, don't procrastinate and be proactive. Starting early and creating a plan to complete your portion of the deliverable before the feature freeze would prevent this. To fix the problem of waiting to be assigned work sometimes it is better to contact the PM and dev/test lead than to wait for them to assign work.

Contingency Plan:
Create a plan that involves reducing the scope of the deliverable so it can all be completed on time. Plan a group meeting to get a complete understanding of the problems facing each team member and coordinate as a group to solve them.


### 5. Problems Building on Expo: Severity: medium, Risk high  
Building on expo has been quite the challenge. Some of our computers are too slow or sometimes the application crashes and doesn't even start. We are having quite the trouble having an emulator running for an android phone. With some users being able too along with a limited amount of builds with the free trial it becomes very difficult to build many stages of our program
  
Mitigation Plan:
Possibly moving onto building on git or another system or we just start to use the web compiler where it shows our program on a website instead of a phone emulator.

Contingency plan:
Switch to react native without expo or flutter.
  
### 6. Problems with testing caused by a lack of testing experience: Severity: medium, Probability: high  
Formal testing methods are new to most people in our group. Learning how to follow all of the practices involved in
different types of testing is going to be challenging and it is possible that fear of writing proper unit tests
that meet this class's standards is going to turn into fear of writing code. UI testing also seems like a challenging skill to 
learn because you have to write code to interact with an app. The lack of experience testing will also lead to the code not being written
in a way that is easy to test.
  
Mitigation Plan:  
When tests people create are not thorough enough or don't meet standards, work with the test writer to create better ones.
Pair programming between testers and developers will lead to more testable code.

Contingency plan:
If specific tests are not working properly document that they are not finished and move on to writing other ones. Do not get stuck on writing a test for hours. Go back to the tests that are not working when the others are done.


  
### 7. The ORM causes problems in development: Severity: medium, Probability: low  
We have our own ORM. It is very simple and only has a few of the features that most orms have.  
In the orm's defence, it is better than writing it in raw sql because sql is not easy to maintain or modify.  
We are mostly done with writing code that uses the database so the probability that this leads to a problem is  
low.

Mitigation Plan:  
When planning future parts of the project keep in mind what sql operations will be needed and if the orm will limit  
them. If more features are required from the orm plan them and create an issue for them.

Contingency plan:
If there is no way for your feature to be completed using the orm (even if you add functionality to it). Just store stuff using expo storage libraries. You don't need sql for what you are doing.

  
### 8. Being unable to find a location to host our files:  
We want to host some files on a server. Our stakeholder said that they might have a location in their department host them. If this is not possible then the next option would be to pay someone to host it, but they sound like they want to avoid monthly fees.

  
Mitigation Plan:  
Find out if it is going to work to host the files by planning a meeting soon. 

Contingency plan:
Build the files into the app. This way they don't need to be served, but they can only be modified by updating the app.


  
### 9. Problems caused by limited ability to test on IOS: Severity: medium, Probability: medium  

Testing for IOS requires Apple hardware. This will limit testing for Apple hardware. Quickly checking what the app looks like on IOS
during development will be limited to iPhone users.
  
Mitigation Plan:  
The Expo framework provides some tools for running cross-platform tests in the cloud.

Contingency plan:
If the app is not working on IOS we can delegate the task of fixing it to people with the hardware to test it.

  
### 10. Changing stakeholder requirements: Severity: medium, Probability: low  
This is always a possibility. It is more likely that the changing requirements will make our job easier not harder.
  
Mitigation Plan:  
Do our best to gain a full understanding of the stakeholders' plans at the beginning.

Contingency plan:
Create a plan to implement the new requirements and implement it. If we are close to the end of a deliverable wait until after it to implement the new plan.