# 1. Team Groups 
The group has been divided into two couples and one group of three. Throughout the evolution of the project, we will distribute all responsibilities based on each iteration, allowing everyone to take on various roles. The couples are as follows:

* **G1:** Luis Eduardo Fernández-Medina Cimas, Öykü Sedef Öztürk, Anatoli Zournatzi
* **G2:** Juan Alcazar Morales, Adrián Gómez del Moral Rodríguez Madridejos
* **G3:** Alejandro Del Hoyo Abad, Sergio Pozuelo Martín-Consuegra

To structure our project, we have determined the following assignments for the various roles:

**Manager:** Alejandro Del Hoyo Abad

**Secretary:** Luis Eduardo Fernández-Medina Cimas

# 2. Functional Requirements 

We talked about the project's scope and agreed on the functional requirements for each user category. To clarify the functional requirements listed, we have decided to provide explanations for the functions encompassed by each FR.
* **FR1 - Login and registration:** Enables users to log in and register in the system.  
* **FR2 - Event Management:** Allows organizers to manage various aspects of events.  
* **FR3 - Open a Particular Event:** Organizers can open specific events for attendance and other activities.  
* **FR4 - Register for an Event:** Attendees can register for events of their interest.  
* **FR5 - Calendar management for events:** Attendees can view available events and add them to their personal calendars.  
* **FR6 - Perform Queries:** Allows attendees to perform queries or searches within the system.  
* **FR7 - Generate Reports:** Event Managers can generate various reports related to the events and attendance.  
* **FR8 - Assign Users to Subjects:** Allows managers to assign users to specific subjects or categories.  
* **FR9 - Create Certificates of Attendance:** Organizers can generate certificates of attendance for event participants.  
* **FR10 - Request Certificate:** Attendees can request certificates for the events they have attended.  
* **FR11 - Evaluate an Event:** Enables attendees to evaluate or provide feedback on events.  
* **FR12 - Launch and Manage Queries:** Allows organizers to launch and manage queries within the system for event management.

Next, we've aligned the Functional Requirements (FRs) with their respective Use Cases (UCs) and prioritized these UCs. Our prioritization criteria focus on prioritizing the main information management aspects. Then, for this project, our approach involves focusing on one use case per iteration, allowing us to concentrate our efforts and resources effectively.
| FR   | UC  | Priority | Iteration | Functional Group | Definition                        |
|------|-----|----------|-----------|------------------|-----------------------------------|
| FR1  | UC1 | 1        | 1         | All Users        | Login and registration            |
| FR2  | UC2 | 2        | 2         | Event Organizer  | Event management                  |
| FR3  | UC3 | 2        | 3         | Event Organizer  | Open a particular event           |
| FR4  | UC4 | 3        | 5         | Event Attendee   | Register for an event             |
| FR5  | UC5 | 3        | 4         | Event Attendee   | Calendar management for events    |
| FR6  | UC6 | 3        | 7         | Event Attendee   | Perform queries                   |
| FR7  | UC7 | 6        | 12        | Event Manager    | Generate reports                  |
| FR8  | UC8 | 3        | 6         | Event Manager    | Assign users to subjects          |
| FR9  | UC9 | 4        | 8         | Event Organizer  | Create certificates of attendance |
| FR10 | UC10| 4        | 9         | Event Attendee   | Request certificate               |
| FR11 | UC11| 5        | 10        | Event Attendee   | Evaluate event                    |
| FR12 | UC12| 6        | 11        | Event Organizer  | Launch and manage queries         |

### Iteration Plan
In the beginning phase, called Inception, the goal is to set the project's main goals and start its basic design. The first step, Iteration 1, is about making sure users can sign up and log in. Next, in the Elaboration Phase, the team looks closely at the project's needs and improves the design. This phase includes three steps (Iterations 2 to 4) that deal with managing events, opening specific events, and letting attendees sign up for events. The Construction Phase is about building the main parts of the project. This includes six steps (Iterations 5 to 10), where the team works on features like looking at events, searching, adding events to calendars, reviewing events, putting users in groups, and making attendance certificates. Lastly, in the Transition Phase, the focus is on getting everything ready for use, testing everything thoroughly, and making sure it all works well. This final part has three steps (Iterations 10 to 12), focusing on getting certificates for events, handling searches, and creating reports.

