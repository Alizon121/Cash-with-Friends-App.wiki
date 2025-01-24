# Splitwise Backend API Documentation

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

* **Require Authentication**: true  
* **Request**  
  - **Method**: GET  
  - **Route path**: `/api/expenses`  
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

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

Creates a new expense using `username` for participants.

- **Require Authentication**: true  
- **Require Proper Authorization**: Only logged-in users can create expenses.  
- **Request**  
  - **Method**: `POST`  
  - **Route path**: `/api/expenses`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  

    ```json
    {
      "description": "Lunch at café",
      "amount": 25.00,
      "participants": ["jane_smith", "bob_brown"]
    }
    ```

---

#### Successful Response

- **Status Code**: `201`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

  ```json
  {
    "id": 2,
    "description": "Lunch at café",
    "amount": 25.00,
    "settled": false,
    "createdBy": "john_doe",
    "participants": [
      {
        "username": "jane_smith",
        "settled": false
      },
      {
        "username": "bob_brown",
        "settled": false
      }
    ]
  }
Error Response: Participant Not Found
Status Code: 404

Headers:

Content-Type: application/json
Body:

json

{
  "message": "Participant not found"
}
Error Response: Validation Errors
Status Code: 400

Headers:

Content-Type: application/json
Body:

json

{
  "message": "Validation error",
  "errors": {
    "description": "Description is required",
    "amount": "Amount must be a positive number",
    "participants": "At least one participant is required"
  }
}


### Delete an Expense

Deletes a specific expense created by the current user.

* **Require Authentication**: true  
* **Require Proper Authorization**: Only the user who created the expense can delete it.  
* **Request**  
  - **Method**: DELETE  
  - **Route Path**: `/api/expenses/:id`  
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "message": "Expense deleted successfully"
    }
    ```

#### Error Responses

1. **Authentication Required**  
   - **Status Code**: `401`  
   - **Body**:  

    ```json
    {
      "message": "Authentication required"
    }
    ```

2. **Authorization Required**  
   - **Status Code**: `403`  
   - **Body**:  

    ```json
    {
      "message": "Forbidden"
    }
    ```

3. **Expense Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```

---

### Settle an Expense

Marks a specific expense as settled by all participants.

* **Require Authentication**: true  
* **Require Proper Authorization**: Only the creator of the expense or a participant can settle it.  
* **Request**  
  - **Method**: PUT  
  - **Route Path**: `/api/expenses/:id/settle`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  

    ```json
    {
      "settled": true
    }
    ```

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "id": 1,
      "description": "Dinner with friends",
      "amount": 50.00,
      "settled": true,
      "createdBy": 1,
      "participants": [
        {
          "userId": 2,
          "settled": true
        },
        {
          "userId": 3,
          "settled": true
        }
      ],
      "updatedAt": "2025-01-23T15:30:00"
    }
    ```

#### Error Responses

1. **Authentication Required**  
   - **Status Code**: `401`  
   - **Body**:  

    ```json
    {
      "message": "Authentication required"
    }
    ```

2. **Authorization Required**  
   - **Status Code**: `403`  
   - **Body**:  

    ```json
    {
      "message": "Forbidden"
    }
    ```

3. **Expense Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "Expense couldn't be found"
    }
    ```

4. **Expense Already Settled**  
   - **Status Code**: `400`  
   - **Body**:  

    ```json
    {
      "message": "Expense is already settled"
    }
    ```
---

## COMMENT ROUTES

### Get All Comments for an Expense

Returns all comments for a specific expense.

* Require Authentication: true
* Require Proper Authorization: true
* Request
  * Method: GET
  * Route path: `/api/expenses/:id/comments`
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
* Require Proper Authorization: Only participants of the expense can comment.
* Request
  * Method: POST
  * Route path: `/api/expenses/:id/comments`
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

---

## PAYMENT ROUTES

### Get All Payments for an Expense

Returns all payments associated with a specific expense.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * Route path: `/api/expenses/:id/payments`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Payments": [
        {
          "id": 1,
          "expenseId": 2,
          "payerId": 3,
          "amount": 25.00,
          "paidAt": "2025-01-23T15:00:00"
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


### Add a Payment to an Expense

Allows a user to record a payment made toward an expense.

* Require Authentication: true
* Require Proper Authorization: Only participants of the expense can record payments.
* Request
  * Method: POST
  * Route path: `/api/expenses/:id/payments`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "payerId": 3,
      "amount": 25.00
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
      "payerId": 3,
      "amount": 25.00,
      "paidAt": "2025-01-23T15:30:00"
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
        "amount": "Payment amount must be a positive number"
      }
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

---

### Update a Payment

Allows a user to update details of a payment they recorded.

* Require Authentication: true
* Require Proper Authorization: Only the payer of the payment can update it.
* Request
  * Method: PUT
  * Route path: `/api/payments/:id`
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "amount": 30.00
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 2,
      "expenseId": 2,
      "payerId": 3,
      "amount": 30.00,
      "paidAt": "2025-01-23T15:30:00"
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
        "amount": "Payment amount must be a positive number"
      }
    }
    ```

