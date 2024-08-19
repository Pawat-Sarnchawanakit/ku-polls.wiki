# KU Polls Project Plan 

Author:  Pawat Sarnchawanakit  
Revised: 19 Aug 2024

## Statement of Work

The project will produce a web application for conducting polls and surveys that satisfies 
the requirements as specified in [Requirements](https://github.com/Pawat-Sarnchawanakit/ku-polls/wiki/Requirements).  
The application will be written in Python and runnable
on Windows, Linux, or MacOS hosts containing the required software.

## Development Process

Development will use an iterative process with as many iterations as needed.  
Each iteration has a length of two days, on Wednesday and on Sunday every week.  

## Project Documents

Project documents and technical documents are stored in the project wiki on Github.

Project documents include:
- Project Plan
- [Requirements](https://github.com/Pawat-Sarnchawanakit/ku-polls/wiki/Requirements)
- [Vision and Scope](https://github.com/Pawat-Sarnchawanakit/ku-polls/wiki/Vision) statement
- Iteration Plan for each iteration
- Summary of Retrospectives
- Software design documents

Tasks and other work for each iteration are recorded in a Github Project attached to the repository. The Github Project contains a Task Board for each iteration. 

Github issue tracker is used to record defects and other issues. 

## Workflow

Each iteration starts on Monday and ends on Sunday. 

- At the start of each iteration, the Vision, Project Plan, and Requirements are reviewed and updated. 
- A goal for the iteration and at least 1 milestone are defined and written in the Iteration Plan.
- Major work for the iteration is defined and recorded in the Iteration Plan.
- The application design is reviewed and revised (if needed) for new features to be added. 
- The Iteration Plan, including the goal, milestone(s), and major work, is added to the wiki.
- Tasks are defined and written in the Project Backlog on Github.
- A Github *Task Board* for this iteration is created to track work in this iteration.
- *Github Flow* is used to manage code. 
  - For each iteration a new branch is created from `main` and work is committed to that branch.
  - At the end of the iteration, after the work is tested a Pull Request is opened to initiate a final review.  
  - When the work is satisfactory, the branch is merge into `main` and the Pull Request is closed. *Note: Github can do both of these in one click.*
- Defects and other issues are recorded in a Github *Issue Tracker*.
  - *Note: Github can automatically add Tasks to the issue tracker, too.*

## Technology and Tools

- The application is written in Python using the Django web framework.
- Github for source code management, issue tracking, and automated testing.
- Github Wiki for project documents.
- Github Project for backlog, task planning, and iteration task boards.
- Neovim for coding and running tests.
- Discord app for chatting, asking programmers for help, and playing games with friends.


## Timeline

|   Week    | Major Work and Features |
|:---------:|-------------------------|
|     1     | Learn fundamentals of creating a web application using Django. |
|           | Poll creator is able to create the poll using yaml. |
|           | Poll creator is able to preview the poll and see the poll. |
|           | The created poll including the questions are saved to the database. |
|     2     | Visitor is able to answer questions in polls and submit them. |
|           | The answers are saved to the database. |
|           | Each poll may have an end date that is the final date for submitting the answers. |
|           | Poll creator is able to see the responses stats of their polls |
|     3     | Add authentication in order to vote. A poll creator must authenticate ("log in") to create a poll. |
|           | An authenticated user can view and change his/her previous "vote". |
|           | Poll creators may limit the poll to only authenticated users. |
|           | Displays a list of active polls in the home page |
|     4     | Apply styles. |
|           | Ensure application is runnable on different operating systems. |
|           | Create and test installation instructions. |
|           | Review, document, and cleanup all code. |

### Milestones

| Iteration | Milestone |
|:---------:|-----------|
|     1     | Poll creators can create and preview polls using yaml. |
|           | The poll can be viewed later. |
|     2     | Visitor is able to answer questions in polls and submit them. |
|           | Each poll may have an end date that is the final date for submitting the answers. |
|           | Poll creators can view the response stats. |
|     3     | Poll creators may limit the poll to only authenticated users. |
|           | Username-password authentication works. |
|           | Displays a list of active polls in the home page. |
|     4     | Application runs on platforms meeting the software requrements. |
|           | Installation includes data to easily create initial user credentials and poll questions. |

