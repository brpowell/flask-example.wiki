## Database Setup

For this class we'll be using PostgreSQL. On Mac an easy way to set it up is by downloading postgres.app
from http://postgresapp.com. All you have to do is run the application and you have a postgresql server running.

**Note: The UTCS machines do not have Postgresql installed. If you are using your own Windows or Linux machine there are packages out there similar to postgresapp to make setup easy.**

Next you'll need to create a database for the application to connect to. With Postgres.app open, click on
"Open psql" and a terminal window will open. Opening the psql console may be different depending on your distribution. In the window type the following. You can use whatever name you want, but I've chosen swe.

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

## More Advanced Models

We can break up our Book example into a relationship. Perhaps we want to store more information about Authors. Open app.py

    class Book(db.Model):
        ...
        # Change author to the following
        author_id = db.Column(db.Integer, db.ForeignKey('authors.id'))
        ...

    class Author(db.Model):
        __tablename__ = 'authors'
        id = db.Column(db.Integer, primary_key=True)
        name = db.Column(db.String)
        bio = db.Column(db.Text)
        books = db.relationship('Book', backref='author')

        def __repr__(self):
            return '<Author %r>' % self.name

Here we have a 1 to many relationship between the Book and Author models. An Author can have many books, but a book can only have 1 author (For the sake of this example, only one author per book). 

Since a Book has one author, we only need to define an author_id column for Book that contains a foreign key reference to the primary key of the authors table. In the Author class we define a relationship with the book class. This will generate a list of Book objects that reference an author. The backref argument adds a "back reference" from the Book model to the Author one (more on this later).

Every time you want to enter the Python interpreter to run db commands, you'll have to import everything again, which gets pretty annoying after awhile. Especially as your number of object types grow. We can use flask script to automatically import stuff for us.

`(venv) $ pip install flask_script`

In app.py

    from flask import Flask
    from flask_sqlalchemy import SQLAlchemy
    from flask_script import Manager, Shell

    app = Flask(__name__)
    app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://localhost/swe'

    db = SQLAlchemy(app)
    manager = Manager(app)

    # Routes here
    # Models here

    def shell_context():
        context = {
            'app': app,
            'db': db,
            'Book': Book,
            'Author': Author
        }
        return context

    manager.add_command('shell', Shell(make_context=shell_context))

    if __name__ == "__main__":
        manager.run()		# Update this line to use the manager

Now we can fire up our shell with the objects imported automatically. You can also run the server like so

`(venv) $ python app.py runserver`

Fire up the shell for now though

`(venv) $ python app.py shell`

To use the new schema, we need to drop the old one and recreate it

    >>> db.drop_all()
    >>> db.create_all()

Let's practice using the new relationship.

    >>> a = Author(name='J. K. Rowling', bio="She made Harry Potter that is pretty crazy")
    >>> b = Book(title="Harry Potter and the Philosopher's Stone", price=12.99, type='softcover')
    >>> b2 = Book(title="Harry Potter and the Chamber of Secrets", price=12.99, type='softcover')
    >>> b3 = Book(title="Harry Potter and the Prisoner of Azkaban", price=19.99, type='hardcover')

    >>> db.session.add(a)
    >>> db.session.add(b)
    >>> db.session.add(b2)
    >>> db.session.add(b3)
    >>> db.session.commit()

The books can be associated with the author in a number of different ways. We can take advantage of the backref argument we added earlier by assigning each book to the author

    >>> b.author = a
    >>> b2.author = a
    >>> b3.author = a
    >>> b.author.name
    J. K. Rowling
    >>> db.session.commit()

Another way - Adding each book to the author's books

    >>> a.books.append(b)
    >>> a.books.append(b2)
    >>> a.books.append(b3)
    >>> db.session.commit()

If we want to fetch an author and their books

    >>> author = Author.query.filter_by(name='J. K. Rowling').first()
    >>> print('Author: %s\nBio: %s' % (author.name, author.bio))
    Author: J. K. Rowling
    Bio: She made Harry Potter that is pretty crazy
    >>> for book in author.books:
    ...    print(book.title)
    ...
    Harry Potter and the Philosopher's Stone
    Harry Potter and the Chamber of Secrets
    Harry Potter and the Prisoner of Azkaban

## Save Required Packages

A slight detour - now would be a good time to "freeze" the required packages for your Flask app. When you eventually deploy your app to the web, it would be tedious to have to manually install the packages for your new environment manually. Go ahead and type the following in your terminal

`pip freeze > requirements.txt`

This saves all the packages you're using and their versions to a text file. When your project gets uploaded to the web (or even if it's cloned onto a new computer), you can easily reinstall the packages to the environment like so

`pip install -r requirements.txt`