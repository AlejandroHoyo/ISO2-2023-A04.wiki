For this iteration, we will be focusing on the development of the functionality related to UC3:"Open a particular event"

# Requirements and Analysis 
In this case, the event organizer must be able to collect student attendance. Moreover, depending on the situation, there are several ways to carry out this: 
* Accessing an event provides the option to specify its nature: online or in-person.
* For in-person events, users can use their device's geolocation to pinpoint the exact School or Faculty location.
* Attendance for online events involves generating a PIN or QR code for student registration.
* In addition to online options, in-person events, if available, allow a Bluetooth connection through the staff member's application.
* Students have the flexibility to register for in-person events using any of these three methods: geolocation, PIN/QR code, or Bluetooth connection.

The following analysis diagram summarized the aforementioned requirements. 

  
![analysis_diagram_UC3](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/146176265/3ef0d568-ed98-4658-a826-4cafbe84b7eb)


# Design

![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/92044398/6c176233-621c-4179-9d86-7990c24f1e2e)


# Implementation

In this iteration we had create new classes to manage whenever an event is online and the attendance to these events, being in-person or online and implementation of new functionalities and new classes in presentation and the Attendee class in Domain. In addition, new classes are added to the persistence to work with the database.  

# Testing 

We have to fix an error in the nomenclature of the package's name. Everything fix and tested correctly