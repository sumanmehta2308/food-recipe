This is a Recipe Application Backend that provides authentication, recipe management, filtering, viewing, and review functionality. The backend is designed to support a full-featured recipe platform with Signup, Login, Recipe Listing, Filtering (Veg / Non-Veg), Recipe View, and Write Review features.

All business logic, validations, and data handling for these features are implemented on the backend.
Authentication

Signup Page
![alt text](signup.png)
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
![alt text](<view recipe.png>)
Filter recipes based on category:
Vegetarian
Non‑Vegetarian
This filtering logic is handled at the backend level to ensure efficient querying.
Write a Review
Authenticated users can:
Write a review for a recipe
Give feedback/comments
Reviews are stored and associated with:
![alt text](review.png)
User
Recipe
Backend Functionality
![alt text](<view food.png>)
RESTful API architecture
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