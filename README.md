# Krikbuzz Live

A real-time cricket match centre built with React and Spring Boot.

## Features
- JWT authentication and role-based access
- Live cricket scoreboard
- Ball-by-ball delivery storage
- WebSocket live score updates
- Over predictions and leaderboard
- Fan chat with moderation and rate limiting
- Ask the Match using stored match data

## Technology Stack
- Frontend: React, Vite, JavaScript, CSS
- Backend: Java 21, Spring Boot, Spring Security, Spring Data JPA
- Database: H2 for local development
- Build tool: Maven

## Run Locally

Backend:
`powershell
cd backend
.\mvnw.cmd spring-boot:run
