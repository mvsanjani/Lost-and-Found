# EasyFind Project Documentation

## Overview
EasyFind is a campus lost-and-found system with two React frontends and one primary backend, plus a shared auth server.

- `fe9-easyfind-child` - user-facing frontend for students to search found items, report found items, and track lost-item reports.
- `fe9-easyfind-admin` - admin frontend for verifying found items, approving status, editing items, and handing over items.
- `be9-easyfind` - main backend service for EasyFind, handling item data, uploads, auth proxy, and email notifications.
- `auth-server` - centralized Google auth server that issues cookies and verifies login state.

## Tech Stack

### Frontend
- React + Vite
- React Router DOM
- Tailwind CSS
- Axios for HTTP requests
- `@react-oauth/google` for Google login in admin
- `string-similarity` for fuzzy search ranking
- `js-cookie` in child app ecosystem

### Backend
- Node.js + Express
- MongoDB + Mongoose
- Cloudinary image upload via `multer-storage-cloudinary`
- `multer` file uploads
- `jsonwebtoken` for JWT session tokens
- `cookie-parser` for cookie auth
- `cors` for cross-origin requests
- `nodemailer` for email notifications
- `node-cron` scheduler for periodic email processing

### Auth Server
- Node.js + Express
- `google-auth-library` for Google ID token verification
- JWT cookie issuance
- Cookie-based SSO across localhost apps

## Directory structure

- `frontend/fe9-easyfind-child/`
- `frontend/fe9-easyfind-admin/`
- `backend/be9-easyfind/`
- `backend/auth-server/`

## Core user flows

### Child app flow
1. User opens the child app.
2. App calls `auth-server` at `GET /check-auth` to verify login via cookie.
3. If logged in, the user can:
   - search found items from `GET /api/items/found`
   - report a found item via `POST /api/items/found`
   - submit a lost item report via `POST /api/items/lost`
   - view reported items and delete reported items
4. Reporting a found item uploads an image and item details.
5. Lost-item reports are stored separately and used later for matching.

### Admin app flow
1. Admin opens the admin app.
2. Admin logs in via Google using `@react-oauth/google`.
3. The app validates the admin email against `VITE_ADMIN_EMAILS`.
4. If allowed, it sends the Google ID token to `POST /auth/admin/login` on the backend.
5. The backend proxies to `auth-server` and relays cookie headers.
6. Admin can then:
   - view all found items (`GET /api/items/admin/found`)
   - verify/admin-upload found items (`POST /api/items/admin/upload`)
   - update item status (`PATCH /api/items/admin/updatestatus`)
   - hand over items to students (`PUT /api/items/admin/:id/handover`)
   - edit and delete items

## Auth flow details

### Child auth
- Frontend child uses `VITE_AUTH_BASE_URL` to contact auth-server.
- `AuthContext.jsx` calls `GET /check-auth` with `credentials: include`.
- The auth server checks the `userToken` cookie and replies with user info.
- Backend routes use `backend/be9-easyfind/middlewares/user-auth.js` to verify the cookie.

### Admin auth
- Admin login uses Google ID token and email allowlist.
- Backend `routes/auth.route.js` forwards the token to `auth-server`.
- The auth server responds with user data and sets cookies.
- Admin routes are protected by `backend/be9-easyfind/middlewares/admin-auth.js` and the same cookie-based auth.

## Email and matching logic

### When an email is sent
An email is queued whenever a found item becomes verified.

Triggers:
- `POST /api/items/admin/upload` creates a verified item and calls `dispatchEmailJob('matchLostItem', { itemId })`.
- `PATCH /api/items/admin/updatestatus` with `status === 'verified'` also queues the same match job.

### Matching algorithm
Implemented in `backend/be9-easyfind/utils/emailDispatcher.js`.

1. Load the verified found item by ID.
2. Load all lost item reports from the `LostItem` collection.
3. Build a search string from the lost report fields:
   - `lostItem.itemName`
   - `lostItem.category`
   - (other fields are present but currently commented out)
