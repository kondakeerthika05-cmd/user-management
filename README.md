# user-management
Project Folder Structure (Clean Architecture)
user-management-supabase/
│── src/
│   ├── config/
│   │   └── supabaseClient.js
│   ├── controllers/
│   │   └── userController.js
│   ├── routes/
│   │   └── userRoutes.js
│   ├── services/
│   │   └── userService.js
│   ├── validations/
│   │   └── userValidation.js
│   ├── middleware/
│   │   └── errorHandler.js
│   └── server.js
│── .env
│── package.json
│── README.md

1) ✅ Create Supabase Table (SQL)

Run this in Supabase SQL Editor:

create extension if not exists "uuid-ossp";

create table if not exists users (
  id uuid primary key default uuid_generate_v4(),
  name text not null,
  email text not null unique,
  password text not null,
  age int check (age is null or age >= 18),
  role text default 'user',
  created_at timestamp default now()
);

2) ✅ Initialize Node Project
mkdir user-management-supabase
cd user-management-supabase
npm init -y
npm install express dotenv @supabase/supabase-js bcrypt
npm install nodemon --save-dev

package.json scripts
"scripts": {
  "start": "node src/server.js",
  "dev": "nodemon src/server.js"
}

3) ✅ .env File

Create .env:

PORT=5000
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_anon_key

4) ✅ Supabase Client Setup

📌 src/config/supabaseClient.js

const { createClient } = require("@supabase/supabase-js");
require("dotenv").config();

const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_KEY
);

module.exports = supabase;

5) ✅ Validation Middleware

📌 src/validations/userValidation.js

const validateCreateUser = (req, res, next) => {
  const { name, email, password, age } = req.body;

  if (!name || name.trim() === "")
    return res.status(400).json({ error: "Name must not be empty" });

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!email || !emailRegex.test(email))
    return res.status(400).json({ error: "Email must be valid" });

  if (!password || password.length < 8)
    return res.status(400).json({ error: "Password must be at least 8 characters" });

  if (age !== undefined) {
    if (typeof age !== "number" || age < 18)
      return res.status(400).json({ error: "Age must be a number and >= 18" });
  }

  next();
};

const validateUpdateUser = (req, res, next) => {
  const { name, email, password, age } = req.body;

  if (name !== undefined && name.trim() === "")
    return res.status(400).json({ error: "Name must not be empty" });

  if (email !== undefined) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email))
      return res.status(400).json({ error: "Email must be valid" });
  }

  if (password !== undefined && password.length < 8)
    return res.status(400).json({ error: "Password must be at least 8 characters" });

  if (age !== undefined) {
    if (typeof age !== "number" || age < 18)
      return res.status(400).json({ error: "Age must be a number and >= 18" });
  }

  next();
};

module.exports = { validateCreateUser, validateUpdateUser };

6) ✅ Service Layer (DB Logic)

📌 src/services/userService.js

const supabase = require("../config/supabaseClient");

const getAllUsers = async () => {
  return await supabase
    .from("users")
    .select("id,name,email,age,role,created_at")
    .order("created_at", { ascending: false });
};

const getUserById = async (id) => {
  return await supabase
    .from("users")
    .select("id,name,email,age,role,created_at")
    .eq("id", id)
    .single();
};

const getUserByEmail = async (email) => {
  return await supabase.from("users").select("*").eq("email", email).single();
};

const createUser = async (userData) => {
  return await supabase.from("users").insert([userData]).select();
};

const updateUser = async (id, updates) => {
  return await supabase
    .from("users")
    .update(updates)
    .eq("id", id)
    .select();
};

const deleteUser = async (id) => {
  return await supabase.from("users").delete().eq("id", id).select();
};

module.exports = {
  getAllUsers,
  getUserById,
  getUserByEmail,
  createUser,
  updateUser,
  deleteUser,
};

7) ✅ Controller Layer

📌 src/controllers/userController.js

const bcrypt = require("bcrypt");
const userService = require("../services/userService");

const createUser = async (req, res) => {
  try {
    const { name, email, password, age, role } = req.body;

    // prevent duplicate email
    const existing = await userService.getUserByEmail(email);
    if (!existing.error && existing.data)
      return res.status(409).json({ error: "Email already registered" });

    const hashedPassword = await bcrypt.hash(password, 10);

    const { data, error } = await userService.createUser({
      name,
      email,
      password: hashedPassword,
      age,
      role: role || "user",
    });

    if (error) return res.status(500).json({ error: error.message });

    res.status(201).json({
      message: "User created successfully",
      user: data[0],
    });
  } catch (err) {
    res.status(500).json({ error: "Server Error" });
  }
};

const getUsers = async (req, res) => {
  const { data, error } = await userService.getAllUsers();
  if (error) return res.status(500).json({ error: error.message });
  res.json(data);
};

const getUser = async (req, res) => {
  const { id } = req.params;

  const { data, error } = await userService.getUserById(id);

  if (error) return res.status(404).json({ error: "User not found / Invalid ID" });

  res.json(data);
};

const updateUser = async (req, res) => {
  try {
    const { id } = req.params;
    let updates = { ...req.body };

    if (updates.password) {
      updates.password = await bcrypt.hash(updates.password, 10);
    }

    // if updating email => check duplicate
    if (updates.email) {
      const existing = await userService.getUserByEmail(updates.email);
      if (!existing.error && existing.data && existing.data.id !== id)
        return res.status(409).json({ error: "Email already registered" });
    }

    const { data, error } = await userService.updateUser(id, updates);

    if (error) return res.status(404).json({ error: "User not found / Invalid ID" });

    res.json({ message: "User updated", user: data[0] });
  } catch (err) {
    res.status(500).json({ error: "Server Error" });
  }
};

const deleteUser = async (req, res) => {
  const { id } = req.params;

  const { data, error } = await userService.deleteUser(id);

  if (error) return res.status(404).json({ error: "User not found / Invalid ID" });

  res.json({ message: "User deleted successfully", user: data[0] });
};

module.exports = { createUser, getUsers, getUser, updateUser, deleteUser };

8) ✅ Routes

📌 src/routes/userRoutes.js

const express = require("express");
const router = express.Router();

const userController = require("../controllers/userController");
const { validateCreateUser, validateUpdateUser } = require("../validations/userValidation");

router.post("/", validateCreateUser, userController.createUser);
router.get("/", userController.getUsers);
router.get("/:id", userController.getUser);
router.put("/:id", validateUpdateUser, userController.updateUser);
router.delete("/:id", userController.deleteUser);

module.exports = router;

9) ✅ Server Setup

📌 src/server.js

const express = require("express");
require("dotenv").config();

const userRoutes = require("./routes/userRoutes");

const app = express();
app.use(express.json());

app.use("/api/users", userRoutes);

app.get("/", (req, res) => {
  res.json({ message: "User Management API running" });
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));

✅ API Endpoints Summary (for Postman)
Method	Endpoint	Description
POST	/api/users	Create user
GET	/api/users	Get all users
GET	/api/users/:id	Get user by ID
PUT	/api/users/:id	Update user
DELETE	/api/users/:id	Delete user
✅ Example JSON Body (Create User)
{
  "name": "Keerthika",
  "email": "keerthika@gmail.com",
  "password": "keerthi123",
  "age": 21,
  "role": "user"
}
