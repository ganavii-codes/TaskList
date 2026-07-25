# Docker Todo App

A simple Todo List application built using HTML, CSS, JavaScript, Node.js, and Express, containerized with Docker.

## Features
- Add tasks
- Delete tasks
- Responsive interface
- Dockerized deployment

## Technologies
- HTML
- CSS
- JavaScript
- Node.js
- Express.js
- Docker

## Run with Docker

```bash
docker build -t todo-app .
docker run -d -p 8080:8080 --name todo-container todo-app