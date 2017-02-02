The user admin page is accessable only if the person logged in has admin rights. It provides access to the following functionality

* Create users
* Read users
* Update users
* Delete users
 
### Create users
It is not possible for a user to register himself. All users has to be created by an admin user.

One can create a single user by typing in all the neccessary fields required for the user profile using a dialog page.

One can also create a batch of users via csv upload. The csv file should be a comma seperated text file in the following format:
 
> A header row with the following names in this order:
> Title, Initials, FirstName, Surname, CellNumber, EmailAddress, UserName, Status

> Any number of rows with values for each of the mentioned fields. All values are required except CellNumber.

When a new user is created, a OTP password is created for the user. The user gets an OTP via e-mail to login. More detail about passwords is described on the [Authentication] (Authentication) page.

More detail about the fields is described on the [User profile] (User profile) page

### Read users

The admin user is presented with a list of users that can be sorted, searched and filtered. The interface also allows easy navigation to a specific user in order to edit or delete such user. 

### Update users

When a user is selected to be updataed a dialog, populated with the current values of all fields, opens. The user can edit any of the presented fields and save the changes.
### Create user using a user-interface
The admin user may access a user-interface to enter detail to create a new user. The form should verify that all required fields have data and then create the user. A OTP is automatically e-mailed to the e-mail address specified for the user. If the e-mail is invalid the user will simply not receive the mail. An Admin user will be able to update the e-mail address using the interface to update user details and request a reset-password to regenerate a new OTP sent to the updated e-mail address.

The type of user should be specified using a dropdown list.

### Create users using a csv upload