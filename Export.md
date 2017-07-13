The answers which users had entered to answer the questions in a survey can be downloaded as a simple csv file.

Answers to questions are saved in a model with the following fields:
* **ReponseID** - A unique number automatically assigned to a response.
* **Answer** - This is the actual answer. Depending on the question type this may be any one of the following:
     + an integer
     + a real value
     + a word or short sentence
     + a memo. i.e free form text which may include anything. 
* **QuestionID** - The question id number which was assigned to a question when it was created.
* **LabelID** - Some qustions have labels. This is the label id number which was assigned to a label for a question  when it was created.
* **RoundID** - The id which was assigned to the round when it was created.
* **SubjectUser_ID** - The userID of the person who is reviewed in the question.
* **Repondent** - The userID  of the user who answered the question.
* **BatchID** - A number automatically assigned to a set of responses assicated with a single question answered by a single user.

When data is exported it is associated with a specific round. The following detail is captured in a csv file named using the RoundTitle and a time stamp:

* **ReponseID** - A unique number automatically assigned to a response.
* **Repondent** - The userID  of the user who answered the question.
* **QuestionTitle** - The title which was assigned to a question when it was created.
* **LabelTitle** - The title of the lable (if it exists) which was assigned to a question label when it was created.
* **SubjectUser_ID** - The userID of the person who is reviewed in the question.
* **Answer** - This is the actual answer. Depending on the question type this may be any one of the following:
     + an integer
     + a real value
     + a word or short sentence
     + a memo. i.e free form text which may include anything.

Thes answers are saved in the databse as HTML code. It may thus include commas, semi-colons, quotes, etc. For this reason all data are saved in the file quoted with double quotes. If the reponse itself contains double quotes it is saved as a pair of double quotes. 

Because of the way the survey is implemented to allow users to edit their answers and roll back to old answers, multiple answers to the same question + field pair by one user may exist in the database. When exporting the admin user must have the option to export everything including previous versions of answers, or only the latest.