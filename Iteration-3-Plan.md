# Goal
Login, logout system with login/logout buttons that can be reached in most pages.  
Creator can make a poll that allow only authenticated user to vote.  
An authenticated user gets only 1 vote per poll.  
However, they can change their answers while the poll is open.  
The previous answers will be saved and be re-selected once the user goes on the poll page.  

# Milestone
- Added authentication system.
- Created UI for authentication, login, logout forms and buttons.
- Write tests for and rewrite tests to conform to the new authentication system.
- Implemented 1 vote policy.
- Implemented a way to pass previous votes to the poll client.  
- Implemented visual confirmation.

# Features

- A visitor must authenticate (login) in order to submit a vote or change his vote(s).
- An authenticated user gets only 1 vote per poll.
- A user can change his vote on a poll during the voting period and his new vote replaces his old vote.
- If a user selects a poll he already voted on, the list of choices shows which choice he/she previously selected. For example, a radio button is selected for his previous choice.
When a user submits a vote there is visual confirmation of his vote, such as a message on the results page “Your response has been recorded”.
- A visitor can login and logout.
- A link for “Login” or “Logout” is shown on most or all web pages using the buttons in the top bar.
- Anyone can view the list of polls and poll results (same as before)
- Logging of important events: login, logout, failed login, and submitting a vote.


# Acceptance Criteria
Polls can be created where only authenticated users are allowed to vote.  
Visitors can login and logout using login/logout buttons available in most pages.  
An authenticated user gets only 1 vote per poll, however, they can change their answers while the poll is open.  
The previous answers will be saved and be re-selected once the user goes on the poll page.  
The app emits logs about login, logouts, failed logins, and submission.  