# Simple Auth – Postman Test Guide

This project contains two small auth servers:
- Basic Auth on port 3000 ([basic_auth.js](basic_auth.js); credentials in [`USERNAME`](basic_auth.js) and [`PASSWORD`](basic_auth.js)).
- Cookie-based session on port 3001 ([cookie_auth.js](cookie_auth.js); session TTL set on `createdAt.expires`).

## Prerequisites
- Node.js 18+
- MongoDB running locally at mongodb://127.0.0.1:27017 (required for cookie auth)

## Install and Run
- Install deps: `npm install` ([package.json](package.json))
- Run Basic Auth server: `node basic_auth.js` (http://localhost:3000)
- Run Cookie Auth server: `node cookie_auth.js` (http://localhost:3001)

## Test with Postman

### 1) Basic Auth (http://localhost:3000)
- Public endpoints:
  - GET `/` → 200
  - GET `/public` → 200
- Protected endpoint:
  - GET `/secure`
    - Without auth → 401 and `WWW-Authenticate` header.
    - With Basic Auth:
      - In Authorization tab, choose “Basic Auth”
      - Username: `admin`, Password: `12345`
      - Send → 200 with protected content.
    - Alternative header (for reference): `Authorization: Basic YWRtaW46MTIzNDU=`

- Public endpoints:
  - GET `/` → 200
  ![alt text](<img/Screenshot 2025-09-27 104935.png>)
  - GET `/public` → 200
  ![alt text](<img/Screenshot 2025-09-27 105015.png>)
- Protected endpoint:
  - GET `/secure`
  ![alt text](<img/Screenshot 2025-09-27 104512.png>)
### 2) Cookie Auth (http://localhost:3001)
- Login (set cookie):
  - POST `/login`
  - Body → raw → JSON:
    {
      "username": "admin",
      "password": "12345"
    }
  - Response → 200 “Logged in!” and sets `auth_cookie_token` (HttpOnly). Postman stores it in the cookie jar for localhost:3001.
  ![alt text](<img/Screenshot 2025-09-27 105254.png>)
  ![alt text](<img/Screenshot 2025-09-27 105335.png>)
  - Check in Database!
  [alt text](<img/Screenshot 2025-09-27 105408.png>)
- Access protected resource:
  - GET `/profile`
  - If cookie is present and valid → 200 with welcome message.
![alt text](<img/Screenshot 2025-09-27 105535.png>)
  - If missing/expired → 401.
- Logout (clear cookie/session):
  - POST `/logout`
  ![alt text](<img/Screenshot 2025-09-27 105611.png>)
  - clear cookie
  ![alt text](<img/Screenshot 2025-09-27 105631.png>)
  - Then GET `/profile` → 401.
  ![alt text](<img/Screenshot 2025-09-27 105735.png>)

- Notes:
  - Sessions and cookies expire after 5 minutes (see [`cookieSchema.createdAt.expires`](cookie_auth.js)).

## Troubleshooting
- If `/profile` returns 401 after login, ensure requests use the same host and port (localhost:3001) so Postman sends the stored cookie.
- Ensure MongoDB is running before starting the cookie auth server.