## Setting up virtual environment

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

Install the flask package. Remember this will only be installed to your environment.

`(venv) $ pip install flask`


## Setting up the directory structure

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