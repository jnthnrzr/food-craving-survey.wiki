Ensure that postgresql is installed locally.  
In order to use SQLAlchemy, some configurations need to be set up.
We will be using database migrations to ensure updates to the application are
reversible in case of errors. So, in addition to flask-sqlalchemy, we are going
to use flask-migrate. 
`$ pip install flask-sqlalchemy`  
`$ pip install flask-migrate`  
