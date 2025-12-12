# Authentication

HealthPal uses JWT-based authentication.

---

## 🔐 Register (POST /profile/auth/register)

### Request Body

### Description
- Saves user in `users` table.
- Automatically creates:
  - `patient` row → if role = patient  
  - `doctor` row → if role = doctor  
  - `ngo` row → if role = ngo  
- Password is hashed using **bcryptjs**.

---

## 🔐 Login (POST /profile/auth/login)

Returns a JWT token:


## 🔐 Logout (POST /profile/auth/logout)

- Invalidates token by adding it to the `revokedTokens` set.

---

