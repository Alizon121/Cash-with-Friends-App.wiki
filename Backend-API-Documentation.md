# Splitwise API Documentation

This documentation covers the API routes for the Splitwise project, enabling functionality for users to manage expenses, comments, payments, friends, and groups. Each section provides details on the API routes, methods, request parameters, and responses.

---

## **Authentication**
- This section includes routes for user signup, login, and authentication.

### **Sign Up a User**
- **Description**: Allows a new user to create an account.
- **Route**: `POST /api/auth/signup`
- **Request Body**:
  ```json
  {
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com",
    "username": "johndoe",
    "password": "securepassword"
  }
  ```
- **Response**:
  ```json
  {
    "id": 1,
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com",
    "username": "johndoe",
    "created_at": "2025-01-23T12:00:00"
  }
  ```

### **Login a User**
- **Description**: Allows an existing user to log in.
- **Route**: `POST /api/auth/login`
- **Request Body**:
  ```json
  {
    "email": "john.doe@example.com",
    "password": "securepassword"
  }
  ```
- **Response**:
  ```json
  {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": 1,
      "first_name": "John",
      "last_name": "Doe",
      "email": "john.doe@example.com",
      "username": "johndoe"
    }
  }
  ```

### **Get Current User**
- **Description**: Retrieves the currently authenticated user's information.
- **Route**: `GET /api/auth/me`
- **Response**:
  ```json
  {
    "id": 1,
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@example.com",
    "username": "johndoe",
    "created_at": "2025-01-23T12:00:00"
  }
  ```

---

## **API Routes: Expenses**

This module allows users to manage their expenses, including creating, viewing, updating, and deleting expenses.

### **Get All Expenses**
- **Description**: Retrieves all expenses for the logged-in user, including pending and settled ones.
- **Route**: `GET /api/expenses`
- **Request Parameters**:
  - None
- **Response**:
  ```json
  [
    {
      "id": 1,
      "description": "Dinner with friends",
      "amount": 50.00,
      "settled": false,
      "created_by": 2,
      "created_at": "2025-01-23T12:34:56",
      "updated_at": "2025-01-23T12:34:56",
      "participants": [
        {
          "user_id": 3,
          "settled": false
        },
        {
          "user_id": 4,
          "settled": true
        }
      ]
    }
  ]
  ```

### **Create an Expense**
- **Description**: Allows a user to create a new expense and split it with other users.
- **Route**: `POST /api/expenses`
- **Request Body**:
  ```json
  {
    "description": "Lunch at café",
    "amount": 25.00,
    "participants": [2, 3] // IDs of users sharing the expense
  }
  ```
- **Response**:
  ```json
  {
    "id": 2,
    "description": "Lunch at café",
    "amount": 25.00,
    "settled": false,
    "created_by": 1,
    "participants": [
      {
        "user_id": 2,
        "settled": false
      },
      {
        "user_id": 3,
        "settled": false
      }
    ],
    "created_at": "2025-01-23T12:40:00"
  }
  ```

### **Update an Expense**
- **Description**: Allows the creator to update an existing expense's details.
- **Route**: `PUT /api/expenses/:id`
- **Request Body**:
  ```json
  {
    "description": "Updated dinner description",
    "amount": 60.00
  }
  ```
- **Response**:
  ```json
  {
    "id": 1,
    "description": "Updated dinner description",
    "amount": 60.00,
    "settled": false,
    "created_by": 2,
    "updated_at": "2025-01-23T12:50:00"
  }
  ```

### **Delete an Expense**
- **Description**: Allows the creator to delete an expense if it has not been settled.
- **Route**: `DELETE /api/expenses/:id`
- **Response**:
  ```json
  {
    "message": "Expense deleted successfully"
  }
  ```

### **Submit Payment for an Expense**
- **Description**: Allows a user to submit payment for a specific expense.
- **Route**: `POST /api/expenses/:id/payments`
- **Request Body**:
  ```json
  {
    "payer_id": 1,
    "amount": 25.00
  }
  ```
- **Response**:
  ```json
  {
    "id": 1,
    "expense_id": 2,
    "payer_id": 1,
    "amount": 25.00,
    "paid_at": "2025-01-23T14:00:00"
  }
  ```

---

## **API Routes: Comments**

This module allows users to manage comments related to expenses.

### **Get All Comments for an Expense**
- **Description**: Retrieves all comments for a specific expense.
- **Route**: `GET /api/expenses/:id/comments`
- **Response**:
  ```json
  [
    {
      "id": 1,
      "expense_id": 2,
      "user_id": 3,
      "comment_text": "This was a great dinner!",
      "created_at": "2025-01-23T13:00:00",
      "updated_at": "2025-01-23T13:10:00"
    }
  ]
  ```

### **Create a Comment**
- **Description**: Allows a user to add a comment to an expense they are a part of.
- **Route**: `POST /api/expenses/:id/comments`
- **Request Body**:
  ```json
  {
    "comment_text": "Looking forward to the next one!"
  }
  ```
