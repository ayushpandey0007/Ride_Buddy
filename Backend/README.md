# Backend API Documentation

## POST /users/register

Description:
Registers a new user and returns an authentication token and the created user object.

Endpoint:
- Method: POST
- URL: /users/register
- Headers:
  - Content-Type: application/json

Request body (JSON):
- fullname (object) - required
  - firstname (string) - required, minimum 3 characters
  - lastname (string) - optional, minimum 3 characters if provided
- email (string) - required, must be a valid email
- password (string) - required, minimum 6 characters

Example request:
```json
{
  "fullname": {
    "firstname": "John",
    "lastname": "Doe"
  },
  "email": "john.doe@example.com",
  "password": "secret123"
}
```

Validation rules & possible responses:
- 201 Created
  - Returned when a user is successfully created.
  - Response body:
    ```json
    {
      "token": "<jwt-token>",
      "user": { /* created user object (password not returned) */ }
    }
    ```
- 400 Bad Request
  - Returned when validation fails. Response body includes validation errors:
    ```json
    {
      "errors": [
        { "msg": "Invalid Email", "param": "email", ... },
        { "msg": "Firstname must be atleast of 3 characters", "param": "fullname.firstname", ... }
      ]
    }
    ```
- 500 Internal Server Error
  - Returned on unexpected server errors.

Notes:
- Send requests with `Content-Type: application/json`.
- `lastname` is optional but should be at least 3 characters if provided.
