# Getting Started with Debug
We assume that you have a copy of Docker installed. If not, [do that](https://docs.docker.com/get-docker/).

The newer Docker versions come with Compose. Therefore, there's only really two commands you need to issue to have anything and everything work all at 

Navigate to the root of this project; then:

```bash
touch backend/db.sqlite3
````

this creates an empty file in place of the database, so that the Docker container knows where to attach. Lastly,

```bash
docker compose -f docker-compose.debug.yml up
```

We will bind to your `localhost:8080` and `localhost:8082` for the frontend and backend respectively.

We _should_ have provisioned the correct volumes such that the Docker containers should be effectively transparent (i.e. just apply the operations, include Django ones, outside).

Last two steps before you are good to go. Once the system is up and loaded (docker is up), you need to provision your own database. Issue the following commands (again, still in the project folder) to do so. 

```bash
docker compose backend exec python manage.py makemigrations
```
```bash
docker compose backend exec python manage.py migrate
```

If you are interested in messing with the actual containers, you can issue a variant of 

```bash
docker exec -it [name] /bin/bash
```

where, `[name]` is either `scalander-{frontend,backend}-[something]` depending on your systems. Check the Compose logs to know what your containers are named.