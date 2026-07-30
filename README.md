# Go Load Balancer

A simple round robin load balancer written in Go using the standard library.

## How It Works

The load balancer listens on port **8000** and forwards each incoming request to the next server in the list using a round robin algorithm.

## Run

```bash
go run main.go
```

Open your browser and visit:

```text
http://localhost:8000
```

Refresh the page to see requests being forwarded to the next configured server.

This project is for learning purposes to understand the fundamentals of load balancing and reverse proxies.
