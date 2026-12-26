# Password Reset Flow Backend

A REST API for user registration, login, logout, and password recovery built with Node.js, Express, MongoDB, JWT, and Nodemailer.

## Features

- User registration with bcrypt password hashing
- Login and logout using an HTTP-only JWT cookie
- Forgot-password email flow
- Password reset with a generated reset token
- MongoDB persistence with Mongoose
- Centralized Express error handling
- Gmail integration through Nodemailer

## Tech Stack

- Node.js
- Express.js
- MongoDB and Mongoose
- JWT
- bcryptjs
- Nodemailer
- dotenv
- CORS and cookie-parser

## Project Structure

```text
config/
  db.js
controllers/
  userControllers.js
middlewares/
  authMiddleware.js
  errorMiddleware.js
models/
  userModel.js
routes/
  userRouters.js
utils/
  generateHashedPassword.js
  generateToken.js
  sendEmail.js
server.js
```

## Getting Started

### Prerequisites

- Node.js 18 or later
- MongoDB Atlas or a local MongoDB instance
- A Gmail account for sending password-reset emails

### Installation

1. Clone the repository:

```bash
git clone https://github.com/Anushree-V/Password-Reset-Flow-backend.git
cd Password-Reset-Flow-backend
```

2. Install dependencies:

```bash
npm install
```

3. Create `config/config.env`:

```env
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>/<database>
JWT_SECRET=your_jwt_secret
FRONTEND_URL=http://localhost:3000
NODEMAILER_USER=your-email@gmail.com
NODEMAILER_PASS=your-gmail-app-password
```

> Use a Gmail App Password for `NODEMAILER_PASS`, not your regular account password.

### Run the Server

Development mode:

```bash
npm run server
```

Production-style mode:

```bash
npm start
```

The API will run at `http://localhost:5000` by default.

## API Endpoints

Base URL:

```text
/api/users
```

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/users/register` | Register a user |
| `POST` | `/api/users/login` | Authenticate and set the JWT cookie |
| `POST` | `/api/users/logout` | Clear the JWT cookie |
| `POST` | `/api/users/forgotpassword` | Send a password-reset link |
| `PUT` | `/api/users/resetpassword/:token` | Reset the password |

### Register

```http
POST /api/users/register
Content-Type: application/json

{
  "name": "Alex",
  "email": "alex@example.com",
  "password": "secure123"
}
```

### Login

```http
POST /api/users/login
Content-Type: application/json

{
  "email": "alex@example.com",
  "password": "secure123"
}
```

Successful login sets an HTTP-only cookie named `jwt`.

### Logout

```http
POST /api/users/logout
```

### Forgot Password

```http
POST /api/users/forgotpassword
Content-Type: application/json

{
  "email": "alex@example.com"
}
```

The API creates a reset token, stores it on the user document, and emails a link in this format:

```text
<FRONTEND_URL>/resetpassword/<reset-token>
```

### Reset Password

The reset token must be included in the request body. It may also be present in the URL parameter as shown below.

```http
PUT /api/users/resetpassword/<reset-token>
Content-Type: application/json

{
  "token": "<reset-token>",
  "password": "newSecure123"
}
```

## Password Reset Flow

1. The user submits the registered email address.
2. The server generates a random reset token.
3. The token is stored on the MongoDB user document.
4. Nodemailer sends a reset link to the frontend.
5. The frontend sends the token and new password to the reset endpoint.
6. The server hashes the new password and updates the user.
7. The stored reset token is cleared.

## Security Notes

- Passwords are hashed with bcrypt before storage.
- Login sessions use HTTP-only JWT cookies.
- Do not commit `config/config.env` or any credentials.
- Use HTTPS and appropriate cookie security settings in production.
- Reset tokens should be treated as secret and short-lived credentials.

## License

ISC
