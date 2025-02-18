# Cash with Friends
***

Here is a live version of Cash with Friends:  https://cash-with-friends-app.onrender.com/

Cash with friends is a replica of the Splitwise application. The backend of the application is built on Python3 and Flask with PostgresQL database. The frontend is structured on React/Redux for creating a normalized, global state.

## Features & Implementation
***

### Single-Page App

#### React Router and Components

* Cash with Friends is a single page app with each page rendered at "/". The React router ensures that the applications components are reached by adding paths to the root route.

#### Frontend and Backend Interaction

* The data from the backend is retrieved by reaching an api endpoint. The data retrieved from the backend path is then hydrated in the Redux state, which is accessible from the frontend framework. The information passed from backend to frontend allows for secure, normalized, and efficient rendering.

### Authentication

<img width="1249" alt="Screenshot 2025-02-17 at 7 30 54 PM" src="https://github.com/user-attachments/assets/a5210f7b-e51a-4c23-ac25-321112fc5738" />

##### Landing Page

Users are required to signup or login to be authenticated. Access to all other  pages of the application will be redirected to the landing page. The application uses Flask built-in methods to inject a csrf-token into cookies and ensure that user is authenticated before navigating to other pages.

#### User Dashboard
<img width="1246" alt="Screenshot 2025-02-17 at 7 35 14 PM" src="https://github.com/user-attachments/assets/586dc882-a638-4685-b090-c7216d915a09" />

* The user dashboard displays the current user's amount owed, owes amount, and the total amount from expenses. The user dashboard page implements the expense slice of state to retrieve information that is retrieved from the database using the pending_expenses() route handler.

* The current user is able to settle an expense that the current user owes, using and UPDATE operation executed by the settle_expense() handler. The current user may view details for an expense for which a current user owes by navigating to the "expenses/:id/payment_due" page, or view details for an expense that is owed to the current user by navigating to the "expenses/:id/payment_due" page.

* The current user is able to create a new expense by setting a new Expense instance in the expenses slice of state, and add a friend by setting a new Friend instance in the friends slice of state from the user dashboard. The current also may navigate to different pages using the profile dropdown menu located on the navigation bar.