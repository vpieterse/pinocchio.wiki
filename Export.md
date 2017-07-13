The answers which users had entered to answer the questions in a survey can be downloaded as a simple csv file.

Answers to questions are saved in a model with the following fields:
* **ReponseID** - A unique number automatically assigned to a response.
* **RoundLabel** - The label which was assigned to the round when it was created.
* **QuestionLabel** - The label which was assigned to a question when it was created.
* **Repondent** - The userID  of the user who answered the question.
* **QuestionField** - Depending on the type of question this could be one of the following:
     + the UserID of member of the team who is reviewed
     + a text specifier 
     + empty
* **Answer** - This is the actual answer. Depending on the question type this may be any one of the following:
     + an integer
     + a real value
     + a word or short sentence
     + a memo. i.e free form text which may include anything. 

This answers are save in the databse as HTML code. It may thus  (which may include commas, semi-colons, quotes, etc.). For this reason the whole reponse is quoted with double quotes. If the reponse itself contains double quotes it is escaped using   

When data is exported it is associated with a specific round. 

Because of the way the survey is implemented to allow users to edit their answers and roll back to old answers, multiple answers to the same question + field pair by one user may exist in the database. When exporting the admin user must have the option to export everything including previous versions of answers, or only the latest.