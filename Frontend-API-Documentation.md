# Splitwise Frontend API Routes

This documentation details the user-facing routes for the Splitwise project, reflecting the provided wireframes and features implemented in the frontend React application.

---
##Landing Page
Displays the main page to Login or Signup

- **Routes**:
    - 'GET /': Display landing page

## **Authentication**

### **Log In Page**
Displays a login form for the user.

- **Routes**:
  - `GET /login`: Display the login page.
  - `POST /login`: Submit login credentials.

### **Sign Up Page**
Displays a signup form for the user.

- **Routes**:
  - `GET /signup`: Display the signup page.
  - `POST /signup`: Submit user registration information.

### **Logout**
Allows the user to log out of the application.

- **Routes**:
  - `DELETE /logout`: Log out the current user.

---

## **Dashboard**

### **Dashboard Page**
Displays an overview of the user's expenses, including pending and settled expenses, total balances, and interactions with friends.

- **Routes**:
  - `GET /users`: Display the dashboard with expense summaries.

### **Settle Payment Modal**
Allows the user to settle payments with friends from the dashboard.

- **Routes**:
  - `POST /users`: Submit a payment for an expense.

---

## **Expenses**

### **Expense Creation Modal**
Allows the user to create a new expense and split it with friends.

- **Routes**:
  - `GET /expenses`: Display the form for creating a new expense.
  - `POST /expenses`: Submit the new expense details.

### **Expense Detail Page**
Displays details of a single expense, including participants and comments.

- **Routes**:
  - `GET /expenses/:id/payments_due`: Display details of expenses you owe.
  - `GET /expenses/:id/amount_owed` : Display details of expenses owed to you.
  - `PUT /expenses/:id/amount_owed`: Update the details of an expense.
  - `DELETE /expenses/:id/amount_owed`: Delete an expense if it has not been settled.

---

## **Comments**

### **Expense Comments Section**
Displays comments associated with an expense and allows users to interact with them.

- **Routes**:
  - `GET /expenses/:id/comments`: Display all comments for an expense.
  - `POST /expenses/:id/comments`: Add a new comment to an expense.
  - `PUT /comments/:id`: Update an existing comment.
  - `DELETE /comments/:id`: Delete a comment.

### **Comments Page**
Displays a list of comments by the logged-in user.

- **Routes**:
  - `GET /comments`: Display all comments by the logged-in user.
  - `PUT /comments`: Update an existing comment.
  - `DELETE /comments`: Delete a comment.
---

## **Friends**

### **Friends List Page**
Displays a list of the user’s friends and allows management of friendships.

- **Routes**:
  - `GET /friends`: Display all friends of the logged-in user.

### **Add Friend Modal**
Allows the user to send a friend request.

- **Routes**:
  - `POST /friends`: Send a friend request.

### **Manage Friend Requests**
Allows the user to confirm or reject friend requests.

- **Routes**:
  - `PUT /friends`: Confirm a friend request.
  - `DELETE /friends`: Remove a friend from the user’s list.
  - `DELETE /friends`: Remove a friend request from the user’s list.

### **Search Friends**
Allows the user to search for friends to add or interact with.

- **Routes**:
  - `GET /search/friends?query=:query`: Search for friends.

---

## **(Bonus)**

### **Search Friends**
Allows the user to search for friends to add or interact with.

- **Routes**:
  - `GET /search/friends?query=:query`: Search for friends.

---

### **Groups List Page**
Displays a list of groups the user is a part of.

- **Routes**:
  - `GET /groups`: Display all groups for the logged-in user.

### **Group Creation Modal**
Allows the user to create a new group.

- **Routes**:
  - `POST /groups`: Submit new group details.

### **Group Details Page**
Displays details of a specific group, including members and expenses.

- **Routes**:
  - `GET /groups/:id`: Display details of a specific group.
  - `POST /groups/:id/members`: Add new members to the group.
  - `DELETE /groups/:id/members`: Remove members from the group.

### **Recurring Expenses in Groups**
Allows the user to manage recurring expenses within a group.

- **Routes**:
  - `POST /groups/:id/recurring`: Create a recurring expense.
  - `DELETE /groups/:id/recurring/:recurring_id`: Delete a recurring expense.

---

## **Profile**

### **Profile Page**
Allows the user to view and update their profile information.

- **Routes**:
  - `GET /profile`: Display the user’s profile.
  - `PUT /profile`: Update the user’s profile information.

---

## **Search**

### **Search Page**
Allows the user to search for expenses, friends, or groups.

- **Routes**:
  - `GET /search?query=:query`: Display search results for expenses, friends, or groups.

---

This documentation ensures that the frontend routes reflect the wireframe requirements, providing clear navigation and integration with the backend API for a seamless user experience.
