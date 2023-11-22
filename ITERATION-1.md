In this iteration, we will be focusing on the development of the functionality related to UC1:"Login and registration"
# Requirements and Analysis
To meet this requirement, our system must enable user login, accommodating attendees, organizers, and managers (which are not mutually exclusive roles), registration, and validation of credentials. To enhance security, especially for UCLM applications, we plan to integrate Microsoft Authenticator. This will link to user accounts and prompt for a two-digit number every two weeks after the initial login on a particular device. This added layer of authentication will significantly enhance the reliability and security of our application. All this data will be securely stored and managed on our server to ensure seamless access and authentication processes.

The diagram provided below illustrates the previously described analysis.
![UC1_Analysis](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/146176265/c2074bb4-7662-4a51-9304-31e0d6808b40)

# Design

The class diagram provides a high-level overview of the login system, categorizing the system components into three main sections: Presentation, Domain, and Persistence.

![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/92044398/ea28c9ea-027a-4d20-9ee7-6abc034fb4a7)


# Implementation

# Testing