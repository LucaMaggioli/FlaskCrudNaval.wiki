# Import javascript scripts from html templates

to use some js code into the templates html files, you have to import the script,
to allow flask to import external files, you have to put it into a "/static" folder
and then you can import with jinja template like this:

<script type="text/javascript"
         src="{{ url_for('static', filename='map.js') }}"></script>

stackoverflow:
https://stackoverflow.com/questions/14711552/external-javascript-file-is-not-getting-added-when-running-on-flask

flask:
https://flask.palletsprojects.com/en/1.1.x/quickstart/#static-files