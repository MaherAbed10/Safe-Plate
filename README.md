# PlateIQ (Safe Plate)

A web app to help people eat out safely. PlateIQ stores restaurants, their dishes and reports from users, so diners can check a menu before they order.

> **Status:** in development. The back-end foundation is in place; features are being added step by step.

## Tech stack

- **Back end:** Python, Flask, Flask blueprints
- **Database:** MongoDB (PyMongo)
- **API:** versioned REST API (`/api/v1`) with CORS enabled for a separate front end
- **Security (in progress):** bcrypt password hashing and JWT authentication
- **Config:** environment variables via `python-dotenv`

## Data model

| Collection    | Holds                                    |
| ------------- | ---------------------------------------- |
| `restaurants` | Restaurant details                       |
| `dishes`      | Dishes on each restaurant's menu         |
| `users`       | User accounts                            |
| `reports`     | Reports submitted by users about dishes  |

## Project structure

```
app.py                  Flask app, CORS and the /api/v1/ping health check
db.py                   MongoDB connection and collections
blueprints/
  restaurants.py        Restaurant routes (in progress)
requirements.txt        Python dependencies
```

## Run it locally

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # then set MONGO_URI and DB_NAME
python app.py
```

Check it is running: open http://127.0.0.1:5000/api/v1/ping and you should see `{"status": "ok"}`.

## Roadmap

- [x] Flask app with CORS and health-check endpoint
- [x] MongoDB connection and collections
- [ ] Restaurant and dish endpoints (create, list, search)
- [ ] User sign-up and login with bcrypt and JWT
- [ ] User reports on dishes
- [ ] Web front end

## Author

Maher Abed, BSc Computer Science, Ulster University
