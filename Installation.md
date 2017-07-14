To run this application, you need to install Python 3 and Django on your machine. 

After you have cloned the repository, you need to create the database. In the root project folder, run

`python manage.py migrate`

to create the database and tables.

Run 

`python manage.py createsuperuser`

and follow the prompts to create a new admin user.

Run the server with

`python manage.py runserver`

and visit `localhost:8000`. Log in with your new admin details.