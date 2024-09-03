## Iteration 1 Domain Model
![it1](https://github.com/user-attachments/assets/6de0d39a-8fec-46ce-ba87-2695c9a25f12)
The response contains the response to a poll with key being the question name and value being the response answer.   
When a user logs in, a Session is created for that user with a random `session`.  
## Iteration 3 Domain Model
![Domain_Model_It3](https://github.com/user-attachments/assets/cec8c899-995e-43f1-91b6-0646e1aef6d4)  
Switched to use Django's builtin authentication App.  
Added `end_date` from iteration 2.  
A Poll contains multiple questions.  
A Response contains reference to a Poll, in a field called `question`.  
The question name is stored in a field called `key`.  
The answer to the question is in a field called `value`, which may be a choice name or short answer.  
How to get number of votes for a poll's choice?  
```py
def votes(poll: Poll, choice: str) -> int:
        """Return the total number of votes for a choice."""
        return Response.objects.filter(key=choice, question=poll).count()
```