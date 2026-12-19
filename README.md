# BikeHub Backend – Sprint 1

An original NestJS backend for BikeHub. This sprint focuses on user registration, password hashing, login, MongoDB persistence, and request validation.

## Requirements
- Node.js LTS
- MongoDB Atlas account (or local MongoDB)
- Postman
- Git

## Setup on macOS
```bash
# 1. Open this project folder in Terminal
cd bikehub-backend-sprint1

# 2. Install dependencies
npm install

# 3. Create your environment file
cp .env.example .env

# 4. Edit .env and add your MongoDB connection string and a private JWT secret
nano .env

# 5. Start the development server
npm run start:dev
```

Server base URL: `http://localhost:8089/api/v1`

## API endpoints

### Register
`POST http://localhost:8089/api/v1/users/register`

JSON body:
```json
{
  "name": "Sumit",
  "email": "sumit@example.com",
  "password": "BikeHub123"
}
```

### Login
`POST http://localhost:8089/api/v1/auth/login`

JSON body:
```json
{
  "email": "sumit@example.com",
  "password": "BikeHub123"
}
```

A successful login returns a signed JWT access token. Keep the token private.

## Validation and security
- Global `ValidationPipe` rejects invalid request data and removes unexpected properties.
- Email addresses are normalized to lowercase.
- Passwords are hashed with bcryptjs before being stored.
- The password field is excluded from normal user query results and API responses.
- Duplicate email addresses return HTTP 409.
- Invalid login details return HTTP 401.
- JWT secret is read from `.env`, not committed to Git.

## Postman evidence to capture
1. Open the imported `postman/BikeHub-Sprint1.postman_collection.json` collection.
2. Run **Register User** with a new email address. Capture the successful response.
3. Run **Login User** with the same email and password. Capture the token response (hide the token if sharing publicly).
4. Try registering the same email again and capture the duplicate-email response (optional evidence).

## MongoDB evidence to capture
1. Open MongoDB Atlas → Browse Collections.
2. Open the `bikehub` database and `users` collection.
3. Capture the created user document. Show `name`, `email`, and the hashed `password` value; do not expose credentials or connection strings.

## Push to your own public GitHub repository
Create an empty public repository named `bikehub-backend-sprint1`, then run:
```bash
git init
git branch -M main
git add .
git commit -m "Complete BikeHub backend sprint 1"
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/bikehub-backend-sprint1.git
git push -u origin main
```

Do not commit `.env` or publish your MongoDB URI/JWT secret.
