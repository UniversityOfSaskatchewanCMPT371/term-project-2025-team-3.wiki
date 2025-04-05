### 1. Lack of Communication:  Probability: high, Severity: medium - high  
Lack of coordination could lead to the tasks not being completed correctly (lack of detailed requirements) and tasks not being distributed equally. This can also lead to problems that are recognized early not being solved because they are not communicated to other people in the group and addressed. 

For ID5 everyone being busy and their schedules having conflicts its harder to communicate and meet in person.

**Mitigation Plan**:  
More pair programming. Make sure specific group members are not being ignored or forgotten about, you can do this by asking yourself if there is anybody who is affected by this meeting that was not invited. It sounds stupid, but it is a problem. Use GitHub issues to communicate issues and have them addressed. Make sure tasks are defined before hand to avoid confusion and miscommunication

**Contingency plan**:  
This is a problem that is continuously affecting the project but is at risk of becoming endemic, so the contingency plan includes the mitigation plan. The contingency plan will also include increasing the number of group meetings. These meetings must be structured and serve a clear purpose.
  
### 2. Challenges Learning and Using New Technology: Probability: low, Severity: low
This project includes many technologies that only a few months ago were completely new to our team, also our build master leaving forced other parts of the group to learn how to complete his role. Learning this new technology is likely going to mean that some of the code written earlier in the semester needs to be refactored because it is harder for people with less experience with a technology to predict problems that their code might cause later in development.  
  
By ID5 we know how to use the system and people have a higher understanding of how the system works yet it is still prone to breaking at times which makes the software volatile to use.

**Mitigation Plan**:  
Use code reviews to prevent problems that lead to the need to refactor.
Ensure that people have someone to contact if they need help. Make sure to check in on group member's progress and provide support if needed. Pair programming could help. Make sure we push code and save our git to not lose work.

**Contingency plan**:  
Ensure that problems with the implementation of closed issues are discussed in a meeting, and if the group determines the best course of action is to refactor, create a new issue. Have plans to recover the work we have means.

  
### 3. Conflicts with other classes:  Probability: high, Severity: medium  
At the end of the semester, the workload from classes usually increases. Many large projects are due soon, and this may lead to group members having less time to focus on this project. This might slow down our development.
  
**Mitigation Plan**:  
Ensure we focus on completing essential features to complete the app first.  
  
**Contingency plan**:  
If we absolutely have to, we could try to reduce the scope, but the mitigation plan is our best contingency plan.  
  
### 4. Stress caused by limited time: Probability: high, Severity: high
The first deliverable demonstrated just how stressful due dates in a large group project can be. Problems with technology multiplied the stress. Personal conflicts between people are also much more likely when people are under high stress. Another problem that leads to limited time in a large project is that everyone is waiting for someone else to tell them what to do.
By ID5 with all the other classes assignments caving in there is less and less time to get work done for one class itself so there is less time overall to focus on this deliverable
  
**Mitigation Plan**:  
Start early, don't procrastinate and be proactive. Starting early and creating a plan to complete your portion of the deliverable before the feature freeze would prevent this. To fix the problem of waiting to be assigned work sometimes it is better to contact the PM and dev/test lead than to wait for them to assign work.

**Contingency plan**:  
Create a plan that involves reducing the scope of the deliverable so it can all be completed on time. Plan a group meeting to get a complete understanding of the problems facing each team member and coordinate as a group to solve them.


### 5. Meeting Nursing Style requirements: Probablility: low, Severity: low  
The style requirements for the college of nursing are somewhat complicated and limiting. It is a challenge to ensure that everyone is aware of these requirements and how to follow them. It is also a challenge to redesign our application to meet those requirements.  
 
By ID5 we have finialized the designs and gotten them approved by our stakeholder

**Mitigation Plan**:  
Share with our stake holder our new design ideas and find one they like and follows the guidelines.  
Discuss in a meeting the design requirements and ensure that everyone has looked at the nursing design guideline document.  
  
Contingency plan:  
Create an issue to fix the design errors that remain in our program, if they still exist at the end of our project despite our mitigation.  
  
### 6. Testing Being Overlooked: Probability: medium-high, Severity: medium
Our developer and tester roles are combined, so ensuring that testing is not overlooked could be a challenge.  
Refactoring older code gets harder the most tests we write
  
**Mitigation Plan**:  
Ensure that people are assigned testing tasks. Make sure we continue to update before we write a ton of new ones.

**Contingency plan**:  
If needed we could revert to designated developers and testers. Figure ou whats not passing and update them.


  
### 7. The ORM causes problems in development: Probability: High, Severity: high  
We have our own ORM. It is very simple and only has a few of the features that most orms have. In the orm's defence, it is better than writing it in raw sql because sql is not easy to maintain or modify. We are mostly done with writing code that uses the database so the probability that this leads to a problem is low.

**Mitigation Plan**:  
When planning future parts of the project keep in mind what sql operations will be needed and if the orm will limit them. If more features are required from the orm plan them and create an issue for them.

**Contingency plan**:  
If there is no way for your feature to be completed using the orm (even if you add functionality to it). Just store stuff using expo storage libraries. You don't need sql for what you are doing.

  
### 8. Getting our App Approved For the App Store:  Probability: medium/out of scope, Severity: high
Apple requires that they review an app and that it follows their guidelines before it is allowed on the app store.  
  
**Mitigation Plan**:  
Learn apple's guidelines and create a plan to ensure our app follows them.
  
Contingency plan:  
If it is not approved we need to work on the program likely after this class is complete.  

  
### 9. Problems caused by limited ability to test on IOS: Probability: medium, Severity: low-medium 

Testing for IOS requires Apple hardware. This will limit testing for Apple hardware. Quickly checking what the app looks like on IOS
during development will be limited to iPhone users. We have testers using macs now to test with Iphone
  
**Mitigation Plan**:  
The Expo framework provides some tools for running cross-platform tests in the cloud. Testers with macs will test this out.

**Contingency plan**:  
If the app is not working on IOS we can delegate the task of fixing it to people with the hardware to test it.

  
### 10. Changing stakeholder requirements: Probability: low, Severity: low 
This is always a possibility even this late. We only recently were informed of the nursing style guidelines, so it's possible that now that the college of nursing seems to be paying more attention to our project they change our requirements.  

By ID5 this is not a problem as we have our scope and project done and there is nothing else to really improve on or to do.
    
**Mitigation Plan**:  
Make sure we have all of the stakeholders requirements when we meet them.  

**Contingency plan**:  
Create a plan to implement the new requirements and implement it. If we are close to the end of a deliverable, wait until after it to implement the new plan.