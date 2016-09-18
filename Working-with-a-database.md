## Database Setup

For this class we'll be using PostgreSQL. On Mac an easy way to set it up is by downloading postgres.app
from http://postgresapp.com. All you have to do is run the application and you have a postgresql server running.

Next you'll need to create a database for the application to connect to. With Postgres.app open, click on
"Open psql" and a terminal window will open. In the window type the following. You can use whatever name you want, but I've chosen swe.

    bryan=# create database swe;
    CREATE DATABASE
    bryan=#

To allow Python to communicate with a PostgreSQL database the application needs a database adapter, Psycopg2 being the most popular. In your project folder type

`(venv) $ pip install psycopg2`

With Flask it's common to use an object relational mapper (ORM) to access the database. This allows you to query a database using classes and methods rather than writing raw SQL. SQLAlchemy is a popular ORM for python and there's a wrapper version for Flask specifically.

`(venv) $ pip install flask-sqlalchemy`

Next is to set up the database in the web application. In app.py

    from flask import Flask
    from flask_sqlalchemy import SQLAlchemy

    app = Flask(__name__)
    app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://localhost/swe'

    db = SQLAlchemy(app)

We set the application's db URI to the database that was created earlier. We also created the db object and passed the Flask app to the initialization to let it know which app we're working with.

## Creating a schema

Now that the database is set up, we can start creating the schema. We'll define how the data in the application is structured for Flask and SQLAlchemy. We'll use books as an example. below the db object type

    class Book(db.Model):
        __tablename__ = 'books'
        id = db.Column(db.Integer, primary_key=True)
        title = db.Column(db.String)
        author = db.Column(db.String)
        price = db.Column(db.Float)
        type = db.Column(db.String)

        def __repr__(self):
                return '<Book %r>' % self.title


In SQLAlchemy tables are represented as classes, and class attributes are the columns. The __repr__ method returns a representation of the Book class. If we were to print a Book object, this is how it would look.

With a basic schema we can tell the database to create the necessary tables and columns. In your project folder

    (venv) $ python
    >>> from app import db
    >>> db.create_all()

## Performing database operations

The database schema has now been created. Before we start querying let's create some objects and add them to the db.

    >>> from app import Book
    >>> b = Book(title='Ready Player One', author='Ernest Cline', type='softcover')
    >>> b
    <Book 'Ready Player One'>

You can also assign attributes individually if they weren't assigned at creation.

`>>> b.price = 15.99`

The book hasn't been added to the db yet, It's still floating in Python space.

    >>> db.session.add(b)
    >>> db.session.commit()

Multiple objects can be added to the db session before committing and making the changes persist.

    >>> b2 = Book(title='Windows 95 For Dummies', author='Andy Rathbone', price=0.01)
    >>> b3 = Book(title='The Great Gatsby', author='F. Scott Fitzgerald', price=9.60)
    >>> db.session.add(b2)
    >>> db.session.add(b3)
    >>> db.session.commit()

The objects can now be queried from the database.

    >>> query = Book.query.all()
    >>> query
    [<Book 'Ready Player One'>, <Book 'Windows 95 For Dummies'>, <Book 'The Great Gatsby'>]
    >>> for book in query:
    ...    print('Title: %s' % book.title)
    ...    print('Price: %s\n' % book.price)
    ...
    Title: Ready Player One
    Price: 15.99

    Title: Windows 95 For Dummies
    Price: 0.01

    Title: The Great Gatsby
    Price: 9.6

Or get the first object in a query

    >>> b = Book.query.first()
    >>> b
    <Book 'Ready Player One'>

But maybe we want a specific book

    >>> b = Book.query.filter_by(title='The Great Gatsby').first()
    >>> b
    <Book 'The Great Gatsby'>

Or get rid of another because you probably don't need it anymore

    >>> b = Book.query.filter_by(title='Windows 95 For Dummies').first()
    >>> db.session.delete(b)

A quicker way to delete

    >>> Book.query.filter_by(title='Windows 95 For Dummies').delete()
    1