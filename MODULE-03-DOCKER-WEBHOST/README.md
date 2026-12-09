# CALC-01: Dockerized Flask Calculator

A browser-based calculator built with **Python and Flask**, containerized with **Docker** and published to **Docker Hub**.
Built as part of **Codomax DevOps Internship, Module 03: Containerize a Web Application Using Docker**.

**Docker Hub:** [`manimaran04/calculator`](https://hub.docker.com/r/manimaran04/calculator)

## Features

- Clean calculator UI (digits, `+ - × ÷ %`, decimal, AC, DEL)
- Keyboard support (Enter = solve, Esc = clear)
- Flask REST endpoint for calculations
- Safe expression evaluation (character allow-list, no builtins)
- Health-check endpoint
- Small, cache-friendly Docker image based on `python:3.12-slim`

## Project Structure

```
calculator_app/
├── app.py              # Flask application
├── Dockerfile          # Image definition
├── requirements.txt    # Python dependencies
└── templates/
    └── index.html      # Calculator UI
```

## API Endpoints

| Method | Route            | Description                                              |
|--------|------------------|----------------------------------------------------------|
| GET    | `/`              | Calculator web UI                                        |
| POST   | `/api/calculate` | Body: `{"expression": "5*2"}` returns `{"result": 10}`   |
| GET    | `/healthz`       | Returns `{"status": "ok"}`                               |

Invalid input returns HTTP 400 with an `error` message (for example, division by zero).

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- (Optional, for running without Docker) Python 3.12+

## Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

## Quick Start: Run from Docker Hub

```bash
docker pull manimaran04/calculator:latest
docker run -p 8080:5000 --name=calculator_app manimaran04/calculator:latest
```

Open **http://localhost:8080** in your browser.

## Build and Run Locally

```bash
# 1. Build the image
docker build -t calculator .

# 2. Run the container (host port 8080 -> container port 5000)
docker run -p 8080:5000 --name=calculator_app calculator
```

Run in the background by adding `-d`:

```bash
docker run -d -p 8080:5000 --name=calculator_app calculator
```

## Run Without Docker

```bash
pip install -r requirements.txt
python app.py
```

Then open **http://localhost:5000**.

## Useful Docker Commands

```bash
docker images                 # list images
docker ps -ls                 # list containers (with size)
docker stop calculator_app    # stop the container
docker rm calculator_app      # remove the container
docker rmi calculator         # remove the local image
```

## Publish to Docker Hub

```bash
docker login -u <your-username>          # use a Personal Access Token as the password
docker tag calculator:latest <your-username>/calculator
docker push <your-username>/calculator:latest
```

## Notes

- Flask's built-in server is used for this exercise and prints a development-server warning. For production, run the app behind a WSGI server such as Gunicorn.
- If you see a "container name already in use" error, remove the old container first with `docker rm calculator_app`.

## Optional: Docker Compose

If you want to use Compose, add a `docker-compose.yml` like this and run `docker compose up`:

```yaml
services:
  calculator:
    image: manimaran04/calculator:latest
    container_name: calculator_app
    ports:
      - "8080:5000"
```

## Author

**manimaran p g** ([manimaran04](https://hub.docker.com/u/manimaran04)), Codomax DevOps Intern

GitHub: *add your repository link here*
