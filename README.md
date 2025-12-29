# React + Django Auth App ( Under construction currently wiht some bugs )

A simple full-stack project that shows how to:

- Register users
- Log in with JWT authentication
- Access protected API routes
- Manage users in the Django Admin dashboard

Built with **Django REST Framework** on the backend and **React with Typescript** on the frontend.

## Tech Stack

**Frontend:** React with Typescript
**Backend:** Django + Django REST Framework
**Auth:** JWT (djangorestframework-simplejwt)
**Database:** SQLite (development) / PostgreSQL (I would use postgresql if it would be publicly deployed)

## Features

- User registration and login
- Password hashing
- JWT tokens for authentication
- Protected API routes
- Built-in admin dashboard (to manage users and such)
- Easy to extend - roles, email verification, password reset, etc. (which i might do in the future)

---

## Project structure

Auth-project/
backend/ # Django backend
├── accounts/ # Authentication logic (register, profile)
└── backend/ # Django settings and URLs
frontend/
├── public/ # Public assets
└── src/ # Source code
├── components/ # Reusable UI components
├── pages/ # Route-level pages
├── services/ # API calls (auth, users, etc.)
├── App.tsx # App root
└── index.tsx # Entry point
