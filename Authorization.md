# Authorization

Authorization checks what each user is allowed to do.

---

## 🧰 Middleware Used

### 1️⃣ **auth**
- Verifies JWT token
- Attaches `req.user` (id, role, email)

### 2️⃣ **allowRoles("admin", "ngo")**
Example:

```js
router.post("/cases", auth, allowRoles("admin", "ngo"), createCase);