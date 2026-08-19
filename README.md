# SecureShare Infrastructure

Docker Compose setup to run the full SecureShare stack (backend, frontend, MySQL) together with a single command.

Related repositories:
- SecureShare-backend: https://github.com/SecureShare-project/SecureShare-backend
- SecureShare-frontend: https://github.com/SecureShare-project/SecureShare-frontend

## Prerequisites

- Docker Desktop installed and running
- This repo cloned as a sibling folder to SecureShare-backend and SecureShare-frontend

## Setup

1. Copy .env.example to .env
2. Fill in real values for DB_PASSWORD, MAIL_PASSWORD (Gmail App Password), and JWT_SECRET

## Run

docker compose up --build

- Frontend: http://localhost:5173
- Backend API: http://localhost:8080
- MySQL: exposed on host port 3307 (mapped to container's 3306, to avoid clashing with a local MySQL install)

## Notes

- The MySQL container starts with an empty database - no data is shared with any local (non-Docker) MySQL instance.
- Data persists across restarts via a named Docker volume (mysql_data), but not across docker compose down -v.
