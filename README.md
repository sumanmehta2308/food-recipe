This is a Recipe Application Backend that provides authentication, recipe management, filtering, viewing, and review functionality. The backend is designed to support a full-featured recipe platform with Signup, Login, Recipe Listing, Filtering (Veg / Non-Veg), Recipe View, and Write Review features.

All business logic, validations, and data handling for these features are implemented on the backend.
Authentication

Signup Page
<img width="1922" height="888" alt="signup" src="https://github.com/user-attachments/assets/59ed96c3-0298-4c83-bebb-86cc87c63575" />

Register a new user using name, email, and password

Passwords are stored securely using hashing
Login Page
<img width="1922" height="888" alt="login" src="https://github.com/user-attachments/assets/daa6807d-6c1c-44a8-8026-d3ab87618026" />
Authenticate users using email and password
Authenticate users using email and password
Returns authentication token/session on successful login
Recipe Management
Add Recipe (Backend Support)
Recipe name
Description
Ingredients
Category (Vegetarian / Non‑Vegetarian)
Cooking instructions
View Recipes
Fetch all available recipes
Fetch recipe details by recipe ID
🥦 Recipe Filtering
Filter recipes based on categ
<img width="1922" height="888" alt="view food" src="https://github.com/user-attachments/assets/cb5ee2c7-4375-4576-9b09-f3bfd8924272" />
ory:
Vegetarian
Non‑Vegetarian
This filtering logic is handled at the backend level to ensure efficient querying.
Write a Review

Authenticated users ca
<img width="1922" height="888" alt="review" src="https://github.com/user-attachments/assets/e15a2785-7802-4f04-8a48-4789cdef17bb" />
n:
Write a review for a recipe
Give feedback/comments
Reviews are stored and associated with:

User
<img width="1922" height="888" alt="review" src="https://github.com/user-attachments/assets/ff4c202c-aa16-4b08-aad7-9d436f363a21" />

Recipe
Backend Functionality

RESTful API architec
<img width="1922" height="888" alt="view food" src="https://github.com/user-attachments/assets/26af5e72-193d-43c8-aa95-d21399cf9c21" />
ture
Input validation on all routes
Secure authentication handling
Structured API responses
Error handling for:
Invalid credentials

Unauthorized access

Invalid requests
Tech Stack

Backend Framework: Node.js / Express (or your backend framework)

Database: MySQL / MongoDB (as per your implementation)

Authentication: JWT / Session-based auth
Password Security: bcrypt hashing
