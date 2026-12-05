# mixed: FastAPI + React Native todo app

A full-stack todo app split into two parts in one repository: a REST API in Python and a mobile/web client in React Native.

| Folder | Stack |
| --- | --- |
| `api/` | FastAPI, Pydantic, SQLite, pytest |
| `app/` | Expo, React Native, TypeScript, Tailwind classes |

## API

CRUD for todos under `/todos`:

| Method | Route | What it does |
| --- | --- | --- |
| `GET` | `/todos/` | List todos, newest first |
| `GET` | `/todos/{id}` | Get one todo (404 if it doesn't exist) |
| `POST` | `/todos/` | Create a todo |
| `PUT` / `PATCH` | `/todos/{id}` | Update a todo |
| `DELETE` | `/todos/{id}` | Delete a todo |

Data lives in a SQLite file created on startup. Interactive docs are at `http://localhost:8080/docs`.

```bash
cd api
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8080   # start the API
pytest                                  # run the tests
```

The API also has a Dockerfile: `docker compose up --build backend`.

## App

A single screen to create, edit and delete todos, with a one-column layout on phones and a grid on tablets. It talks to the API at `http://localhost:8080/todos`.

```bash
cd app
npm install
npx expo start
```
