# Solution Overview
The overall characteristics of our proposed architecture solution are as follows:
* **Type of application:** We will implement a hybrid application approach so that our application is able to run on web page and mobile app platforms
* **How it will be hosted:** We will be leveraging AWS to host our application
* **Type of users:** The type of users for this application will be Admin users and End-users

# Technology Stack
Below is the technology stack that we have identified as appropriate for our solution:
* **Tools:** VS Code, GitHub, GitLab(DevOps), Database(SQL)
* **Languages:** Python, Javascript, HTML/CSS, SQL, Linux Shell Script
* **Frameworks:** React Native, Django
* **Infrastructure (hosting platform):** AWS

# Solution Design
## Context View
![image](https://user-images.githubusercontent.com/63133474/193476656-062ef772-1841-4fb4-b22c-6fc5a4735187.png)


## Container View
![Family Fitness UML - Updated Container Diagram](https://user-images.githubusercontent.com/69846819/198846640-1aeab716-036e-43b9-94d6-4bd725221c3c.png)


# Non-Functional Requirements
## Availability: 
* The server shall be available from 2:00am to 11:59pm every day.
* The server can be down for maintenance between midnight to 1:59am every day.
* The server shall be capable of restarting in < 5 minutes.
 
## Performance:
* The website shall have a maximum response time of < 500ms.

## Quality:
* The code shall be written cleanly and well commented.

## Scalability: 
* The hybrid application shall be capable of scaling to handle up to 100 simultaneous users.

## Security:
* The website shall be resistant to injection attacks.
* The website shall be resistant to unauthorized logins.

## Testability:
* The hybrid application code shall be written to handle unit testing.
* The hybrid application code shall pass testing when its passing percentage threshold is met.

## Usability:
* The hybrid application shall be easy to navigate.

# Assumptions
Some assumptions that we have identified about the architecture are as follows:
* We assume the architecture does not need to support more than 100 users during the time of this course.
* We assume we will be utilizing a free-tier AWS server during the time of this course.
* We assume we will not be implementing any load balancing or other similar server features/tools.



