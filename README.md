# AirBnB clone: the console

The first part of the AirBnB clone project from the ALX Software Engineering programme: a command interpreter that creates, shows, updates and deletes the app's objects and saves them to a JSON file.

## Run it

```bash
./console.py
(hbnb) create User
(hbnb) show User <id>
(hbnb) all
(hbnb) update User <id> first_name "Ismael"
(hbnb) destroy User <id>
(hbnb) quit
```

It also runs non-interactively, for example `echo "all" | ./console.py`.

## What's inside

- `console.py`: the command interpreter
- `models/`: `BaseModel` and the User, State, City, Place, Amenity and Review classes
- `models/engine/file_storage.py`: saves objects to and loads them from `file.json`
- `web_static/`: the static HTML and CSS pages for the site
