In this section, we will carry out the configuration plan our project will follow.

# 1. Branches 
After a talk with ismael, we changed our approach on the versioning of our project to the following:
We identified 12 functional requirements so, we decided to create the following branches:
* 12 branches in total, 1 for implementation of each interaction (e.g. iteration1).
* In addition, we will do the testing of each interaction in the same branch (e.g. it1-testing) to maintain the context of each iteration in a single branch. We all agree that in this way we are going to organize it in a better way the sequential iterations.
* 1 documentation branch for files needed for wiki.
* 1 main development branch-where the iteration will be merged.
* 1 release branch where stable code will live.

# 2. Versioning 
The format that is going to be used for versioning is M.m.p (Major.Minor.Patch). Starting in the version number 0.0.0 and in each iteration we will increasing the number "Minor", e.g.:
* iteration 1 - v.0.0.0
* iteration 2 - v.0.1.0
* .....
* iteration 12 - v.0.11.0

In the case of any error appearances or bug that have to be fix we will solved or errors and bugs on corresponding test branch and the "Patch" number will be increased, e.g.:
* An error in testing it2 that leads us to fix 3 bugs: v.0.1.3
* 10 bug fixes in iteration 8: v.0.7.10

With the completion of each iteration testing, commits will be done in each branch and we will move forward to the next iteration, specifying the version of the code that depends on the bug fixes in each iteration after the testing of each iteration.
1. Iteration 1: v.0.0.0 -> v.0.1.0
2. Iteration 2: v.0.1.0 -> v.0.2.0
3. Iteration 3: v.0.2.0 -> v.0.3.0
4. Iteration 4: v.0.3.0 -> v.0.4.0
5. Iteration 5: v.0.4.0 -> v.0.5.0
6. Iteration 6: v.0.5.0 -> v.0.6.0
7. Iteration 7: v.0.6.0 -> v.0.7.0
8. Iteration 8: v.0.7.0 -> v.0.8.0
9. Iteration 9: v.0.8.0 -> v.0.9.0
10. Iteration 10: v.0.9.0 -> v.0.10.0
11. Iteration 11: v.0.10.0 -> v.0.11.0
12. Iteration 12: v.0.11.0 -> v.0.12.0

Moreover, please note that we have chosen not to change the major version because we are
adding new functionalities that are compatible with the previous version.

Finally, to identify the current system and functional requirement that has been worked in
each iteration, every commit message will include the functional requirement developed and
what systems it affects.


In this section, we will carry out the configuration plan our project will follow.

# 1. Branches 
e get to the conclusion that for each iteration we will develop one functional requirement.
We identified 12 functional requirements so, we decided to create the following branches:
* 12 branches in total, 1 for implementation of each interaction (e.g. iteration1).
* In addition, we will do the testing of each interaction in the same branch (e.g. it1-testing) to maintain the context of each iteration in a single branch. We all agree that in this way we are going to organize it in a better way the sequential iterations.
* 1 documentation branch for files needed for wiki.
* 1 main development branch-where the iteration will be merged.
* 1 release branch where stable code will live.

# 2. Versioning 
The format that is going to be used for versioning is M.m.p (Major.Minor.Patch). Starting in the version number 0.0.0 and in each iteration we will increasing the number "Minor", e.g.:
* iteration 1 - v.0.0.0
* iteration 2 - v.0.1.0
* .....
* iteration 12 - v.0.11.0

In the case of any error appearances or bug that have to be fix we will solved or errors and bugs on corresponding test branch and the "Patch" number will be increased, e.g.:
* An error in testing it2 that leads us to fix 3 bugs: v.0.1.3
* 10 bug fixes in iteration 8: v.0.7.10

With the completion of each iteration testing, commits will be done in each branch and we will move forward to the next iteration, specifying the version of the code that depends on the bug fixes in each iteration after the testing of each iteration.
1. Iteration 1: v.0.0.0 -> v.0.1.0
2. Iteration 2: v.0.1.0 -> v.0.2.0
3. Iteration 3: v.0.2.0 -> v.0.3.0
4. Iteration 4: v.0.3.0 -> v.0.4.0
5. Iteration 5: v.0.4.0 -> v.0.5.0
6. Iteration 6: v.0.5.0 -> v.0.6.0
7. Iteration 7: v.0.6.0 -> v.0.7.0
8. Iteration 8: v.0.7.0 -> v.0.8.0
9. Iteration 9: v.0.8.0 -> v.0.9.0
10. Iteration 10: v.0.9.0 -> v.0.10.0
11. Iteration 11: v.0.10.0 -> v.0.11.0
12. Iteration 12: v.0.11.0 -> v.0.12.0

Moreover, please note that we have chosen not to change the major version because we are
adding new functionalities that are compatible with the previous version.

Finally, to identify the current system and functional requirement that has been worked in
each iteration, every commit message will include the functional requirement developed and
what systems it affects.