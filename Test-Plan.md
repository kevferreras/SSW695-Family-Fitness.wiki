# Testing Strategy
The testing strategy for this project will focus on leveraging unit testing for defect prevention and removal.

The testing team will utilize unit testing to test class methods, and functions within the application. Efforts 
will be focused on high-priority, high-risk, and commonly used features and processes.

# Testing Scope
The test scope of this project will focus on ensuring proper functionality of source code for the front-end and back-end. Not included in the scope of this test plan are features that are identified as low-priority, as well as features that are identified as low-risk. 

Tests will be prioritized based on the following criteria: 
* High priority requirements
* High-risk areas that contain higher complexity features
* Features/Configurations predicted to be most often used by end-users

# Testing Approach
_Key Risk(s)_
* _Timing_: This project faces the challenge of a condensed timeline, therefore impacting the ability to perform additional testing such as performance, usability, and security.

_Pass/Fail Criteria_
* Each test item will have defined expectations. “Pass” status will be given to a test item if its actual results match the expected results defined by the testers. Conversely, “Fail” status will be given to a test item if the actual results do not match the expected results.

_Entry/Exit Criteria_
|**Entry Criteria** | **Exit Criteria** |
| :--|:--|
| Testing environment and adequate test data is available | 100% of unit tests are executed | 
| The code that is to be tested compiles successfully | 100% of unit tests passed |

_Testing Tools_
* To conduct our testing, the test team will be utilizing the following tools:
* * XUnit testing framework
* * Travis CI

_Automation Strategy_
* The automation strategy for our test plan will include leveraging automation tools such as the XUnit Test Harness, and Travis CI for continuous integration and automated builds.

_Tests to be Performed_
* _Unit testing_
* * Methodology: test small parts of the functionality of a method/function
* * Technique: leverage the XUnit test harness

# The Application's Readiness for Final Presentation
* The application will be determined as ready for final presentation once all major features are implemented, and all unit tests have met their exit criteria.

# Approvals
* All members of the team should approve the test plan.









