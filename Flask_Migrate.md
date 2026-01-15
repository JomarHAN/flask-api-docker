A. Set up Migration first-time:
1. install flask-migrate
   pip install flask-migrate
2. Since we will be using Flask-Migrate to create our database tables, we no lenger need SQLAlchemy to do it. Remove the lines that execute db.create_all() in app.py before starting flask db init
2. in terminal:
    - flask db init
3. delete the data.db (may stay in the instance folder) if it exists. And then type in terminal:
    - flask db migrate
4. Upgrade the previous db to the current db
    - flask db upgrade


B. Migrate database after changing/updating table/schema:
1. DON'T CHANGE MANUALLY IN THE /migrations/versions files
2. terminal:
    - flask db migrate
    - flask db upgrade

