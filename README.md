# Role-Based JWT Authentication API (Admin, User, Moderator)

This project demonstrates how to build **Role-Based Access Control (RBAC)** using **Node.js + Express + JWT**.

Users can log in with different roles, and only the correct roles can access specific routes.

---

## ✅ Features
- JWT-based authentication
- Role-based authorization (Admin, User, Moderator)
- Protected backend routes
- Middleware to verify JWTs
- Middleware to allow only specific roles

---

## 🚀 How to Run

### 1. Install dependencies
```
npm install
```

### 2. Start server
```
npm start
```

Server runs at:
```
http://localhost:3000
```

---

## 📌 API Routes

### ✅ 1. POST `/login`
Example body:
```json
{
  "id": 1,
  "username": "adminUser",
  "password": "adminpass123",
  "role": "Admin"
}
```

Returns:
```
{
  "token": "<jwt_token>"
}
```

---

### ✅ 2. GET `/admin-dashboard`
Requires:
```
Authorization: Bearer <token>
```
Only Admin can access.

---

### ✅ 3. GET `/moderator-panel`
Only Moderator can access.

---

### ✅ 4. GET `/user-profile`
All authenticated users can access.

---

## ✅ Role Permissions
| Role       | Admin Dashboard | Moderator Panel | User Profile |
|------------|----------------|----------------|--------------|
| Admin      | ✅ Allowed      | ❌ Denied       | ✅ Allowed   |
| Moderator  | ❌ Denied       | ✅ Allowed      | ✅ Allowed   |
| User       | ❌ Denied       | ❌ Denied       | ✅ Allowed   |

---

## ✅ Matches Expected Output
This project outputs:
- ✅ Successful login JWT
- ✅ 200 Admin access
- ✅ 403 forbidden for insufficient role
- ✅ Successful user profile response

---

## ✅ Author
Nimbus Practice – Role-Based Access Control with JWT
