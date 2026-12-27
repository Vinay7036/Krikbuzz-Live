# Krikbuzz Live - Architecture

## System Overview

Krikbuzz Live uses a React frontend and a Java Spring Boot backend.

`	ext
User Browser
    |
    v
React + Vite Frontend
    |
    | REST API (HTTP)
    v
Spring Boot Backend
    |
    +---- Spring Security + JWT Authentication
    |
    +---- Match Controller
    |
    +---- Ball Service
    |
    +---- Prediction and Leaderboard Services
    |
    +---- Chat and Moderation Services
    |
    +---- Ask the Match Service
    |
    v
H2 Database

Spring Boot Backend
    |
    v
WebSocket
    |
    v
Live Frontend Updates
