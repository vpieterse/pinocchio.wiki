The team admin page is accessable only if the person logged in has admin rights. It provides access to the following functionality

* View teams
* Create a new team
* Add users to an existing team
* Remove a member from a team
* Move members between teams

### View teams

The basic interface is different for users and admins.

#### User
The user should be presented with a list of all teams he/she belongs to. When selecting a team in this interface all details regarding the members in the chosen team is shown. 

The user cannot change any data but should be able to perform the following actions:
* Open the personal [profile page](Pofile) of any member 
* Download the contact details of all the members of the team to a csv file

#### Admin
The admin user is presented with an interface showing all rounds. When opening a round it should provide the interface for managing the members as described in the remainder of this section. A pane showing all members not in teams for the specific round is always visible. If this list is empty the fact should be stated in a message.

The list of all teams are shown at the right. Teams can be opened and closed. One team at a time can be opened. When opened, the member list is shown and functionality to move people into the team or out of the team is provided. When closed, only the name of the team as well as the number of members in the are shown. The list of teams should be filterable.

### Create a new team

A team is associated with a round. Teams can only be created for valid rounds. To create a team:
1. Select the round from the dropdown list of exsiting rounds or create a new round by clicking on the + button next to the dropdown list of rounds and fill in the details. The dates may be left empty.
2. In the teams panel click the + next to Add and provide a name for the team.
3. Once the team exsists one can add members to it as described in the next section.

### Adding users to a team

Only registered users that are not yet allocated to a team can be added to a team. To add a user to a team
1. Select the team by clicking on its name in the teams panel
2. Click on the > icon to next to the user in the user list to add him/her to the team.

### Remove a member from a team
A member is removed simply by clicking on the x icon in the team list where he/she is listed.


### Change team members
Apart from adding and removing members from teams, no other changes are possible. To move a person from one team to another, the admin can remove him/her from the one team and in a next step add him/her to the other team.

### Allocating a batch of users to teams

One can allocate a batch of users to teams via csv upload. Only existing users may be added to teams. If the csv refers to teams that does not exsist, the user should be prompted with an option to create such team. The same applies to a round that does not exist.

The csv file should be a comma seperated text file in the following format:
 
> A header row with the following names in this order:
> user_id, round_name, team_name 

> Any number of rows with values for each of the mentioned fields. All values are required.

The moment an user has started the process to upload a csv file, the team tables should be locked for edits and should remain locked until the creation of the teams for the round is completed or the process is cancelled.

The input file is parsed and verified before actually committing the data to the database. The process stops at the first failure and produces an error message showing the detail of the problem. Die following describe the system behaviour as well as manual actions that can be taken to resolve the problem when the paring fails: 
* The user does not exsit: The system halts. The admin should create the user or remove the user from the current csv and repeat the parse process from scratch.
* The user already belongs to a team: The system halts. The admin should remove the entry in the csv and repeat the parse process from scratch.
* The team does not exsit: The system prompts the admin user to confirm that the team should be added. If the admin user confirms, the system should proceed with the validation process. If the admin user does not confirm, the systetm should halt. The admin can make corrections to the  csv and repeat the parse process from scratch.
* The round does not exist: The system prompts the admin user to confirm that the round should be created. If the admin user confirms, the system should present the interface to create the round andafter returning, proceed with the validation process.  If the admin user does not confirm, the systetm should halt. The admin can make corrections to the  csv and repeat the parse process from scratch. 

If the entire file passes a list of teams and the members that will be added to each team should be displayed. The displayed users are added to the teams once the admin confirms. 
