A user uses his user name and password to log in. Both these are part of a [user record] (user Profile).  

The user name is an *unique* character string that is used for identifying users in the system. Any character string (maximum 20 characters) may be used. Samples of user names may be personnel numbers, passport numbers, ID numbers, student numbers or e-mail addresses. A user name is assigned when a user is created and is never changed.

Passwords are saved in encrypted format using the [built-in Jango function] (https://docs.djangoproject.com/en/1.9/topics/auth/passwords/). The password is either a saved password (SP) or a one time password (OTP). An OTP is assigned when a user is created or when a saved password needs to be reset. Immediatly after the user has logged in with his OTP he is prompted to give a new password. The used OTP is then overriden with this new password which then becomes the users' SP. 

### Login
* An OTP can only be used once. After logging in with an OTP, the user is prompted to enter a new password which is saved for future use, before moving on the the appropriate navigation page.
* When logging in with a SP, the user is presented with the appropriate navigation page

### Set password
* When an admin creates a new user, a OTP is sent to the user

### Reset own password
* All users may reset their own password. If a user requests to reset his pasword, he gets a OTP via e-mail that should be used to login.

### Reset password of a user
* When an admin request to reset someone's pasword, the user gets an OTP via e-mail to login.