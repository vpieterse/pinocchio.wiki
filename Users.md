The user management page is accessible only if the person logged in has admin rights. It provides access to the following functionality

* Create users
* Read users
* Update users
* Delete users
 
### Create users using the interface

It is not possible for a user to register himself. All users has to be created by an admin user.

One can create a single user by typing in all the neccessary fields required for the user profile using a dialog page. The form should verify that all required fields have data and then create the user. A OTP is automatically e-mailed to the e-mail address specified for the user (The code for this is in peer_review/view/userFunctions.py). If the e-mail is invalid the user will simply not receive the mail. An admin user will be able to update the e-mail address using the interface to update user details and instruct the user about the username and e-mail address and instruct him/her to use the forgot password functionality.

### Create a batch of users

One can create a batch of users via csv upload. All users that are created in the batch will be normal users. If some should be admin, one can change their status later via the interface to edit user details. 

The csv file should be a comma separated text file in UTF-8 encoding in the following format:
 
> A header row with the following names in this order:

> title, initials, name, surname, email, cell, user_id

> Any number of rows with values for each of the mentioned fields. All values are required except cell.

The upload can be done in two modes:

* Validate

The user specifies the csv file that should be uploaded. The specified csv file is parsed and verified. The process stops at the first failure and produces an error message showing the detail of the problem. If the entire file passes a list of users that will be created by 'import' is displayed.

* Import

The same process which is executed by 'validate' is executed. Only this time the users are persisted in the database instead of displayed. The moment the 'import' process is started, the user table should be locked for edits by other users and should remain locked until the 'import' process terminates. When a new user is created, a OTP password is created for the user (The code for this is in peer_review/view/userFunctions.py). The user gets an OTP via e-mail to login. More detail about passwords is described on the [Authentication] (Authentication) page.

More detail about the fields is described on the [User profile] (User profile) page

### Read users

The admin user is presented with a list of users that can be sorted, searched and filtered. The interface also allows easy navigation to a specific user in order to edit or delete such user. 

### Update users

Admins may update all fields of any user. A user may, however, only update his/her own record.

When a single user is selected to be updated a dialog, populated with the current values of all fields, opens. The user can edit any of the presented fields and save the changes. Changing of the status of a user can only be performed by an admin. The type of user should be specified using a dropdown list.

It should be possible to change the status of multiple users. 

### Delete users

The following diagram shows the program flow to delete a single user.

![Delete User Activiy Diagram](https://github.com/teampinocchio/pinocchio/blob/master/wiki/diagrams/deleteUserActivity.png)

If multiple users are selected for deletion, the user should have an option to confirm the deletion of all selected users instead of having to click 'yes' on each.