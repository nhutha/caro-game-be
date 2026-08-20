# caro-game-be

Rails 8 GraphQL API for a real-time Caro (Gomoku) game. Pairs with
[caro-game-fe](https://github.com/nhutha/caro-game-fe).

Real-time play runs over ActionCable; the API is GraphQL only (no REST).

## Stack

| | |
|---|---|
| Ruby | 3.3.9 per `.ruby-version`; verified working on 3.4.7 (the Gemfile pins no Ruby version) |
| Rails | 8.0.4 |
| Database | PostgreSQL |
| API | `graphql-ruby` at `POST /graphql` |
| Real-time | ActionCable (`solid_cable`) at `/cable` |
| Auth | JWT + bcrypt |
| Jobs / cache | `solid_queue` / `solid_cache` |
| Deploy | Kamal + Docker |

## Setup

Requires Ruby 3.3.9 and Docker.

```bash
git clone https://github.com/nhutha/caro-game-be
cd caro-game-be

cp .env.example .env          # then set JWT_SECRET_KEY (see below)
docker compose up -d          # PostgreSQL
bin/setup                     # bundle install + db:prepare + start server
```

Generate a JWT secret with `bin/rails secret` and paste it into `.env`.

The server listens on **http://localhost:3000**.

Every `DB_*` default in `.env.example` matches `config/database.yml` and the
bundled `docker-compose.yml`, so the defaults work as-is.

## Seed data

`bin/rails db:seed` creates five users, password `password123`:

```
player_1@example.com … player_5@example.com
```

The first three have pre-set win/loss records so the leaderboard is non-empty.

## Commands

| Command | Does |
|---|---|
| `bin/dev` | Start the Rails server |
| `bin/bench-reset` | Truncate all tables and reseed — safe to run while the server is up |
| `bin/bench-reset --hard` | Drop, recreate, load schema, reseed — requires the server stopped |
| `bin/rails test` | Run the test suite |
| `bin/rubocop` | Lint |
| `bin/brakeman` | Security scan |

Explore the schema interactively at **http://localhost:3000/graphiql**
(development only).

## GraphQL surface

Queries: `me`, `profile`, `rooms`, `room`, `leaderboard`, `gameHistory`, plus
Relay's `node` / `nodes`.

Mutations: `signInUser`, `registerUser`, `createRoom`, `joinRoom`, `startGame`,
`makeMove`, `forfeitGame`.

Field names differ from the file names under `app/graphql/` — the resolver class
`Resolvers::GetLeaderboard` is exposed as `leaderboard`, not `getLeaderboard`.

> `Mutations::LeaveRoom` exists in `app/graphql/mutations/leave_room.rb` but is
> **not registered** in `Types::MutationType`, so it is unreachable from the API.

Sign-in takes an **email**, not a username. Authenticate subsequent requests
with `Authorization: Bearer <token>`; ActionCable takes the same token as a
`?token=` query parameter.

```bash
curl -s -X POST http://localhost:3000/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"mutation($i:SignInUserInput!){signInUser(input:$i){accessToken}}","variables":{"i":{"email":"player_1@example.com","password":"password123"}}}'
```

## Port conflicts

Rails defaults to port 3000. If something else already holds it, run on another
port and point the frontend at it:

```bash
bin/rails server -p 3100
```

Then set `NEXT_PUBLIC_GRAPHQL_URL` and `NEXT_PUBLIC_WS_URL` in the frontend's
`.env.local` to match.

## Benchmark tags

Tags matching `bench/v*` pin an exact tree used in a published AI-coding-agent
benchmark, so results stay reproducible as `main` moves on. Both repos are
tagged together — check out the same tag in each.

```bash
git checkout bench/v001-tailwind4
```

Run `bin/bench-reset` between runs to reset database state.
