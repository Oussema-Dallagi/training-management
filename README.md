# Training Management System

Web application for training management:

- **Backend:** Spring Boot 3 (Java 21, Maven, PostgreSQL, JWT)
- **Frontend:** React + Vite + TypeScript

## 1) Prerequisites

Install the following tools:

- Java JDK 21
- Maven (or use the included `mvnw.cmd`)
- Node.js 18+ (npm included)
- PostgreSQL 14+

Verify the installed versions:

```powershell
java -version
mvn -version
node -v
npm -v
```

## 2) Project Structure

Project directories:

- **Backend:** `src/main/java` and `src/main/resources`
- **Frontend:** `frontend/`

## 3) Database Configuration

The backend uses PostgreSQL with the following default settings in `src/main/resources/application.properties`:

- **URL:** `jdbc:postgresql://localhost:5432/training_management`
- **Username:** `postgres`
- **Password:** `0`
- **Backend Port:** `8080`

### Create the Database

```sql
CREATE DATABASE training_management;
```

> If necessary, update the database configuration in `application.properties` to match your local environment.

## 4) Install Dependencies

### Backend

From the project root:

```powershell
Set-Location "C:\Users\rezgu\OneDrive\Desktop\formation\formation"
.\mvnw.cmd -q -DskipTests compile
```

### Frontend

```powershell
Set-Location "C:\Users\rezgu\OneDrive\Desktop\formation\formation\frontend"
npm install
```

## 5) Run the Application

### Option A – Two Terminals (Recommended)

#### Terminal 1 – Backend

```powershell
Set-Location "C:\Users\rezgu\OneDrive\Desktop\formation\formation"
.\mvnw.cmd spring-boot:run
```

#### Terminal 2 – Frontend

```powershell
Set-Location "C:\Users\rezgu\OneDrive\Desktop\formation\formation\frontend"
npm run dev
```

### Access URLs

- **Frontend:** http://localhost:5173
- **Backend API:** http://localhost:8080/api
- **Health Check:** http://localhost:8080/api/auth/health

## 6) Test Accounts

Use the following password for all accounts:

**Password:** `admin123`

| Role | Username |
|------|----------|
| Administrator | `admin` |
| Manager | `responsable` |
| Standard User | `simple` |

### Expected Role-Based Redirects (RBAC)

- `standard_user` → `/formations`
- `manager` → `/dashboard`
- `administrator` → `/dashboard`

## 7) Quick Verification

### Frontend

```powershell
Set-Location "C:\Users\rezgu\OneDrive\Desktop\formation\formation\frontend"
npm run lint
npm run build
```

### Backend

```powershell
Set-Location "C:\Users\rezgu\OneDrive\Desktop\formation\formation"
.\mvnw.cmd -q test
```

## 8) Common Issues

### Frontend Cannot Reach the Backend

- Make sure the backend is running on port `8080`.
- Verify that PostgreSQL is running.
- Check the database credentials in `application.properties`.

### Login Fails

- Verify the response from `/api/auth/login`.
- Ensure that the API returns the following fields:
  - `token`
  - `role`
  - `login`

## 9) Production Build

### Frontend

```powershell
Set-Location "C:\Users\rezgu\OneDrive\Desktop\formation\formation\frontend"
npm run build
npm run preview
```

### Backend

```powershell
Set-Location "C:\Users\rezgu\OneDrive\Desktop\formation\formation"
.\mvnw.cmd clean package
java -jar .\target\formation-0.0.1-SNAPSHOT.jar
```
