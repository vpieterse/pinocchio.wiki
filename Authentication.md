A user uses his user name and password to log in. Both these are part of a [user record] (user Profile).  

The user name is an *unique* character string that is used for identifying users in the system. Any alhpha numerical string may be used. The user name has minimum length 1 and maximum length 20 and is specified with the following regular expression: [0-9a-zA-Z]{1,20}. Samples of user names are personnel numbers, passport numbers, ID numbers, student numbers or user specified code names. A user name is assigned when a user is created and is never changed.

Passwords are saved in encrypted format using the [built-in Jango function] (https://docs.djangoproject.com/en/1.9/topics/auth/passwords/). The password is either a saved password (SP) or a one time password (OTP). An OTP is assigned when a user is created or when a saved password needs to be reset. Immediatly after the user has logged in with his OTP he is prompted to give a new password. The used OTP is then overriden with this new password which then becomes the users' SP. 

### Login
* An OTP can only be used once. After logging in with an OTP, the user is prompted to enter a new password which is saved for future use, before moving on the the appropriate navigation page.
* When logging in with a SP, the user is presented with the appropriate navigation page

### Set/Reset password activities

The password set/reset activities are explained in the following diagram
![Activities regarding password set/reset](https://github.com/teampinocchio/pinocchio/blob/master/wiki/diagrams/passwordActivity.png)

* When an admin creates a new user, a OTP is sent to the user
* All users may reset their own password. If a user requests to reset his pasword, he gets an e-mail that contains a link that will allow authenticated access to the change password page.
* A user that has forgotten his password use the same functionality to change his password. All that is needed is his/her username and access to the registered e-mail address where the link is sent.
* An admin cannot change other users password. Manual communication about the username and registered e-mail should suffice to assist the user in setting his/her passord.

### Create user using a user-interface
The admin user may access a user-interface to enter detail to create a new user. The form should verify that all required fields have data and then create the user. A OTP is automatically e-mailed to the e-mail address specified for the user. If the e-mail is invalid the user will simply not receive the mail. An Admin user will be able to update the e-mail address using the interface to update user details and request a reset-password to regenerate a new OTP sent to the updated e-mail address.

The type of user should be specified using a dropdown list.

### Create users using a csv upload