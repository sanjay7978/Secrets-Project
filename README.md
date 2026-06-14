# Secrets App 🔑

An anonymous secret sharing web app where users can register, log in, and share their secrets without revealing their identity.

## Features

- User registration and login with email & password
- Google OAuth 2.0 sign-in
- Password hashing with bcrypt
- Session management with Passport.js
- Submit and view your anonymous secret
- PostgreSQL database

## Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** PostgreSQL
- **Authentication:** Passport.js (Local + Google OAuth 2.0)
- **Templating:** EJS
- **Security:** bcrypt, express-session

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-username/secrets-app.git
cd secrets-app
```

### 2. Install dependencies
```bash
npm install
```

### 3. Set up the database
Create a PostgreSQL database and run:
```bash
psql -U your_username -d your_database -f solution-queries.sql
```

### 4. Configure environment variables
Create a `.env` file in the root directory:
