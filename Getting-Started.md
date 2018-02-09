# Deployment
1. [https://docs.docker.com/install/linux/docker-ce/ubuntu/](Install Docker)
2. Open your terminal and run `docker compose up`

# Local Development
1. Clone the repo
2. Install PostgreSQL and set up a database
3. [Install Go](https://golang.org/doc/install)
4. Change server and PostgreSQL server settings in ./config `LocalTest()`
5. Run migrations using `go run migrations/*.go up`
6. `go run main.go`
