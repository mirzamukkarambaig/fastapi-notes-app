# FastAPI Notes App

A small notes app. FastAPI serves an HTML page (Jinja2 template with Bootstrap)
where you add a note with a title and a description, and the notes are stored in
MongoDB.

## Structure

| Path | Role |
|---|---|
| [index.py](index.py) | Creates the FastAPI app and plugs in the routes |
| [routes/note.py](routes/note.py) | `GET /` lists all notes, `POST /` saves a new note from the form |
| [config/db.py](config/db.py) | MongoDB connection (`notesApp` database on `localhost:27017`) |
| [models/note.py](models/note.py) | Pydantic model for a note |
| [schemas/note.py](schemas/note.py) | Turns MongoDB documents into plain dicts |
| [templates/index.html](templates/index.html) | The page with the form and the list of notes |

## Run

You need Python 3 and a local MongoDB server running on the default port.

```bash
pip install fastapi uvicorn pymongo jinja2 python-multipart
mkdir -p static        # index.py serves /static from this folder, which must exist
uvicorn index:app --reload
```

Then open http://127.0.0.1:8000.
