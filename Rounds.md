### Model
A round consists of the following detail
* Round description
* Starting date
* Ending date
* Questionnaire

A user is associated with a round by being in a team that is associated with the round.

### Creating a new round

Rounds are created by the admin user. When a new round is added, all active users are autmoatically added to the EmptyTeam of the newly created round to enable the team creation in the user-iterface.

### User interface

The user is presented with a complete list of all rounds in which he is a member of a team associated with the round. For each of these the following should be shown
* The description of the round
* The due date of the round
* The status as recorded in the team entry for the user
* A link to view all the members of his/her team associated with the round.

If the round is active (current date is between starting time and ending time of the round) the user should be able to navigate to the associated questionnaire

### Admin interface

The admin user is presented with a complete list of all rounds. For each of these the following should be shown.
* Round description - can edit
* Starting date - can edit
* Ending date - can edit
* Can navigate directly to the teams page associated with the round.
* Questionnaire:
    The following should be possible in terms of the questionnaire associated with the round 
    + can navigate to an edit page to edit the questionnaire
    + can select another questionaire
    + can create a new questionnaire. If this option is executed, it should automatically be associated with the round.