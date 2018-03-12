A user uses his user name and password to log in. Both these are part of a [user record](Profile).  

The user name is an *unique* character string that is used for identifying users in the system. Any alhpha numerical string may be used. The user name has minimum length 1 and maximum length 20 and is specified with the following regular expression: [0-9a-zA-Z]{1,20}. Note that underscore, dash, dot and other punctuation may not be used in a user name. Samples of user names are personnel numbers, passport numbers, ID numbers, student numbers or user specified code names. A user name is assigned when a user is created and is never changed.

Passwords are saved in encrypted format using the [built-in Jango function] (https://docs.djangoproject.com/en/1.9/topics/auth/passwords/). 

The password set/reset activities are explained in the following diagram
![Activities regarding password set/reset](https://github.com/teampinocchio/pinocchio/blob/master/wiki/diagrams/Passwordactivity.png) 

### New users
When a new user is created, the specified e-mail address is used to automatically send an encrypted password link along with an appropriate message to welcome the user to Pinocchio. The link is valid for seven days. On arrival at Pinocchio, the user is presented with a page to set a password before moving on to the appropriate landing page.

### Login
* When logging in with a valid password, the user is presented with the appropriate navigation page
* All users may reset their own password when logged in. If a user requests to reset his password, he is already authenticated and can therefore be directly directed to the change password page.
* A user that has forgotten his password by clicking on the link to change his password which is available before logging in. To facilitate this, the user should know his username and should have access to the registered e-mail address where the link is sent. Using the encrypted link authenticates the user and he is then be directed to the change password page.
* An admin cannot change other users password. Manual communication about the username and registered e-mail should suffice to assist the user in setting his/her password.
