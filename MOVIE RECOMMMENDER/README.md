# Movie Recommender System

A simple movie recommendation website built with Java Spring Boot backend, HTML/CSS/JavaScript frontend, and MySQL database.

## Setup Instructions

### 1. Database Setup
- Install MySQL and create database using `database/schema.sql`
- Update database credentials in `backend/src/main/resources/application.properties`

### 2. Backend Setup
```bash
cd backend
mvn spring-boot:run
```
Backend will run on http://localhost:8080

### 3. Frontend Setup
- Open `frontend/index.html` in a web browser
- Or serve with a local web server

## Features
- Search movies by title
- Filter movies by genre
- Get top-rated movie recommendations
- Responsive movie grid display

## API Endpoints
- GET `/api/movies` - Get all movies
- GET `/api/movies/search?query={title}` - Search movies
- GET `/api/movies/genre/{genre}` - Filter by genre
- GET `/api/movies/recommendations` - Get recommendations

## Technologies Used
- Backend: Java Spring Boot, JPA, MySQL
- Frontend: HTML, CSS, JavaScript
- Database: MySQL