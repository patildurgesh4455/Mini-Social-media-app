# MiniSocial — Mini Social Post Application

A simple, clean, beginner-friendly **MERN Stack** social post app built for the **3W Full Stack Internship Assignment (Task 1)**.

Users can sign up, log in, create posts (text, image, or both), browse the public feed, like/unlike posts, comment on posts, and see the usernames of everyone who liked or commented.

## Tech Stack
- **Frontend:** React.js (Vite) + **Material UI (MUI)** (no TailwindCSS, no plain CSS file)
- **Backend:** Node.js + Express.js
- **Database:** MongoDB (Mongoose) — **only 2 collections**: `users` and `posts`
- **Auth:** `bcryptjs` password hashing + JWT tokens

---

## Folder Structure

```text
mini-social-app/
├── backend/
│   ├── server.js            # Starts Express server and connects to MongoDB
│   ├── .env.example         # Environment variable template
│   ├── middleware/
│   │   └── auth.js          # Checks the JWT token on protected routes
│   ├── models/
│   │   ├── User.js          # Collection 1: users
│   │   └── Post.js          # Collection 2: posts (likes & comments embedded inside)
│   └── routes/
│       ├── auth.js          # /api/auth/signup, /login, /me
│       └── posts.js         # /api/posts (GET paginated, POST, like, comment, DELETE)
└── frontend/
    ├── index.html
    ├── vite.config.js       # Proxies /api to localhost:5000 in dev
    ├── .env.example         # Production API URL template
    └── src/
        ├── main.jsx         # React entry point with MUI ThemeProvider & CssBaseline
        ├── theme.js         # Material UI theme (colors, rounded cards, buttons)
        ├── App.jsx          # Main layout, user state, feed & pagination
        ├── api.js           # All fetch() API calls in one file
        ├── utils.js         # Avatar colors, initials, time ago, image resize
        └── components/
            ├── Navbar.jsx       # Top bar + mobile bottom navigation
            ├── AuthForm.jsx     # Log in / Sign up modal
            ├── CreatePost.jsx   # Text, image upload, or image URL composer
            └── PostCard.jsx     # Post card with instant likes & comments
```

## Database Design (Only 2 Collections)

1. **`users`**
   - `username` (unique)
   - `email` (unique)
   - `password` (bcrypt hash)
   - `createdAt`, `updatedAt`

2. **`posts`**
   - `user` (User ObjectId)
   - `username`
   - `text` (optional if image is provided)
   - `image` (optional if text is provided — URL or compressed base64 data URL)
   - `likes`: `[{ user, username }]`
   - `comments`: `[{ user, username, text, createdAt }]`
   - `createdAt`, `updatedAt`

Because `likes` and `comments` are embedded arrays inside each `post` document, there are **only two MongoDB collections**.

---

## Run Locally

### 1. Start the Backend
```bash
cd backend
cp .env.example .env
# Edit .env and set MONGO_URI (local MongoDB or MongoDB Atlas) and JWT_SECRET
npm install
npm run dev
```
The API will run at `http://localhost:5000`.

### 2. Start the Frontend
Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in your browser.

---

## API Endpoints

| Method | Endpoint | Auth Required | Description |
|--------|----------|---------------|-------------|
| `POST` | `/api/auth/signup` | No | Create a new user account |
| `POST` | `/api/auth/login` | No | Log in and receive a JWT token |
| `GET` | `/api/auth/me` | Yes | Get currently logged-in user |
| `GET` | `/api/posts?page=1&limit=6&filter=all` | No | Fetch public feed (`all`, `images`, or `mine`) |
| `POST` | `/api/posts` | Yes | Create a post (text, image, or both) |
| `POST` | `/api/posts/:id/like` | Yes | Toggle like / unlike on a post |
| `POST` | `/api/posts/:id/comment` | Yes | Add a comment to a post |
| `DELETE` | `/api/posts/:id` | Yes (owner) | Delete your own post |

---

## Deployment Guide

1. **Database (MongoDB Atlas):**
   - Create a free cluster on MongoDB Atlas and copy the connection string (`MONGO_URI`).
   - Allow network access (`0.0.0.0/0` for Render).

2. **Backend (Render):**
   - Create a new **Web Service** pointing to your GitHub repo.
   - Set **Root Directory** to `backend`.
   - Build command: `npm install`
   - Start command: `npm start`
   - Environment variables:
     - `MONGO_URI` = your Atlas connection string
     - `JWT_SECRET` = a long random string
     - `CLIENT_URL` = your deployed Vercel/Netlify URL (you can add it after deploying frontend)

3. **Frontend (Vercel or Netlify):**
   - Import the same GitHub repo.
   - Set **Root Directory** to `frontend`.
   - Build command: `npm run build`
   - Output directory: `dist`
   - Environment variable:
     - `VITE_API_URL` = your deployed Render URL (e.g. `https://mini-social-backend.onrender.com`)