4. Compare the found item description against that string using `stringSimilarity.compareTwoStrings()`.
5. If similarity exceeds `0.1`, the lost report is considered a match.
6. Send email to `lostItem.email`.

### Email sending
- Email templates are in `backend/be9-easyfind/utils/emailTemplates.js`.
- Actual sending is done by `backend/be9-easyfind/utils/notifications.js` using Gmail SMTP.
- Emails use HTML content and include:
  - found item name
  - category
  - item code
  - item image URL
  - a link back to the EasyFind dashboard

### Email queue processing
- `backend/be9-easyfind/utils/emailScheduler.js` runs `processPendingNotifications()` on startup.
- It then runs every 2 hours using cron.
- Each notification is retried up to 3 times on failure.

## Key backend files

- `backend/be9-easyfind/server.js` - main backend server and CORS config
- `backend/be9-easyfind/routes/user.route.js` - child-facing APIs
- `backend/be9-easyfind/routes/admin.route.js` - admin APIs
- `backend/be9-easyfind/routes/auth.route.js` - auth proxy and admin auth endpoints
- `backend/be9-easyfind/config/cloudinary.js` - Cloudinary upload config
- `backend/be9-easyfind/middlewares/user-auth.js` - child auth middleware
- `backend/be9-easyfind/middlewares/admin-auth.js` - admin auth middleware
- `backend/be9-easyfind/utils/emailDispatcher.js` - match + queue logic
- `backend/be9-easyfind/utils/emailTemplates.js` - email body templates
- `backend/be9-easyfind/utils/notifications.js` - email sender
- `backend/be9-easyfind/utils/emailScheduler.js` - periodic email worker

## Environment variables

### `frontend/fe9-easyfind-child/.env`
```env
VITE_AUTH_BASE_URL=http://localhost:2999
VITE_EASYFIND_BACKEND_URL=http://localhost:5000
```

### `frontend/fe9-easyfind-admin/.env`
```env
VITE_AUTH_BASE_URL=http://localhost:2999
VITE_EASYFIND_BACKEND_URL=http://localhost:5000
VITE_ADMIN_EMAILS=25075a0523@vnrvjiet.in
```

### `backend/be9-easyfind/.env`
```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/easyfind
JWT_SECRET=easyfind123
AUTH_JWT_SECRET=easyfind-secret
AUTH_SERVER_URL=http://localhost:2999
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
EMAIL_USER=...
EMAIL_PASS=...
FRONTEND_URL=http://localhost:3109
BACKEND_URL=http://localhost:5000
ADMIN_EMAILS=25075a0523@vnrvjiet.in
```

### `backend/auth-server/.env`
```env
PORT=2999
JWT_SECRET=easyfind-secret
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
```

## Ports used

- `backend/be9-easyfind` → `http://localhost:5000`
- `backend/auth-server` → `http://localhost:2999`
- `frontend/fe9-easyfind-child` → `http://localhost:3109`
- `frontend/fe9-easyfind-admin` → `http://localhost:3110`

## Run commands

### Backend
```bash
cd "vj-servers/backend/be9-easyfind"
npm install
npm run dev
```

### Auth server
```bash
cd "vj-servers/backend/auth-server"
npm install
node server.js
```

### Child frontend
```bash
cd "vj-servers/frontend/fe9-easyfind-child"
npm install
npm run dev
```

### Admin frontend
```bash
cd "vj-servers/frontend/fe9-easyfind-admin"
npm install
npm run dev
```

## Manual email test scenario

1. Create a lost item report using `POST /api/items/lost`.
2. Create or verify a found item in admin:
   - `POST /api/items/admin/upload` (auto-verified)
   - or `PATCH /api/items/admin/updatestatus` with `status: "verified"`
3. The backend queues a `matchLostItem` email job.
4. The scheduler processes it and sends email to the lost item reporter if the match threshold is met.

## Notes
- The matching uses fuzzy similarity on the found item description compared to lost item name+category.
- Admin emails are sent only to lost-item reporters, not to the admin uploader.
- Cookie auth is required for both child and admin backend requests.
- The auth server uses `userToken` cookies with `SameSite=None` and credentials enabled.