| Phase          | Iterations                        |
|----------------|-----------------------------------|
| Inception      | it0                               |
| Elaboration    | it1, it2, it3, it4                |
| Construction   | it5, it6, it7, it8, it9, it10     |
| Transition     | it10, it11, it12,                 |
# 3. Use Case Diagrams
**Each diagram:**
- Represent Actors as the identified user types.
- Outline Use Cases as the functionalities each actor interacts with.
- Connect actors to their use cases to illustrate the interactions within the system.

## 3.1 Event Organizer
![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/96481313/478231ef-74a1-483f-912d-33deeb4032b0)

## 3.2 Event Manager
![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/96481313/ba149353-af73-4a75-8ba2-0c784f00df49)

## 3.3 Event Attendee
![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/92044398/e3696e81-f81d-4529-8e1f-4da50f20dedf)


## 3.4 Server Aplication
![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/96481313/8b9b8595-e89a-48aa-aa93-916b6d763cec)

# 4. Crucial considerations of the project
For this project, regarding the architecture, our strategy incorporates the design and implementation of both frontend and backend components. The frontend, constituting the presentation layer, will be responsible for visually displaying data to users. This includes the user interface elements, layout, and interaction design aimed at providing an intuitive user experience. On the other hand, the backend, representing the domain layer, will encapsulate the business logic, processing user requests, executing operations, and managing data flow between the server and the frontend. Finally, guaranteeing the persistence of user and event-related data is a critical aspect of our project. To achieve this, the University of Castilla-La Mancha (UCLM) has provided us with a dedicated server located in Toledo. This server acts as the central repository for storing and managing all critical data related to users and events

# 5. Time Estimation 
### System 1: Event Attendee

This system focuses on functionalities that are relevant to all users of the system, particularly attendees.
| REC | UC    | DEFINITION                  | PRIORITY | REQ | ANALYSIS | DESIGN | IMPLEMENTATION | TESTING |
|-----|-------|-----------------------------|----------|-----|----------|--------|----------------|---------|
| FR1 | UC1   | Login and registration      |  1       | 1   | 2        | 4      | 3              | 2       |
| FR4 | UC4   | Register for an event       | 3        | 2   | 3        | 3      | 4              | 1       |
| FR5 | UC5   | Calendar management for events| 3      | 1   | 2        | 3      | 3              | 2       |
| FR6 | UC6   | Perform queries             | 3        | 3   | 4        | 5      | 6              | 4       |
| FR11 | UC11 | Evaluate an event           | 5        | 2   | 3        | 4      | 5              | 3       |
| FR10| UC10  | Request certificate         | 4        | 2   | 3        | 4      | 5              | 3       |

### System 2: Event Manager

This system is focused on functionalities related to the management and oversight of events.
| REC  | UC    | DEFINITION                    | PRIORITY | REQ | ANALYSIS | DESIGN | IMPLEMENTATION | TESTING |
|------|-------|-------------------------------|----------|-----|----------|--------|----------------|---------|
| FR1 | UC1   | Login and registration         | 1        | 1   | 2        | 4      | 3              | 2       |
| FR8  | UC8   | Assign users to subject       | 3        | 4   | 6        | 7      | 6              | 3       |
| FR7 | UC7  | Generate reports of surveys     | 6        | 2   | 3        | 4      | 4              | 2       |
### System 3: Event Organizer

This system includes functionalities specifically designed for users who organize events.
| REC  | UC    | DEFINITION                    | PRIORITY | REQ | ANALYSIS | DESIGN | IMPLEMENTATION | TESTING |
|------|-------|-------------------------------|----------|-----|----------|--------|----------------|---------|
| FR1  | UC1   | Login and registration        | 1        | 1   | 2        | 2      | 2              | 2       |
| FR2  | UC2   | Event Management              | 2        | 2   | 3        | 4      | 4              | 3       |
| FR3  | UC3   | Open an event                 | 2        | 2   | 3        | 4      | 4              | 3       |
| FR9  | UC9  | Create certificates of attendance| 4      | 2   | 4        | 5       | 4              | 2       |
| FR12  | UC12  | Launch and manage queries     | 6        | 2   | 3        | 4      | 4              | 3       |

