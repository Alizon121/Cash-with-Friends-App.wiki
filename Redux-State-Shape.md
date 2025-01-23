```json
{
    "session": {
      "user": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe",
        "created_at": "2025-01-23T12:00:00",
        "updated_at": "2025-01-23T12:00:00"
      }
    },
    "users": {
      "1": {
        "id": 1,
        "first_name": "John",
        "last_name": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe",
        "created_at": "2025-01-23T12:00:00",
        "updated_at": "2025-01-23T12:00:00"
      },
      "2": {
        "id": 2,
        "first_name": "Jane",
        "last_name": "Smith",
        "email": "jane.smith@example.com",
        "username": "janesmith",
        "created_at": "2025-01-23T12:10:00",
        "updated_at": "2025-01-23T12:00:00"
      }
    },
    "expenses": {
      "1": {
        "id": 1,
        "description": "Dinner with friends",
        "amount": 50.00,
        "settled": false,
        "created_by": 2,
        "created_at": "2025-01-23T12:34:56",
        "updated_at": "2025-01-23T12:34:56",
        "participants": [3, 4]
      }
    },
    "expenseParticipants": {
      "1": {
        "expense_participant_id": 1,
        "user_id": 3,
        "expense_id": 1,
        "settled": false,
        "created_at": "2025-01-23T12:35:00",
        "updated_at": "2025-01-23T12:35:00"
      },
      "2": {
        "expense_participant_id": 2,
        "user_id": 4,
        "expense_id": 1,
        "settled": true,
        "created_at": "2025-01-23T12:35:00",
        "updated_at": "2025-01-23T12:35:00"
      }
    },
    "comments": {
      "1": {
        "id": 1,
        "expense_id": 1,
        "user_id": 3,
        "comment_text": "This was a great dinner!",
        "created_at": "2025-01-23T13:00:00",
        "updated_at": "2025-01-23T13:10:00"
      }
    },
    "payments": {
      "1": {
        "id": 1,
        "expense_id": 1,
        "payer_id": 3,
        "paid_at": "2025-01-23T14:00:00",
        "amount": 25.00
      }
    },
    "friends": {
      "1": {
        "user_id": 1,
        "friend_id": 2,
        "nickname": "John",
        "pending_status": false,
        "created_at": "2025-01-23T12:00:00"
      }
    },
    "groups": {
      "1": {
        "id": 1,
        "name": "Dinner Crew",
        "created_at": "2025-01-23T12:10:00",
        "updated_at": "2025-01-23T12:20:00"
      }
    }
  }
```