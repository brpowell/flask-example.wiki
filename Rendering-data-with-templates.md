## Creating the templates

Now that there's data we can render it to an actual webpage. Flasks uses Jinja2 for it's template rendering engine. The page is built server side and sent back to the user. For this project you will use AngulatJS and may use some combination with jinja2 templates.

Create a new file named **index.html** and save it to the templates folder

    <html>
        <body>
            <h2>Book Store</h2>
                <a href="{{ url_for('books') }}">Books</a>
                <a href="{{ url_for('authors') }}">Authors</a>
        </body>
    </html>

The double bracket notation signals jinja2 to render information. The url_for function generates the proper url for the route you're trying to link to. Let's go ahead and make books.html and authors.html now.

**books.html**
```
<html>
	<body>
		<link rel="stylesheet" href="/static/css/site.css">
		<h2>Books</h2>
		<a href={{ url_for('index') }}>Back to index</a>
		<table>
			<tr>
				<th>ID</th>
				<th>Title</th>
				<th>Author</th>
				<th>Price</th>
				<th>Type</th>
			</tr>
			{% for book in books %}
				<tr>
					<td>{{ book.id }}</td>
					<td>{{ book.title }}</td>
					<td>{{ book.author.name }}</td>
					<td>{{ book.price }}</td>
					<td>{{ book.type }}</td>
				</tr>
			{% endfor %}
		</table>
	</body
</html>
```

**authors.html**
```
<html>
	<body>
		<link rel="stylesheet" href="/static/css/site.css">
		<h2>Authors</h2>
		<a href={{ url_for('index') }}>Back to index</a>
		<table>
			<tr>
				<th>ID</th>
				<th>Name</th>
				<th>Bio</th>
				<th>Favorite Author</th>
			</tr>
			{% for author in authors %}
				<tr>
					<td>{{ author.id }}</td>
					<td>{{ author.name }}</td>
					<td>{{ author.bio }}</td>
					{% if author.name == 'J. K. Rowling' %}
						<td>Yes</td>
					{% else %}
						<td>No</td>
					{% endif %}
				</tr>
			{% endfor %}
		</table>
	</body
</html>
```

{% %} notation is how you do control flow using jinja2. A for loop is used to create a new row for every book/author, and then {{ }} is used to access the data members of each book/author. We also used an if statement to demonstrate control flow using {% %}

Add a bit of styling for the tables.

**static/css/site.css**

    table, th, td {
        border: 1px solid black;
    }


In app.py modify the routes like so

```
from flask import Flask, render_template, url_for

...

@app.route('/')
def index():
	return render_template('index.html')

@app.route('/books')
def books():
	b = Book.query.all()
	return render_template('books.html', books=b)

@app.route('/authors')
def authors():
	a = Author.query.all()
	return render_template('authors.html', authors=a)

...
```

Now books and authors from the database are being queried and passed to the template when the page is requested.



Now when you navigate to http://127.0.0.1:5000 you'll see the rendered html pages. You should be able to click and see everything that's added to the database.