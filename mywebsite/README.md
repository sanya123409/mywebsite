# My Website — Docker + AWS EC2

A simple website containerized with Docker and deployed on AWS EC2.

## Files
- `index.html` — the website
- `Dockerfile` — builds an Nginx container serving the website

## Run locally
```bash
docker build -t mywebsite .
docker run -d -p 80:80 mywebsite
```
Then open http://localhost

## Deploy on EC2
See the full step-by-step guide included with this project.
