This document provides information on the different team roles and responsibility.

The following questions should be answered in this documentation :
* What is my responsibility?
* When should I take responsibility?
* How can I validate my work?
* What / Who can be resourceful for my role?


***
# Role : Product Manager
Assignee : Judy

### Responsibilities : 
* Reliable for submitting everything on time. The Product Manager should collect each team member progress to point out risks of delays. If a risk is raised, the Product Manager should assign other team members to help out on that specific point.
* Reliable for decisions. The Product manager should be part of all key decisions made to this project. He/Her is reliable to make sure every part of the projects are consistent together. The Product Manager should provide feedbacks on every steps of the designs. 
* Reliable for resource balancing. The Product manager should evaluates the resource necessary to complete features and assign tasks. (Is reliable to plan resource).
* Reliable for GitHub Management. The Product Manage should make sure the team GitHub and ZenHub are kept up to date and that they contain proper information. 

### Milestones : 
* When? **Beginning of the sprint** : Make sure all tasks are assigned and that everybody knows the solution they have to implement.
* When? **During the sprints** : Collect progress on each tasks and provide help if needed.
* When? **End of sprints** : Re-assign tasks if needed, assemble different report parts together. Make sure the GitHub / Zenhub is ready to move to next sprint. Assigned unresolved bugs (and decide which should be resolved).

** Who can help you? Everyone helps you, you help everyone **


***


# Role : Production Engineer
Assignee: Mahmoud

### Responsibilities : 
* Reliable for having a working product. The Production Engineer should be the only member allowed to merge pull requests. He is reliable for the consistency between Front-End / Back-End.
* Reliable for raising bugs. Upon testing other members features, The Production Engineer should open GitHub issues when he finds a software bug. 
This GitHub issue should contain the following information : 
1. Name : [BUG] - [feature] : short-description.
2. Description : The use case that led to this bug (what actions were taken to meet this bug).
3. Priority : (High, Medium, Low, Extra-Low)
4. Assignee : The person who is responsible for coding the feature

### Milestones : 
* When? ** Towards end of sprints ** : Merge pull requests, raise bugs, continuous integration and continuous deployment. (feature should be tested and deployed ASAP)

** Who can help you? Software Reliability Engineer, Software Quality Engineer **


***


# Role : Software Reliability Engineer
Assignee: Kewen

### Responsibilities : 
* Reliable for software reliability. The Software Reliability Engineer should provide each member directions on how to test their feature. 
* Reliable for tests. The Software Reliability Engineer is reliable for providing team member assistance with writing automated tests. If some test are deprecated, he has to correct them. 
* Reliable for coverage. The Software Reliability Engineer needs to make sure that tests cover a reasonable amount of codes. (we want at least 60% of code coverage).
* Reliable for acceptance testing. He his reliable for making sure every GitHub issues in a current sprint has extensive and detailed acceptance criteria's. To provide the best test-cases, this work needs to be done with the help.

** Who can help me? Analyst, Architect, UI-UX Engineer. **

### Milestones : 
* When? Beginning of the sprints : Every User-Story has acceptance criteria's.
* When? End of sprints : Assert good code coverage of the tests.

** Who can help you? Architect, UI UX Engineer, Analyst**


***


# Role : Architect
Assignee: Jacob

### Responsibilities : 
* Reliable for pattern designs. The architect should be reliable for submitting the proper diagrams. He should also make sure that design are respected on pull requests.
* Reliable for design quality. The architect should be making sure he/her gets feedback on every designs he make. We should try to make the feedback loop as small as we can. (Weekly updates).
* Reliable for research on third party tools. The architect should provide solution on features that requires external tools. He should make sure that these tools are reliable and well documented.

### Milestones :
* When? **During the Sprint** : Should create the architecture diagrams for the next sprint and schedule meetings to get feedback.
* When? **At the end of the Sprint** : Should make sure all diagrams are done and accepted by at least _2 other team members (including the Product Manager)_ for the upcoming Sprint. Review pull request to make sure designs are implemented.

** Who can help me ? Analyst, Database Engineer **

***


# Role : Database and Security Engineer 
Assignee: Ramzi

### Responsibilities : 
* Reliable for Data Authenticity. He/Her should make sure that data from a specific user cannot be modified by any other users.
* Reliable for Vulnerability. Her /Her should make sure that no secrets / sensitive data is made public.
* Reliable for Data Persistency. He/Her should make sure that all the data in the database make-sense in their context. (Email stored in username?, etc.). He should also make sure that no data is lost in transactions with databases.
* Reliable for Data Quality. He/Her should make sure that clean data is available in production for demo purposes.

### Milestones : 
* When?  ** During the sprint ** : Test data authenticity and persistency.
* When? ** At the end of the sprint ** : Make sure clean data is available, check and corrects sonar cloud vulnerabilities and security issues.

** Who can help me ? Software Quality Engineer, Production Engineer  **


***


# Role : Software Quality Engineer
Assignee: Jasmin

Resolve bugs.


***


# Role : Analyst
Assignee: Eyal

### Responsibilities : 
* Reliable for solution analysis. The analyst should make sure all GitHub issues _for the next sprint_ contains detailed steps / solutions. The GitHub issue should have a specific data-flow explanation for each feature.
* Reliable for solution quality. The analyst should plan meetings with other team members to get feedbacks and help for finding proper solutions. Once done with the requirements gathering / analysis, the Analyst should ask approval by the Product Manager.
* Reliable for GitHub issues. The analyst is reliable for writing clean and detailed github issues. They should each contains the following template :
1. As X I want this ... because
2. Different solutions to the problem.
3. Chosen solution + brief explanation. (why this solution).
4. List of all sub tasks needed to achieve the goal.

### Milestones : 
* When ? **Beginning of the sprints** : Schedule analysis sessions with different team members. Get the requirements for the user story.
* When ? **During the sprints ** : Fill out the GitHub issues and validate with Product Manager.
* When ? ** At the end of sprint ** : Make sure all features that will be tackled in the next sprint are completely analyzed. 

** Who can help me? Architect, Database Engineer, Software Reliability Engineer **

*** 


# Role : UI/UX Engineer
Assignee : Maya

### Responsibility : 
* Reliable for UI designs. He/Her should make sure all features have a prototype / design.
* Reliable for UX designs. He/Her should make sure that the flow of events to accomplish one task is easy and intuitive. The UI UX engineer should provide details.
* Reliable for UI components. Her / Her should make the custom components are easily reusable and they are not being duplicated. He/Her should provide assistance to other members on how to fix styling in their page.
* Reliable for design quality. The UI UX Engineer should collect feedbacks on his designs. He/Her should schedule meeting times to present the design to other members (1 or 2 per design). Each designs must be approved by the Product Manager.

### Milestones : 
* When? ** Beginning of sprints ** : start designs due for the upcoming sprints and schedule meetings for feedbacks.
* When? ** During sprints ** : Get designs approve by Product Manager
* When? ** At the end of the sprints** : Make sure all designs are completed for the upcoming sprints.

** Who can help you? Database Engineer, Software Quality Engineer, Architect **