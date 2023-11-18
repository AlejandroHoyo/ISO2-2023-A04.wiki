# 1. Team Groups 
The group has been divided into two couples and one group of three. Throughout the evolution of the project, we will distribute all responsibilities based on each iteration, allowing everyone to take on various roles. The couples are as follows:

* **G1:** Luis Eduardo Fernández-Medina Cimas, Öykü Sedef Öztürk, Anatoli Zournatzi
* **G2:** Juan Alcazar Morales, Adrián Gómez del Moral Rodríguez Madridejos
* **G3:** Alejandro Del Hoyo Abad, Sergio Pozuelo Martín-Consuegra

To structure our project, we have determined the following assignments for the various roles:

**Manager:** Alejandro Del Hoyo Abad

**Secretary:** Luis Eduardo Fernández-Medina Cimas

# 2. Functional Requirements 
## Functional Groups
We talked about the project's scope and agreed on the functional requirements for each user category. To clarify the functional requirements listed, we have decided to provide explanations for the functions encompassed by each FR.
* **FR1 - Login:** Enables users to log in and register in the system.  
* **FR2 - Event Management:** Allows organizers to manage various aspects of events.  
* **FR3 - Open a Particular Event:** Organizers can open specific events for attendance and other activities.  
* **FR4 - Register for an Event:** Attendees can register for events of their interest.  
* **FR5 - Consult Available Events:** Attendees can view and consult details about available events.  
* **FR6 - Perform Queries:** Allows attendees to perform queries or searches within the system.  
* **FR7 - Add Events to Individual Calendar:** Attendees can add events to their personal calendars.  
* **FR8 - Evaluate an Event:** Enables attendees to evaluate or provide feedback on events.  
* **FR9 - Assign Users to Subjects:** Allows managers to assign users to specific subjects or categories.  
* **FR10 - Create Certificates of Attendance:** Organizers can generate certificates of attendance for event participants.  
* **FR11 - Request Certificate:** Attendees can request certificates for the events they have attended.  
* **FR12 - Launch and Manage Queries:** Allows organizers to launch and manage queries within the system for event management.  
* **FR13 - Generate Reports:** Event Managers can generate various reports related to the events and attendance.

Next, we've aligned the Functional Requirements (FRs) with their respective Use Cases (UCs) and prioritized these UCs. Our prioritization criteria focus on prioritizing the main information management aspects. Then, we have mapped the Use Cases to specific iterations, taking into account the key milestones at each stage.
| FR   | UC  | Priority | Iteration | Functional Group | Definition                        |
|------|-----|----------|-----------|------------------|-----------------------------------|
| FR1  | UC1 | 1        | 1         | All Users        | Login and registration            |
| FR2  | UC2 | 2        | 2         | Event Organizer  | Event management                  |
| FR3  | UC3 | 3        | 3         | Event Organizer  | Open a particular event           |
| FR4  | UC4 | 3        | 4         | Event Attendee   | Register for an event             |
| FR5  | UC5 | 3        | 5         | Event Attendee   | Consult available events          |
| FR6  | UC6 | 3        | 6         | Event Attendee   | Perform queries                   |
| FR7  | UC7 | 3        | 7         | Event Attendee   | Add events to individual calendar |
| FR8  | UC8 | 4        | 8         | Event Attendee   | Evaluate an event                 |
| FR9  | UC9 | 3        | 9         | Event Manager    | Assign users to subjects          |
| FR10 | UC10| 4        | 10        | Event Organizer  | Create certificates of attendance |
| FR11 | UC11| 4        | 11        | Event Attendee   | Request certificate               |
| FR12 | UC12| 5        | 12        | Event Organizer  | Launch and manage queries         |
| FR13 | UC13| 6        | 13        | Event Manager    | Generate reports                  |

### Iteration Plan
In the beginning phase, called Inception, the goal is to set the project's main goals and start its basic design. The first step, Iteration 1, is about making sure users can sign up and log in. Next, in the Elaboration Phase, the team looks closely at the project's needs and improves the design. This phase includes three steps (Iterations 2 to 4) that deal with managing events, opening specific events, and letting attendees sign up for events. The Construction Phase is about building the main parts of the project. This includes six steps (Iterations 5 to 10), where the team works on features like looking at events, searching, adding events to calendars, reviewing events, putting users in groups, and making attendance certificates. Lastly, in the Transition Phase, the focus is on getting everything ready for use, testing everything thoroughly, and making sure it all works well. This final part has three steps (Iterations 11 to 13), focusing on getting certificates for events, handling searches, and creating reports.

| Phase          | Iterations                        |
|----------------|-----------------------------------|
| Inception      | it0                               |
| Elaboration    | it1, it2, it3, it4                |
| Construction   | it5, it6, it7, it8, it9, it10     |
| Transition     | it11, it12, it13                  |
# 3. Use Case Diagrams
**Each diagram:**
- Represent Actors as the identified user types.
- Outline Use Cases as the functionalities each actor interacts with.
- Connect actors to their use cases to illustrate the interactions within the system.

## 1. Event Organizer
![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/92044398/d25623f2-71db-40fb-a7b2-cb371e3f8aae)

**Primary Actor:** Event Organizer

**Use Cases:**
- Event management
- Create events
- Categorize events
- Plan events
- Open an event
- Create certificates of attendance
- Launch and manage queries

