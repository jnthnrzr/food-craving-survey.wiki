Ensure that postgresql is installed locally.  
In order to simplify working with the database, instead of using SQL statements directly, we will be using an Object Relational Mapper i.e. Flask-SQLAlchemy.
In order to use SQLAlchemy, some additional configurations need to be set up. But first, we are going to install flask-sqlalchemy.  
`$ pip install flask-sqlalchemy`  
We will be using database migrations to ensure updates to the application are
reversible in case of errors. So, in addition to flask-sqlalchemy, we are going
to use flask-migrate.  
`$ pip install flask-migrate`  
