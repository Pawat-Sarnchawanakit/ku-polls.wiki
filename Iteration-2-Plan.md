# Goal
Add an end time where the poll won't accept any more answers.  

# Milestone
- Added end date
- Implemented `is_published` function
- Implemented `can_vote` function
- Implemented tests for `is_published` and `can_vote`
- Used "Django Messages Framework" to display error message when navigating to an invalid poll.
- Implemented using tables to align responses in responses page.

# Features
- End date where the poll won't accept any more answers.
- Move logic like into methods like `is_published` and `can_vote`.
- Unit tests for `is_published` and `can_vote`
- Display error message when navigating to an invalid poll.
- Align responses in the responses page.


# Acceptance Criteria
Polls can be created with an end date where it no longer accepts responses.
Responses are aligned in the response page.
Error message is displayed when navigating to an invalid poll.