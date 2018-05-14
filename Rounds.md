In essence a round is an instance of a survey. It is, however, possible to have a round which is an instance of an empty survey.

### Model
A round consists of the following detail
* Round description
* Starting date
* Ending date
* Questionnaire

A user is associated with a round by being in a team that is associated with the round.

### Creating a new round

Rounds are created by the admin user. After a new round is added, users have to be added to teams for the round to grant them access to the questionnaire associated with the round.

## Questionnaire

The admin user controls the questionnaire associated with the round. The following should be possible in terms of the questionnaire associated with the round from an admin point of view 
* can navigate to the edit page to edit the questionnaire (only when not locked; see [Questionnaires](Surveys) )
* can select another questionnaire
* can create a new questionnaire.  If this option is executed, it should automatically be associated with the round.

Once the **starting time** of a round has expired the questionnaire associated with the round should be locked. This means that the content of the questionnaire should not be changed once the round has started. Read more in [Questionnaires](Surveys) 


### Interfaces
#### User interface

The user is presented with a complete list of all rounds with valid starting dates *and* non-empty questionnaire, in which he is a member of a team associated with the round. For each of these the following should be shown
* The description of the round
* The due date of the round
* The status as recorded in the team entry for the user
* A link to view all the members of his/her team associated with the round.
* A link to the questionnaire. This link should only be clickable if the round is active i.e. the current date is between starting time and ending time of the round.

#### Admin interface
The admin user is presented with a complete list of all rounds including those with empty starting dates and/or empty questionnaire. For each of these the following should be shown.
* Round description - can edit
* Starting date - can edit
* Ending date - can edit
* Can navigate directly to the teams page associated with the round.
* Can control the questionnaire
