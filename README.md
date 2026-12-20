# Movies: Flask + MongoDB + SPARQL

A movie rating web app built with **Flask** and **MongoDB** (through the **MongoEngine** ODM), which enriches each movie with external data from **Wikidata** queried via **SPARQL**. Project for the Non-Relational Databases course (BDNR), BSc in Data Science and Engineering, ETSIT-UPM.

The app follows the **MVC** pattern: models (MongoEngine), views (HTML templates with Bootstrap) and controllers (logic and queries).

## What it does

- **Movies:** list, filtering by title, genre or director, and a detail page.
- **External data:** the detail page queries Wikidata with SPARQL to show country, budget, box office, IMDb identifier and distributor.
- **Users:** sign up, log in and log out (passwords hashed with Werkzeug), view and edit profile.
- **Reviews:** comments with a 1–10 rating, stored as documents embedded in each movie.
- **Favourites:** add and remove movies from a user's favourites list.
- **Data generator:** `generar_seeder.py` runs a SPARQL query against Wikidata and generates new movies (JSON for MongoDB and an RDF file in Turtle format).

## Data model

Three document collections, designed for reads:

- `Movie`: movie data, with actors and reviews **embedded**, so the detail page is rendered without joins.
- `User`: user data and their list of favourite movies.
- `Review` (embedded in `Movie`): a reference to the user plus a copy of their `username`, so the users collection does not need to be queried to display each review.

## Structure

```
flaskr/
├── run.py                  App startup and route registration
├── db.py                   Flask configuration and MongoDB connection
├── models.py               MongoEngine models (User, Movie, Actor, Review)
├── controllers/            Business logic: CRUD and queries
├── routes/                 Endpoints (movies, users, login)
├── sparql.py               SPARQL client for Wikidata
├── generar_seeder.py       Movie generator from Wikidata
├── seeders/                Initial data (JSON) and import notes
├── templates/ and static/  Views, styles and assets
└── requirements.txt
movies.ttl                  Movie data in RDF (generated from Wikidata)
```

## Technologies

Python 3 · Flask · MongoEngine / Flask-MongoEngine · MongoDB · SPARQL (Wikidata) · rdflib · SPARQLWrapper · Bootstrap

## How to run it

You need Python 3.10 or higher, MongoDB Community running locally and an internet connection (for the Wikidata queries). All commands are run from the repository root.

```bash
# 1. Virtual environment and dependencies
python -m venv venv
source venv/bin/activate          # On Windows: .\venv\Scripts\activate
pip install -r flaskr/requirements.txt

# 2. With MongoDB running, import the initial data
mongoimport -d moviesbdnr -c user  --file ./flaskr/seeders/user.json  --jsonArray
mongoimport -d moviesbdnr -c movie --file ./flaskr/seeders/movie.json --jsonArray
# Optional: movies generated from Wikidata
mongoimport -d moviesbdnr -c movie --file ./flaskr/seeders/extra_movies.json --jsonArray

# 3. Start the app
flask --app ./flaskr/run.py run --debug
```

Open `http://localhost:5000`. The sample users are fictional; to log in you can create your own from the sign-up page.

If you need a different port: `flask --app ./flaskr/run.py run --debug --port=5002`.

To reset the data, drop the `moviesbdnr` database and repeat step 2.

### Generate more movies

```bash
python flaskr/generar_seeder.py
```

Writes `flaskr/seeders/extra_movies.json` and `movies.ttl` with 5 action movies released after 2015, queried from Wikidata.

### Configuration

Flask's secret key is read from the `SECRET_KEY` environment variable. If it is not set, a development value is used, which must not be used in production:

```bash
export SECRET_KEY="a-long-random-key"
```

## Possible improvements

- Own tests with `pytest` and a test database.
- Also read the MongoDB configuration from environment variables.
- Disable `DEBUG` mode outside local development.
- Cache Wikidata responses to speed up the movie detail page.
- Add pagination to the movie list.