### System 4: Server
This system encompasses the tasks and operations managed by the server.
| REC | UC | DEFINITION | PRIORITY | REQ | ANALYSIS | DESIGN | IMPLEMENTATION | TESTING |
|-----|----|------------|----------|-----|----------|--------|----------------|---------|
| FR1 | UC1 | Login and registration  | 1 | 3 | 6 | 8 | 7 | 6 |
| FR2 | UC2 | Event Management | 2 | 2 | 3 | 4 | 4 | 3 |
| FR3 | UC3 | Open an event | 2 | 2 | 3 | 4 | 4 | 3 |
| FR4 | UC4 | Register for an event | 3 | 2 | 3 | 3 | 4 | 1 |
| FR5 | UC5 | Calendar management for events | 3 | 2 | 2 | 3 | 3 | 4 |
| FR6 | UC6 | Perform queries | 3 | 3 | 4 | 5 | 6 | 4 |
| FR7 | UC7 | Generate reports | 6 | 2 | 3 | 4 | 5 | 3 |
| FR8 | UC8 | Assign users to subject | 3 | 4 | 6 | 7 | 6 | 3 |
| FR9 | UC9 | Create certificates of attendance | 4 | 2 | 4 | 5 | 5 | 2 |
| FR10 | UC10 | Request certificate | 4 | 2 | 3 | 4 | 5 | 3 |
| FR11 | UC11 | Evaluate events | 5 | 2 | 3 | 4 | 4 | 3 |
| FR12 | UC12 | Launch and manage queries | 6 | 2 | 3 | 4 | 5 | 2 |

| Estimated | Meetings | Buffer Time | TOTAL |
|-----------|----------|-------------|-------|
| 282 | 18 | 10 | 310 |

The total number of time needed to finish iterations is estimated at 310 hours including meetings and buffer time. In order to reduce overall time and cost we decided to work in parallel. We split our team into:
* Requirement analysis: G3
* Design: G1
* Testing: G2

Therefore, with the following planning, all the iterations of the project are supposed to be finished by the 22th of December.

![Calendar](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/146176265/01301d47-25c8-4f64-8c41-a47dbe35fed4)

![total_hours](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/146176265/db16ebe7-7e6d-4e34-b584-eee9d765249b)

[Click here](https://github.com/AlejandroHoyo/ISO2-2023-A04/blob/Documentation/Calendar.ods) to view the calendar.

# 6. Total budget
In this scenario, the payable hours for each team member are determined by their respective roles. Firstly, we have a team comprising two requirement managers who charge at a rate of 100€/hour, totaling 200€/hour as they collaborate on requirements and corresponding analyses. Additionally, we have a second team of three designers, each charging at a rate of 60€/hour, totaling 180€/hour. Lastly, the third team includes one implementers charging at a rate of 30€/hour and one tester at 20€/hour. However, although these people belong to the same group, the number of hours worked by each one is done independently, as shown in the schedule above.

Considering that Iteration 0 involved costs of 1000€ and the final iteration cost 2000€, the calculation is as follows: (60 hours * 200€/hour for requirement managers) + (105 hours * 180€/hour for designers) + (90 hours * 30€/hour for implementer) + (27 * 20€/hour for testers) + 1000€ (Iteration 0) + 2000€ (Final iteration) = 37.140€

Note: Time spent in project update meetings and addressing potential issues during various phases are not taking into account in the calculations as well as it's assumed that no supplementary expenses were added during the project.

# 7. Notes
Due to some feedback, given by Ismael during some lectures, we found some errors in the configuration management page and iteration 0 page. Because of this, the calendar is going to be affected, causing a delay in the analysis, design and implemenation of iteration 1. In addition, the use case diagrams have been upload, as well as, the versioning of the project.