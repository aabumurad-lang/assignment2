# OS Lab - Assignment #3: Containerized App Deployment

## Student Information
- **Name:** Hady Abu Murad
- **Student ID:** 120242268

## Project Overview
This project is a simple static web application built with HTML and served using **Nginx** inside a **Docker** container. It was deployed using **GitHub Codespaces** as a cloud-based Linux environment.

## Deployment Steps
1. Verified Git and Docker installation in the cloud environment.
2. Cloned the repository into `assignment2-prod`.
3. Built the Docker image:
   `docker build -t my-web-app .`
4. Ran the container on port `8080`:
   `docker run -d -p 8080:80 --name web-container my-web-app`
5. Forwarded port `8080` and verified the live application in the browser.

## Live URL
- **URL:** https://fantastic-succotash-r7rrvx57rw46hpgp7-8080.app.github.dev/

## Screenshots
All required screenshots (Git/Docker versions, git clone, docker build, docker ps, and the live web page) are stored in `docs/screenshots/`.