- **Response**:
  ```json
  {
    "id": 2,
    "expense_id": 2,
    "user_id": 3,
    "comment_text": "Looking forward to the next one!",
    "created_at": "2025-01-23T13:20:00"
  }
  ```

### **Update a Comment**
- **Description**: Allows a user to update one of their comments on an expense.
- **Route**: `PUT /api/comments/:id`
- **Request Body**:
  ```json
  {
    "comment_text": "Updated comment text"
  }
  ```
- **Response**:
  ```json
  {
    "id": 2,
    "expense_id": 2,
    "user_id": 3,
    "comment_text": "Updated comment text",
    "updated_at": "2025-01-23T14:00:00"
  }
  ```

### **Delete a Comment**
- **Description**: Allows a user to delete one of their comments from an expense.
- **Route**: `DELETE /api/comments/:id`
- **Response**:
  ```json
  {
    "message": "Comment deleted successfully"
  }
  ```

---

## **API Routes: Payments**

### **Get All Payments**
- **Description**: Retrieves all prior and pending payments for the logged-in user.
- **Route**: `GET /api/payments`
- **Response**:
  ```json
  [
    {
      "id": 1,
      "expense_id": 2,
      "payer_id": 3,
      "paid_at": "2025-01-23T14:00:00",
      "amount": 25.00
    }
  ]
  ```

---

## **API Routes: Friends**

### **Get All Friends**
- **Description**: Retrieves all friends of the logged-in user.
- **Route**: `GET /api/friends`
- **Response**:
  ```json
  [
    {
      "user_id": 1,
      "friend_id": 2,
      "nickname": "John",
      "pending_status": false,
      "created_at": "2025-01-23T12:00:00"
    }
  ]
  ```

### **Add a Friend**
- **Description**: Allows a user to send a friend request to another user.
- **Route**: `POST /api/friends`
- **Request Body**:
  ```json
  {
    "friend_id": 2
  }
  ```
- **Response**:
  ```json
  {
    "message": "Friend request sent successfully"
  }
  ```

### **Confirm a Friend Request**
- **Description**: Allows a user to confirm a pending friend request.
- **Route**: `PUT /api/friends/:id/confirm`
- **Response**:
  ```json
  {
    "message": "Friend request confirmed"
  }
  ```

### **Delete a Friend**
- **Description**: Allows a user to delete an existing friend from their friends list.
- **Route**: `DELETE /api/friends/:id`
- **Response**:
  ```json
  {
    "message": "Friend deleted successfully"
  }
  ```

---

## **API Routes: Groups (Bonus)**

### **Get All Groups**
- **Description**: Retrieves all groups the logged-in user is a part of.
- **Route**: `GET /api/groups`
- **Response**:
  ```json
  [
    {
      "id": 1,
      "name": "Dinner Crew",
      "created_at": "2025-01-23T12:10:00",
      "updated_at": "2025-01-23T12:20:00"
    }
  ]
  ```

### **Create a Group**
- **Description**: Allows a user to create a new group.
- **Route**: `POST /api/groups`
- **Request Body**:
  ```json
  {
    "name": "Office Team",
    "members": [2, 3, 4]
  }
  ```
- **Response**:
  ```json
  {
    "id": 2,
    "name": "Office Team",
    "created_at": "2025-01-23T12:30:00",
    "members": [
      {
        "user_id": 2
      },
      {
        "user_id": 3
      },
      {
        "user_id": 4
      }
    ]
  }
  ```

### **Add Members to a Group**
- **Description**: Allows a user to add members to an existing group.
- **Route**: `POST /api/groups/:id/members`
- **Request Body**:
  ```json
  {
    "members": [5, 6]
  }
  ```
- **Response**:
  ```json
  {
    "message": "Members added successfully"
  }
  ```

### **Remove Members from a Group**
- **Description**: Allows a user to remove members from an existing group.
- **Route**: `DELETE /api/groups/:id/members`
- **Request Body**:
  ```json
  {
    "members": [5]
  }
  ```
- **Response**:
  ```json
  {
    "message": "Members removed successfully"
  }
  ```

### **Create Recurring Expense for a Group**
- **Description**: Allows a user to create a recurring expense within a group.
- **Route**: `POST /api/groups/:id/recurring`
- **Request Body**:
  ```json
  {
    "description": "Monthly Dinner",
    "amount": 150.00,
    "interval": "monthly",
    "participants": [2, 3, 4]
  }
  ```
- **Response**:
  ```json
  {
    "id": 1,
    "group_id": 2,
    "description": "Monthly Dinner",
    "amount": 150.00,
    "interval": "monthly",
    "participants": [
      {
        "user_id": 2
      },
      {
        "user_id": 3
      },
      {
        "user_id": 4
      }
    ]
  }
  ```

### **Delete Recurring Expense for a Group**
- **Description**: Allows a user to delete a recurring expense within a group.
- **Route**: `DELETE /api/groups/:id/recurring/:recurring_id`
- **Response**:
  ```json
  {
    "message": "Recurring expense deleted successfully"
  }
  ```
