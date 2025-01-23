# Splitwise API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

---

## USER ROUTES

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: `/api/session`
  * Body: none 

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: `/api/session/login`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.doe@example.com",
      "password": "securepassword"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: `/api/users`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "username": "johndoe",
      "password": "securepassword"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe"
      }
    }
    ```

* Error Response: User already exists with the specified email or username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists"
      }
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

---

## EXPENSE ROUTES

### Get All Current User Expenses

Returns all expenses for the logged-in user, including the user ID.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: `/api/expenses`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Expenses": [
        {
          "id": 1,
          "userId": 1,
          "description": "Dinner with friends",
          "amount": 50.00,
          "settled": false,
          "createdBy": 1,
          "participants": [
            {
              "userId": 2,
              "settled": false
            },
            {
              "userId": 3,
              "settled": true
            }
          ]
        }
      ]
    }
    ```

### Create an Expense

Creates a new expense and splits it among participants.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: `/api/expenses`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "description": "Lunch at café",
      "amount": 25.00,
      "participants": [2, 3]
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "description": "Lunch at café",
      "amount": 25.00,
      "settled": false,
      "createdBy": 1,
      "participants": [
        {
          "userId": 2,
          "settled": false
        },
        {
          "userId": 3,
          "settled": false
        }
      ]
    }
    ```

* Error Response: Validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "description": "Description is required",
        "amount": "Amount must be a positive number",
        "participants": "At least one participant is required"
      }
    }
    ```

---

## COMMENT ROUTES

### Get All Comments for an Expense

Returns all comments for a specific expense.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: `/api/expenses/:expenseId/comments`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Comments": [
        {
          "id": 1,
          "expenseId": 2,
          "userId": 3,
          "text": "Great dinner!",
          "createdAt": "2025-01-23T13:00:00"
        }
      ]
    }
    ```

* Error Response: Expense not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```

### Add a Comment to an Expense

Allows a user to add a comment to an expense.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: `/api/expenses/:expenseId/comments`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "text": "Looking forward to the next one!"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "expenseId": 2,
      "userId": 3,
      "text": "Looking forward to the next one!",
      "createdAt": "2025-01-23T13:20:00"
    }
    ```

* Error Response: Validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "errors": {
        "text": "Comment text is required"
      }
    }
    ```
