## Create a virtual environment

Make a directory for your project

`$ mkdir cs373f-idb`

Create a virtual environment for your project. This allows you to have a Python distribution specifically for your project, so you can install only the packages you need.

    $ cd cs373f-idb
    $ virtualenv -p python3.5 venv

if that doesn't work try

`$ pyvenv venv`

When you initialize a git repo in your project folder, make sure you add venv to the .gitignore. You don't want to commit the environment to your repository. Make sure when running your project you activate the environment so terminal knows which Python you're working with.

`$ source venv/bin/activate`

You'll notice (venv) next to your commands. This is a reminder to you that you're working in a virtual environment. 


## Create the directory structure

A web application typically has a directory for templates and a directory for static contents. A Flask application will look for html documents in the templates folder.

`(venv) $ mkdir templates static`

`cd` into the static directory and create subdirectories for css, images, js

    (venv) $ cd static
    (venv) $ mkdir css images js

Your project structure should now look something like this

    (venv) $ ls
    css    images    js
    (venv) $ cd ..
    (venv) $ ls
    static    templates    venv

## Make a simple Flask app

First you'll need the Flask package for your environment.

`(venv) $ pip install flask`

Once that's done installing open your editor, create a file called app.py, and type in the following

    from flask import Flask

    app = Flask(__name__)

    @app.route('/')
    def index():
        return "hello cs373f"

    if __name__ == "__main__":
        app.run()

A Flask app takes little setup to start running. `app` is assigned a Flask object which represents an instance of the application. The route decorator maps a function to a route on your website. Go ahead and create another page for books below the index function like so.

    @app.route('/books')
    def books():
        return "This is the books page"

The last bit of code in the file tells Python to run the app if the file is ran directly. If It's imported into another, the app won't run.

## Test the application

Flask comes with a development server so that you can test your application locally instead of deploying the application to a web server. The development server hosts the application on the localhost address with a default port number of 5000.

In your project folder type the following

    (venv) $ python app.py
    * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)

In your browser, navigate to http://127.0.0.1:5000/ and you should be presented with "hello cs373f". Go ahead and test http://127.0.0.1:5000/books as well to see the other page.

Next we'll [set up the database](https://github.com/brpowell/flask-example/wiki/Working-with-a-database)