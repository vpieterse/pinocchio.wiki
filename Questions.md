# Questions

Questions are the building blocks of questionnaires. A question can be re-used in different questionnaires. When a question is added to a questionnaire, an instance of the question, along with it's identified grouping and order number for the questionnaire, is associated with the questionnaire. The order number determines the position of the question in the questionnaire and a question number when the question is displayed in a questionnaire. This association is unique and cannot be changed after respondents have started answering questions in the questionnaire.

A question has a title and a text field. 
*The title is simply a label and is not displayed to the users when answering questions. It is a means of identifying a question when building questionnaires. 
*The text field is the actual question which is displayed to the user as part of a questionnaire. It allows basic HTML formatting. 
Apart from these two basic fields, a question has additional attributes depending on the type of question.

There are five types of questions:
* Label
* Choice
* Rate
* Rank
* Freeform

## Label questions
A label is not really a question. It is simply a means of adding textual instructions to a questionnaire at any point in the questionnaire. It is typically used as a global instruction for a series of questions. For example
> _Rate your interest in each of the following topics_
When part of a survey, it should not be assigned a question number, yet it should have an order number in the questionnaire. No responses are expected for label questions. 

## Choice questions
A choice question is a typical multiple choice question. Apart from the title and text of the question, it has a number of labels. The number of labels associated with a question is unspecified -- theoretically an infinite number of labels can be added to a question.