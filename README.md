# SkinUp — Skincare Recommendation System

SkinUp is a skincare recommendation system that helps users identify their skin type through an interactive assessment and find products suited to their skin profile.

The project consists of a mobile application, a web-based admin panel, and a REST API.

## Features

### Mobile Application
- Interactive skin assessment test.
- Skin type identification based on assessment answers.
- Personalized skincare product recommendations.
- Product catalog with search and filtering.
- User registration, login, and profile management.
- Viewing product details and test results.

### Admin Panel
- Product catalog management.
- Skin assessment test and question management.
- Dashboard with application statistics and analytics.

### Backend
- REST API built with FastAPI.
- User registration and authentication using JWT.
- Password hashing.
- Role-based access control for administrative operations.
- PostgreSQL database integration using SQLAlchemy.
- Skin assessment result calculation and product recommendation endpoints.

## Tech Stack

**Mobile:** React Native, Expo, TypeScript  
**Web:** React, Vite, JavaScript / TypeScript, Recharts  
**Backend:** Python, FastAPI, SQLAlchemy  
**Database:** PostgreSQL  
**Authentication:** JWT, OAuth2, bcrypt  
**Tools:** Git, GitHub, Swagger / OpenAPI

## Project Structure

```text
skincare-system/
├── admin-web/    # Web-based administration panel
├── backend/      # FastAPI application and database models
└── mobile-app/   # React Native mobile application
```

## Getting Started

The project requires Node.js, Python, and PostgreSQL.

### 1. Backend

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment, then install the dependencies listed in `requirements.txt`.

Configure the database connection and JWT secret using environment variables before starting the application.

Start the API:

```bash
uvicorn main:app --reload
```

The API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

### 2. Admin Panel

Navigate to the admin panel directory:

```bash
cd admin-web
npm install
npm run dev
```

### 3. Mobile Application

Navigate to the mobile application directory:

```bash
cd mobile-app
npm install
npx expo start
```

Configure the API base URL in the client configuration to point to your running backend.

## Notes

- A PostgreSQL database must be configured before running the backend.
- Local environment variables and database credentials are not included in this repository.
- The API base URL should be adjusted for the local development environment.

---

**Academic Project**  
Developed as an individual software engineering project.
