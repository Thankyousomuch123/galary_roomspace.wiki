## Deployment Guide: Deploying a Gallery Space Application Using Docker

### Introduction

This guide outlines the steps to deploy the Gallery Space application using Docker. Docker streamlines the deployment process by creating a consistent and portable environment for the application.

### Prerequisites

1. **Docker**: Ensure Docker is installed on your deployment server. Download Docker from [Docker’s official website](https://www.docker.com/get-started).
2. **Docker Compose**: Install Docker Compose for managing multi-container Docker applications. [Docker Compose installation guide](https://docs.docker.com/compose/install/).

### 1. Prepare Your Gallery Space Application

#### Create a `Dockerfile`

In your Gallery Space application’s root directory, create a file named `Dockerfile` with the following content:

```Dockerfile
# Use the official Ruby image from the Docker Hub
FROM ruby:3.1

# Set the working directory
WORKDIR /usr/src/app

# Install dependencies
RUN apt-get update -qq && apt-get install -y nodejs postgresql-client

# Install bundler
RUN gem install bundler

# Copy the Gemfile and Gemfile.lock
COPY Gemfile Gemfile.lock ./

# Install gems
RUN bundle install

# Copy the rest of the application code
COPY . .

# Precompile assets
RUN bundle exec rake assets:precompile

# Set the entrypoint for the Docker container
ENTRYPOINT ["./entrypoint.sh"]

# Expose the port the app runs on
EXPOSE 3000

# Start the Rails server
CMD ["rails", "server", "-b", "0.0.0.0"]
```

#### Create an `entrypoint.sh` Script

Create a file named `entrypoint.sh` in the root directory:

```bash
#!/bin/bash
set -e

# Remove a potentially pre-existing server.pid for Rails.
rm -f /usr/src/app/tmp/pids/server.pid

# Then exec the container's main process (what's set as CMD in the Dockerfile).
exec "$@"
```

Make sure the `entrypoint.sh` file is executable:

```bash
chmod +x entrypoint.sh
```

#### Create a `docker-compose.yml` File

Create a `docker-compose.yml` file in the root directory:

```yaml
version: '3'

services:
  db:
    image: mysql:5.7
    volumes:
      - db-data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: your_root_password
      MYSQL_DATABASE: gallery_space
      MYSQL_USER: your_user
      MYSQL_PASSWORD: your_password

  web:
    build: .
    command: rails server -b '0.0.0.0'
    volumes:
      - ".:/usr/src/app"
    ports:
      - "3000:3000"
    depends_on:
      - db
    environment:
      DATABASE_URL: mysql2://your_user:your_password@db/gallery_space

volumes:
  db-data:
```

### 2. Build and Run Your Docker Containers

#### Build Docker Images

In your terminal, navigate to the directory containing your `Dockerfile` and `docker-compose.yml`, then build the Docker images:

```bash
docker-compose build
```

#### Start the Application

Start the Docker containers using Docker Compose:

```bash
docker-compose up
```

This command will start both the database and Gallery Space application containers. The application will be accessible at `http://localhost:3000`.

### 3. Database Setup

Once the containers are running, set up the database:

```bash
docker-compose run web rake db:create
docker-compose run web rake db:migrate
```

### 4. Verify Deployment

Ensure your Gallery Space application is running by visiting `http://localhost:3000` in your web browser.

### 5. Stopping the Application

To stop the application and remove the containers, use:

```bash
docker-compose down
```

### Additional Considerations

- **Environment Variables**: Store sensitive data (e.g., database credentials) securely. Use environment variable files or Docker secrets in production environments.
- **Scaling**: Docker Compose is suitable for development and testing. For production, consider using Docker Swarm or Kubernetes for orchestration and scaling.

### Troubleshooting

- **Logs**: Check the logs for errors using `docker-compose logs` to debug issues.
- **Container Status**: Verify container status with `docker ps` to ensure containers are running.
