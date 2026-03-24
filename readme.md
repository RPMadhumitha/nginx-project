# Nginx Reverse Proxy Project

## 📌 Project Description

This project demonstrates how to use **Nginx as a Reverse Proxy** for a Python Flask application running inside Docker containers.

The project uses:

* Docker
* Docker Compose
* Nginx
* Python Flask

Nginx forwards incoming requests to the backend Python app.

---

## 📂 Project Structure

```
ngnix-project/
│
├── app/
│   ├── app.py
│   └── Dockerfile
│
├── nginx/
│   ├── nginx.conf
│   └── Dockerfile
│
├── docker-compose.yml
└── README.md
```

---

## ⚙️ How It Works

```
Browser → Nginx → Python App
```

* User sends request to Nginx
* Nginx acts as reverse proxy
* Request forwarded to Flask app
* Response returned to browser

---

## 🐍 Python App

Simple Flask app running on port 5000.

app/app.py

```
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello from Python App"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

---

## 🌐 Nginx Configuration

nginx/nginx.conf

```
events {}

http {

    server {
        listen 80;

        location / {
            proxy_pass http://app:5000;
        }

    }

}
```

Nginx forwards requests to the app container.

---

## 🐳 Docker Compose

docker-compose.yml

```
version: "3"

services:

  app:
    build: ./app
    container_name: app
    ports:
      - "5000:5000"

  nginx:
    build: ./nginx
    container_name: nginx
    ports:
      - "8080:80"
    depends_on:
      - app
```

---

## ▶️ How to Run

Run the following command:

```
docker compose up --build
```

Open browser:

```
http://localhost:8080
```

Output:

```
Hello from Python App
```

---

## Deliverables

* nginx.conf
* Nginx Dockerfile
* docker-compose.yml
* Screenshot of browser / curl output

---

## Author

Madhumitha
