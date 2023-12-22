During this iteration, we will be focusing on UC9: "Create certificates of attendance" 

# Requirements and analysis
For this case, it is required to perform the generation of certificate which validates the assistance of the attendees. In order to perform this, the following steps have to be followed: 
1. **Generation of a PDF document:** Compilation of student's, teacher's, and event data into a PDF file.
2. **Digital signing by the teacher:** Adding the teacher's digital signature to the respective document.
3. **Sending certificates via email:** Emailing the certificate to the corresponding student and storing the signed document in both the student and teacher's records.
![Analysis_Iteration8](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/146176265/29d4b87d-1146-43c5-b166-668fcd78702c)

# Design
![image](https://github.com/AlejandroHoyo/ISO2-2023-A04/assets/92044398/c4800b6f-a52c-462e-af0f-7bb06afda58c)

# Implementation 
Implementation was done based on the class diagram and analysis diagram. New functionalities: generate PDF document, digital teacher's signing and the correct send of documents.

# Testing
An error was found relates to teacher's signature in the document. Fixed and re-updated the implementation with no errors.