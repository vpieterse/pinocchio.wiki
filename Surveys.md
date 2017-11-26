### Model

A survey is a questionnaire. It typically consists of questions saved in a [question bank](Questions). Different types of questions can be used, for example multiple choice, single field or paragraph. Read more about questions, question types on the [questions](Questions) page. A questionnaire is a set of questions in a specified order.

A questionnaire is associated with zero or more rounds. If the current date is within the scope of the dates specified in an associated round, the questionnaire is active for the users in that active round. 

### User interface

A user can only access a questionnaire if it is associated with a round that is active for the user.  When a questionnaire is active for the particular user, the questionnaire will be opened in edit mode.
When a questionnaire is opened the user's responses that were previously saved are loaded. For each question, the most recent response (if any) which were saved is shown.

In this mode the user can do the following:

* Respond to the questions in the questoinnaire i.e. type answers or select items / values /etc. or edit pervious reponses.
* Save the responses
* Exit the questoinnaire

When the user exits without saving the latest changes, he should be prompted with an option to discard the changes or save them.

When a questoinnaire is inactive (before opening date or after closing date of the round) the questoinnaire is opened in view mode. After the closing date the user can do the following:

*  View the final responses he provided before the closing date of the round of the questionnaire. 
*  View the activated [reports](Reports) for the questions in the questoinnaire.

### Admin interface
The admin user should be able to access a list of questionnaires and perform the following actions:
* Add a questionnaire
* Remove a questionnaire
* Copy a questionnaire
* Edit a questionaire

#### Add a questionaire
The user has to specify a title. The title is need not be unique, but since it is used on the user interface as identifier it should be descriptive and allow easy distiction between different questionnaires. The introduction text may remain empty, but ideally should be entered by the admin user. The introduction text is displayed at the top of the screen to the users when they answer the survey. 

A questionaire without questions is created and the program automatically opens the newly created questionnaire in edit mode. 

#### Remove a questoinnaire
The questionnaire can only be removed if there are no responses to it.

#### Copy a questionnaire
The user has to specify a new title. The description as well as the questions an the order of the questions are copied. 

#### Edit a questionnaire
When in edit mode one can perform the following actions
* Edit the questionnaire title
* Edit the introduction
* Add a question. Pick a question from the list of existing questions or [create a new question](Questions)
* Remove a question. The question remains available in the [question bank](Questions). It is only removed from the specific questionnaire.
* Re-order questions - i.e. move existing questions up and down.
