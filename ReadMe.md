# Temporal Golang Example

This is an example which shows how to create a fault tollerant go application using Temporal.

## Start Temporal service locally

Install Temporal service.

```
brew install temporal
```

Start temporal service.

```
temporal server start-dev
```

The Temporal Service will be available on localhost:7233.

The Temporal Web UI will be available at http://localhost:8233.

### Notes:
- Use a different port to publish Temporal web UI.
```
    temporal server start-dev --ui-port 8080
```
- Persist database for the Temporal service between restarts.
```
    temporal server start-dev --db-filename my_temporal.db
```

## Start worker application

```
go run worker/main.go
```

## Start client application

This will send one request to Temporal workflow task queue.
This task will be picked up by worker application and return response.

```
go run client/main.go Lahiru
```


## Run tests

```
go test -v
```