
During this iteration, we will be focusing on the UC6: Perform queries

# Requirements and analysis
For this use case, it would be required that the attendees are able to perform several queries related to the visualization of the events. More specifically, they should at least be able to perform the following operations:
* Allow users to filter and view the availability of various events to identify the busiest ones based on attendance or scheduled activities
* Enable users to specifically view the availability status, attendance, or scheduled resources for a particular event of interest
* Provide users with the ability to set date ranges for planned events. This enables them to check if any events are scheduled within their specified timetable, allowing the opportunity for potential attendance.

This could be summarized in the following analysis diagram:
![analysis_diagram_iteration7](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/146176265/ea0077a6-4e7f-40fb-b23c-a6a8f51daae9)

# Design 

![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/92044398/e2707f18-f5ab-4120-b0cb-f98386301c46)

# Implementation

New functionality available to the user: perform queries in order to found the events that matched your search, for instance, by date range and, also a new characteristic of the event, by the capacity of the room. This new feature belongs to the implementation of the use case 6 (UC&).

# Testing 

Some bugs appeared during the testing of the new functionalities, an error caused some events to not been included in the proper queries they belong to. The bug was found in several minutes and, later, fixed. No more bugs found in the second test.