* Error Response: Payment not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Payment couldn't be found"
    }
    ```

---

### Delete a Payment

Allows a user to delete a payment they recorded.

* Require Authentication: true
* Require Proper Authorization: Only the payer of the payment can delete it.
* Request
  * Method: DELETE
  * Route path: `/api/payments/:id`
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Payment deleted successfully"
    }
    ```

* Error Response: Payment not found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Payment couldn't be found"
    }
    


## Get All Payments of a User

Returns all payments made by the logged-in user, providing a detailed payment history.

- **Require Authentication**: true  
- **Require Authorization**: true  
- **Request**  
  - **Method**: `GET`  
  - **Route path**: `/api/users/:id/payments`  
  - **Body**: None  

---

### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

  ```json
  {
    "Payments": [
      {
        "id": 1,
        "expenseId": 2,
        "payerId": 1,
        "amount": 50.00,
        "paidAt": "2025-01-23T14:00:00",
        "description": "Dinner with friends",
        "participants": [2, 3]
      },
      {
        "id": 2,
        "expenseId": 5,
        "payerId": 1,
        "amount": 30.00,
        "paidAt": "2025-01-20T10:30:00",
        "description": "Movie night snacks",
        "participants": [4]
      }
    ]
  }
Error Response: Authentication Required
Status Code: 401

Headers:

Content-Type: application/json
Body:

```json

{
  "message": "Authentication required"
}
```
Error Response: Authorization Required
Status Code: 403

Headers:

Content-Type: application/json
Body:

```json

{
  "message": "Forbidden"
}
```
Error Response: Payments Not Found
Status Code: 404

Headers:

Content-Type: application/json
Body:

```json

{
  "message": "No payments found for the current user"
}
```

---

## FRIENDS ROUTES

### Get All Friends

Returns a list of all friends for the logged-in user.

* **Require Authentication**: true  
* **Request**  
  - **Method**: GET  
  - **Route Path**: `/api/friends`  
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "Friends": [
        {
          "id": 1,
          "firstName": "Alice",
          "lastName": "Johnson",
          "email": "alice.johnson@example.com",
          "username": "alicej"
        },
        {
          "id": 2,
          "firstName": "Bob",
          "lastName": "Smith",
          "email": "bob.smith@example.com",
          "username": "bobsmith"
        }
      ]
    }
    ```

---

### Add a Friend

Sends a friend request or immediately adds a friend if both users agree.

* **Require Authentication**: true  
* **Request**  
  - **Method**: POST  
  - **Route Path**: `/api/friends`  
  - **Headers**:  
    - `Content-Type: application/json`  
  - **Body**:  

    ```json
    {
      "friendId": 2
    }
    ```

#### Successful Response

- **Status Code**: `201`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "message": "Friend request sent successfully"
    }
    ```

#### Error Responses

1. **Authentication Required**  
   - **Status Code**: `401`  
   - **Body**:  

    ```json
    {
      "message": "Authentication required"
    }
    ```

2. **Friend Already Added**  
   - **Status Code**: `400`  
   - **Body**:  

    ```json
    {
      "message": "User is already your friend"
    }
    ```

3. **User Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "User not found"
    }
    ```

---

### Accept a Friend Request

Accepts a pending friend request.

* **Require Authentication**: true  
* **Request**  
  - **Method**: PUT  
  - **Route Path**: `/api/friends/:id/accept`  
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "message": "Friend request accepted successfully"
    }
    ```

#### Error Responses

1. **Authentication Required**  
   - **Status Code**: `401`  
   - **Body**:  

    ```json
    {
      "message": "Authentication required"
    }
    ```

2. **Friend Request Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "Friend request not found"
    }
    ```

---

### Remove a Friend

Removes a friend from the logged-in user's friend list.

* **Require Authentication**: true  
* **Request**  
  - **Method**: DELETE  
  - **Route Path**: `/api/friends/:id`  
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "message": "Friend removed successfully"
    }
    ```

#### Error Responses

1. **Authentication Required**  
   - **Status Code**: `401`  
   - **Body**:  

    ```json
    {
      "message": "Authentication required"
    }
    ```

2. **Friend Not Found**  
   - **Status Code**: `404`  
   - **Body**:  

    ```json
    {
      "message": "Friend not found"
    }
    ```

---

### Get All Pending Friend Requests

Returns a list of all pending friend requests for the logged-in user.

* **Require Authentication**: true  
* **Request**  
  - **Method**: GET  
  - **Route Path**: `/api/friends/requests`  
  - **Body**: None  

#### Successful Response

- **Status Code**: `200`  
- **Headers**:  
  - `Content-Type: application/json`  
- **Body**:  

    ```json
    {
      "PendingRequests": [
        {
          "id": 1,
          "firstName": "Charlie",
          "lastName": "Brown",
          "email": "charlie.brown@example.com",
          "username": "charlieb"
        },
        {
          "id": 2,
          "firstName": "Dana",
          "lastName": "White",
          "email": "dana.white@example.com",
          "username": "danawhite"
        }
      ]
    }
    ```

#### Error Responses

1. **Authentication Required**  
   - **Status Code**: `401`  
   - **Body**:  

    ```json
    {
      "message": "Authentication required"
    }
    ```
