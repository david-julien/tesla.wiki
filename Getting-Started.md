# Deployment
Deploying the server is easy! Only three easy steps:
1. [Install Docker](https://docs.docker.com/docker-for-mac/install/)
2. Clone the repo
3. `cd` into the repo and run `docker-compose up`

## Settings
PostgreSQL database settings and the application server settings can be set using environment variables in the `.db.env.example` and `.app.env.example` files respectively.

By default the server will run on `http://0.0.0.0:80`

# Local Development
1. Clone the repo
2. Install PostgreSQL and set up a database
3. [Install Go](https://golang.org/doc/install)
4. Change server and PostgreSQL server settings in ./config `LocalTest()`
5. Run migrations using `go run migrations/*.go up`
6. `go run main.go`
