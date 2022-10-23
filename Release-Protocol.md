We hope to have a release engineering pipeline and CI/CD soon (by the end of this year.) But for now...

# Tools
- [Vercel CLI](https://vercel.com/docs/cli)
- [Google Cloud CLI](https://cloud.google.com/cli)
- [A local installation](https://github.com/scalander/scalander/wiki/Getting-Started) for your testing pleasure
- A bowl of grits for encouragement and motivation

# Installation
Are you authorized? If not, reach out. We will assume you are "authorized"; this means that:
- `vercel login`
- `gcloud auth application-default login` or `gcloud init`

both returns good/logged in to our `scalander` service account.

And that:
- you know how to control the Scalander DNS.
- your `backend/` folder has a `.env` in it with the right `.env`

# Break!
Note if there is unapplied database migrations. If there is, please *please* _*please*_ mock it using your local `sqlite3` before pushing to production. Migrations sometimes cause data loss (though Django is usually pretty good about telling you that when needed) so you want to know what you are doing.

If there is migrations (i.e. `backend/api_app/migrations` has commits since last release), follow the instructions below to migrate the production database. If not, skip to `Deploying Backend`.

# Database Migrations
STOP. Did you do the section above? Did you really mock the changes on your local machine, _with data_, and ensured that the data that is being changed/overwritten/deleted is in line with user expectations? _Are you dead sure?_

Ok. We don't want users adding info in the middle of a database migration. Therefore, head over to Cloudflare and point the `scalander.com` domain to [TODO]. If that still says [TODO] when you read it, make a GitHub Pages site with "we are working on it" or something and point the domain to that.

Great. Wait 10 minutes for changes to deploy. We will now use Django's built-in tools to perform the migration.

1. Start a development server via [a local installation](https://github.com/scalander/scalander/wiki/Getting-Started)
2. Head on over to `backend/backend/settings.py`. Find `PRODUCTION_DB_OVERRIDE = False`, and change that to `PRODUCTION_DB_OVERRIDE = True`
3. Wait for the Docker container to reload; you are now connecting your local installation to the live, big, and scary MySQL instance; **you have now the power to break things**
4. Very carefully, run `docker compose exec backend python manage.py makemigrations` and `docker compose exec backend python manage.py migrate --dry-run`; *check the output!* ensure it matches the committed migrations file
5. If, in your own mock, you encountered interactive field value mappings that are needed during migrations, make note of those ("what to do with these old fields?") and match them with what you see in the dry run above
6. Pray to your deity of choice and run `docker compose exec backend python manage.py migrate`
7. Head back to `backend/backend/settings.py`. Find `PRODUCTION_DB_OVERRIDE = True`, and change that to `PRODUCTION_DB_OVERRIDE = False`

Follow instructions below for backend deployment. Once you have tested the backend deployment on `api.scalander.com` and confirmed that it passes, probably good to change the DNS back so users can actually use the thing.

# Backend Deployment
Assuming you have the authentication stuff done already (see way above), and an `.env` in place, you can deploy the backend to production by executing, in the `backend` folder:

```sh
gcloud app deploy
```

# Frontend Deployment
You can deploy the frontend to production by executing, in the `frontend` folder:

```sh
vercel . --prod
```