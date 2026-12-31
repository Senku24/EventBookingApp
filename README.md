# EventBookingApp

An early-stage event booking app built with Next.js. It has a starting layout and a database schema; booking does not work yet.

## Current state

- Home page with a search panel, an Add Event button and a list of placeholder events.
- `/addevent` is a stub route that returns a test JSON message.
- Prisma schema with `Event` and `Booking` models and an initial migration. The pages do not read from the database yet.

## Tech stack

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Prisma 8 (release candidate), PostgreSQL 16, Bun.

## Run it

The app lives in `my-app/`.

```sh
cd my-app
bun install
bun dev                    # http://localhost:3000
```

For the database, which the pages do not need yet:

```sh
docker compose up -d       # PostgreSQL on port 5432
# add DATABASE_URL to my-app/.env, matching docker-compose.yml
bun run contract:emit
bun prisma db init         # create the tables
```
