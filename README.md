This is a Recipe Application Backend that provides authentication, recipe management, filtering, viewing, and review functionality. The backend is designed to support a full-featured recipe platform with Signup, Login, Recipe Listing, Filtering (Veg / Non-Veg), Recipe View, and Write Review features.

All business logic, validations, and data handling for these features are implemented on the backend.
Authentication

Signup Page

Register a new user using name, email, and password

Passwords are stored securely using hashing
Login Page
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
Filter recipes based on category:
Vegetarian
Non‑Vegetarian
This filtering logic is handled at the backend level to ensure efficient querying.
Write a Review
Authenticated users can:
Write a review for a recipe
Give feedback/comments
Reviews are stored and associated with:
User
Recipe
Backend Functionality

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