## 2. Event Manager
![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/92044398/1051949e-59d9-45c5-bb18-5ef9626695b8)

**Primary Actor:** Event Manager
**Use Cases:**
- Assign user to subjects
- Generate reports

## 3. Event Attendee
![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/92044398/76bd4449-40ba-457c-ab45-f73e1b2970e9)
**Primary Actor:** Event Attendee

**Use Cases:**
- 
- 

## 4. Login
![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/92044398/86c8d585-dc2c-4065-a313-d9c051d3d5fa)

**Primary Actor:** User

**Use Cases:**
- Login
- Register

# 4. Time Estimation 
### Functional Group 1: Event Attendee

This group focuses on functionalities that are relevant to all users of the system, particularly attendees.
| REC | UC    | DEFINITION                  | PRIORITY | REQ | ANALYSIS | DESIGN | IMPLEMENTATION | TESTING |
|-----|-------|-----------------------------|----------|-----|----------|--------|----------------|---------|
| FR1 | UC1   | Login                       | 1        | 1   | 2        | 4      | 3              | 2       |
| FR4 | UC4   | Register for an event       | 2        | 2   | 3        | 3      | 4              | 1       |
| FR5 | UC5   | Consult available events    | 3        | 1   | 2        | 3      | 3              | 2       |
| FR6 | UC6   | Perform queries             | 3        | 3   | 4        | 5      | 6              | 4       |
| FR7 | UC7   | Add events to individual calendar | 3   | 1   | 2        | 3      | 3              | 2       |
| FR8 | UC8   | Evaluate an event           | 6        | 2   | 3        | 4      | 5              | 3       |
| FR11| UC11  | Request certificate         | 4        | 2   | 3        | 4      | 5              | 3       |

### Functional Group 2: Event Manager

This group is focused on functionalities related to the management and oversight of events.
| REC  | UC    | DEFINITION                    | PRIORITY | REQ | ANALYSIS | DESIGN | IMPLEMENTATION | TESTING |
|------|-------|-------------------------------|----------|-----|----------|--------|----------------|---------|
| FR1  | UC1   | Login                         | 1        | 1   | 2        | 2      | 2              | 2       |
| FR9  | UC9   | Assign users to subject       | 3        | 4   | 6        | 7      | 6              | 3       |
| FR13 | UC13  | Generate reports of surveys   | 6        | 2   | 3        | 4      | 4              | 2       |
### Functional Group 3: Event Organizer

This group includes functionalities specifically designed for users who organize events.
| REC  | UC    | DEFINITION                    | PRIORITY | REQ | ANALYSIS | DESIGN | IMPLEMENTATION | TESTING |
|------|-------|-------------------------------|----------|-----|----------|--------|----------------|---------|
| FR1  | UC1   | Login                         | 1        | 1   | 2        | 2      | 2              | 2       |
| FR2  | UC2   | Event Management              | 2        | 2   | 3        | 4      | 4              | 3       |
| FR3  | UC3   | Open an event                 | 3        | 2   | 3        | 4      | 4              | 3       |
| FR10 | UC10  | Create certificates of attendance | 4   | 2   | 4        | 5      | 4              | 2       |
| FR12 | UC12  | Launch and manage queries     | 5        | 2   | 3        | 4      | 4              | 3       |

## Functional Grouping
| REC | UC | DEFINITION | PRIORITY | REQ | ANALYSIS | DESIGN | IMPLEMENTATION | TESTING |
|-----|----|------------|----------|-----|----------|--------|----------------|---------|
| FR1 | UC1 | Login | 1 | 3 | 6 | 8 | 7 | 6 |
| FR2 | UC2 | Event Management | 2 | 2 | 3 | 4 | 4 | 3 |
| FR3 | UC3 | Open an event | 3 | 2 | 3 | 4 | 4 | 3 |
| FR4 | UC4 | Register for an event | 2 | 2 | 3 | 3 | 4 | 1 |
| FR5 | UC5 | Consult available events | 3 | 1 | 2 | 3 | 3 | 2 |
| FR6 | UC6 | Perform queries | 3 | 3 | 4 | 5 | 6 | 4 |
| FR7 | UC7 | Add events to individual calendar | 3 | 1 | 2 | 3 | 3 | 2 |
| FR8 | UC8 | Evaluate an event | 6 | 2 | 3 | 4 | 5 | 3 |
| FR9 | UC9 | Assign users to subject | 3 | 4 | 6 | 7 | 6 | 3 |
| FR10 | UC10 | Create certificates of attendance | 4 | 2 | 4 | 5 | 5 | 2 |
| FR11 | UC11 | Request certificate | 4 | 2 | 3 | 4 | 5 | 3 |
| FR12 | UC12 | Launch and manage queries | 5 | 2 | 3 | 4 | 4 | 3 |
| FR13 | UC13 | Generate reports | 6 | 2 | 3 | 4 | 5 | 2 |
| FR14 | UC14 | Edit or delete an event | 2 | 2 | 3 | 4 | 4 | 2 |

| Estimated | Meetings | Buffer Time | TOTAL |
|-----------|----------|-------------|-------|
| 247 | 18 | 10 | 275 |

The total number of time needed to finish iterations is estimated at 275 hours including meetings and buffer time. In order to reduce overall time and cost we decided to work in parallel. We split our team into:
* Requirement analysis: G3
* Design: G1
* Testing: G2



