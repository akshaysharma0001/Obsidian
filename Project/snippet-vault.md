# SnippetVault

A full-stack personal developer dashboard for saving, tagging, searching, and PIN-protecting reusable code blocks, terminal commands, and environment configurations. Designed as an end-to-end active-learning build covering Node.js, Express, MongoDB (`aggregate`), JWT, `bcrypt`, Zod, React, Recoil, Custom Hooks, Tailwind CSS, and Deployment.

---

## Project File Structure

```text
snippet-vault/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js                        # MongoDB connection setup
│   │   ├── models/
│   │   │   ├── user.model.js                # User schema (email, password, vaultPin)
│   │   │   └── snippet.model.js             # Snippet schema (title, code, language, tags, userId)
│   │   ├── validators/
│   │   │   ├── auth.validator.js            # Zod schemas for signup, signin & verify-pin
│   │   │   └── snippet.validator.js         # Zod schemas for create & partial update
│   │   ├── middlewares/
│   │   │   ├── auth.middleware.js           # JWT verification -> attaches req.userId
│   │   │   ├── rateLimit.middleware.js      # In-memory Map() IP rate limiter
│   │   │   └── error.middleware.js          # Global 4-arg error handler (err, req, res, next)
│   │   ├── routes/
│   │   │   ├── auth.routes.js               # /api/v1/auth endpoints
│   │   │   └── snippet.routes.js            # /api/v1/snippets CRUD + stats + search + pagination
│   │   └── index.js                         # Express entry point, CORS, global middlewares
│   ├── .env                                 # PORT, MONGO_URI, JWT_SECRET, FRONTEND_URL
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── layout/
    │   │   │   ├── Sidebar.jsx              # Collapsible sidebar (w-64 <-> w-16) & language badges
    │   │   │   ├── Topbar.jsx               # Debounced search bar (Cmd+K / Ctrl+K) & New button
    │   │   │   └── ProtectedRoute.jsx       # Redirects to /login if JWT is missing
    │   │   ├── snippets/
    │   │   │   ├── SnippetGrid.jsx          # Responsive Bento grid container
    │   │   │   ├── SnippetCard.jsx          # Code preview, tags, copy button, favorite & blur lock
    │   │   │   └── SnippetModal.jsx         # Modal form to create/edit a snippet
    │   │   └── vault/
    │   │       └── PinModal.jsx             # 4-digit OTP-style PIN input using useRef([])
    │   ├── hooks/
    │   │   ├── useDebounce.js               # Delays search input updates (400ms)
    │   │   └── useFetch.js                  # Native fetch wrapper with AbortController cleanup
    │   ├── pages/
    │   │   ├── Login.jsx                    # Sign-in form -> stores JWT
    │   │   ├── Register.jsx                 # Sign-up form (email, password, 4-digit Vault PIN)
    │   │   └── Dashboard.jsx                # Main workspace assembling layout, state & modals
    │   ├── store/
    │   │   ├── atoms/
    │   │   │   └── snippet.atoms.js         # snippetsAtom, activeFilterAtom, isVaultUnlockedAtom
    │   │   └── selectors/
    │   │       └── snippet.selectors.js     # filteredSnippetsSelector, languageStatsSelector
    │   ├── App.jsx                          # RecoilRoot & BrowserRouter route definitions
    │   ├── index.css                        # Tailwind directives & dark-mode defaults
    │   └── main.jsx                         # React DOM root
    ├── .env                                 # VITE_API_URL
    ├── tailwind.config.js
    └── package.json
```

---

## Tech Stack & Dependencies

* **Backend (`backend/`):** `express`, `mongoose`, `jsonwebtoken`, `bcrypt`, `zod`, `cors`, `dotenv` (Dev: `nodemon`)
* **Frontend (`frontend/`):** `react`, `react-dom`, `react-router-dom`, `recoil`, `lucide-react` (Dev: `vite`, `tailwindcss`, `postcss`, `autoprefixer`)

---

## Environment Variables

**`backend/.env`**

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
FRONTEND_URL=http://localhost:5173
```

**`frontend/.env`**

```env
VITE_API_URL=http://localhost:3000/api/v1
```

---

## Backend Specifications

### 1. Database Schemas (Mongoose)

**User (`models/user.model.js`)**

* `email`: String — `required`, `unique`, `lowercase`, `trim: true`
* `password`: String — `required` (stored as `bcrypt` hash, salt rounds = 10)
* `vaultPin`: String — `required` (validated as 4 digits before hashing, stored as `bcrypt` hash so the PIN is never exposed in DB)
* *Schema Options:* `{ timestamps: true }`

**Snippet (`models/snippet.model.js`)**

* `userId`: `mongoose.Schema.Types.ObjectId` — `required`, `ref: 'User'`
* `title`: String — `required`, `trim: true`
* `code`: String — `required`
* `language`: String — `required`, `enum: ['javascript', 'typescript', 'bash', 'json', 'css', 'html']`
* `tags`: `[String]` — `default: []`
* `isFavorite`: Boolean — `default: false`
* `isSecret`: Boolean — `default: false`
* *Schema Options:* `{ timestamps: true }`

### 2. Input Validation (Zod)

* **`signupSchema`**: `email` (valid email), `password` (min 8 chars; optionally enforce 1 uppercase + 1 number via regex), `vaultPin` (exact 4 numeric digits via `/^\d{4}$/`).
* **`signinSchema`**: `email` (valid email), `password` (min 1 char).
* **`verifyPinSchema`**: `pin` (exact 4 numeric digits via `/^\d{4}$/`).
* **`createSnippetSchema`**: `title` (min 1 char), `code` (min 1 char), `language` (enum matching Mongoose), `tags` (array of strings, optional), `isFavorite` (boolean, optional), `isSecret` (boolean, optional).
* **`updateSnippetSchema`**: Same fields as `createSnippetSchema`, with **every field `.optional()`** so partial `PATCH` updates (e.g., toggling `isFavorite`) pass validation.

### 3. Middlewares

* **`auth.middleware.js`**:
  * Reads `req.headers.authorization` in `Bearer <token>` format.
  * Missing header/token → return `401 Unauthorized`.
  * Verifies token using `jwt.verify()` inside `try/catch`. Invalid/expired → return `403 Forbidden`.
  * Attaches decoded `userId` to `req.userId` and calls `next()`.
* **`rateLimit.middleware.js`**:
  * Uses a global `Map()` keyed by `req.ip` storing `{ count, startTime }`.
  * Window: 60 seconds. Max requests: 30.
  * If exceeded → return `429 Too Many Requests`. If window expired → reset count and timestamp.
* **`error.middleware.js`**:
  * 4-argument Express middleware `(err, req, res, next)` registered after all routes to catch forwarded errors and return `{ message }` with the proper HTTP status code.

### 4. API Contract (`/api/v1`)

| Method | Endpoint | Auth | Behavior & Edge Cases |
| --- | --- | --- | --- |
| `POST` | `/auth/signup` | Public | Validate with Zod → hash `password` & `vaultPin` with `bcrypt` → save user → return `201` (never return hashes). |
| `POST` | `/auth/signin` | Public | Validate with Zod → find user → `bcrypt.compare()` → sign JWT `{ userId: user._id }` → return `200` with `{ token, user: { email } }`. |
| `POST` | `/auth/verify-pin` | Bearer | Validate 4-digit `pin` → `bcrypt.compare(pin, user.vaultPin)` → return `200` `{ unlocked: true }` or `401`. |
| `GET` | `/snippets` | Bearer | Base filter: `{ userId: req.userId }`. Optional `?search=` uses `$regex` with `$options: 'i'` on `title`. Optional `?language=` exact match. Pagination: `skip = (page - 1) * limit` (defaults: `page=1`, `limit=10`). Return `{ snippets, totalPages, currentPage }` using `countDocuments()`. |
| `GET` | `/snippets/stats` | Bearer | Uses MongoDB **`Snippet.aggregate()`** (`$match` `{ userId }` → `$group` by `$language` with `$sum: 1`) so sidebar counts stay accurate even with pagination. |
| `POST` | `/snippets` | Bearer | Validate with Zod → save with `userId: req.userId` → return `201`. |
| `PATCH` | `/snippets/:id` | Bearer | Validate with `updateSnippetSchema` → `findOneAndUpdate({ _id: req.params.id, userId: req.userId }, ..., { new: true })`. Enforces ownership. |
| `DELETE` | `/snippets/:id` | Bearer | `findOneAndDelete({ _id: req.params.id, userId: req.userId })`. Enforces ownership. |

---

## Frontend Specifications

### 1. Routing & Auth Guard

* **`App.jsx`**: Wrap app in `<RecoilRoot>` and `<BrowserRouter>`. Define `/login`, `/register`, and `/dashboard` (wrapped in `<ProtectedRoute>`).
* **`ProtectedRoute.jsx`**: Checks `localStorage.getItem('token')`. Renders `children` if present; otherwise redirects via `<Navigate to="/login" />`.
* **`Login.jsx` & `Register.jsx`**: Local `useState` for form fields and error messages. On success, save `token` to `localStorage` and `useNavigate('/dashboard')`.

### 2. Recoil State Management

* **Atoms (`store/atoms/snippet.atoms.js`)**:
  * `snippetsAtom`: Array of fetched snippets (`default: []`).
  * `activeFilterAtom`: `{ language: 'all', showFavoritesOnly: false }`.
  * `isVaultUnlockedAtom`: Boolean (`default: false`).
* **Selectors (`store/selectors/snippet.selectors.js`)**:
  * `filteredSnippetsSelector`: Derives visible snippets from `snippetsAtom` and `activeFilterAtom` without extra API calls.
  * `languageStatsSelector`: Uses `.reduce()` on `snippetsAtom` to compute counts per language (e.g., `{ javascript: 5, bash: 2 }`) for sidebar badges.

### 3. Custom Hooks

* **`useDebounce(value, delay)`**: Returns debounced value after `delay` ms (400ms) using `setTimeout` + `clearTimeout` cleanup in `useEffect`.
* **`useFetch(url, options)`**: Returns `{ data, loading, error, refetch }`. Uses native `fetch()` inside `useEffect` with an `AbortController` so rapid filter/search changes cancel stale in-flight requests.

### 4. UI Primitives & DOM Behavior

* **Collapsible `Sidebar.jsx`**: Toggles between `w-64` and `w-16` (`transition-all duration-300`). Displays navigation ("All Snippets", "Favourites", "Locked Vault") and dynamic language counts.
* **`Topbar.jsx` & Global Shortcut**: Search input wired to `useDebounce`. Attach a global `keydown` listener in `useEffect` so `Cmd+K` / `Ctrl+K` focuses the search input from anywhere on the page.
* **`SnippetGrid.jsx` & `SnippetCard.jsx`**: Responsive grid (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`). Each card displays title, language badge, tags, monospace code preview, favorite star toggle (`PATCH`), and one-click clipboard copy (switches icon to green checkmark for 2 seconds).
* **Secret Vault & `PinModal.jsx`**: Cards with `isSecret: true` blur their code while `isVaultUnlockedAtom` is `false`. Clicking "Unlock" opens `PinModal`, which uses a `useRef([])` array across 4 single-digit inputs—auto-advancing focus on digit entry, stepping backward on Backspace, and verifying via `POST /auth/verify-pin`.

---

## Step-by-Step Build Roadmap (Build Order)

### Phase 1: Backend Foundation & Security

* [ ] Initialize `backend/` with Express, `dotenv`, `cors`, and MongoDB connection (`config/db.js`).
* [ ] Create `User` and `Snippet` Mongoose models.
* [ ] Write Zod schemas in `validators/`.
* [ ] Build `/signup`, `/signin`, and `/verify-pin` routes with `bcrypt` and `jsonwebtoken`.
* [ ] Build `auth.middleware.js`, `rateLimit.middleware.js`, and `error.middleware.js`.
* [ ] Build Snippet CRUD routes + `/snippets/stats` (`aggregate`) with `$regex` search, language filtering, and pagination.
* [ ] Test all 8 routes and error codes (`400`, `401`, `403`, `429`, `500`) in Postman.

### Phase 2: Frontend Routing & Auth Loop

* [ ] Scaffold `frontend/` with Vite + React, install `react-router-dom`, `recoil`, `tailwindcss`, `lucide-react`.
* [ ] Build `Login.jsx`, `Register.jsx`, and `ProtectedRoute.jsx`.
* [ ] Wire `App.jsx` and build a minimal `Dashboard.jsx` skeleton with a working Logout button.
* [ ] Verify full auth loop in browser (register → dashboard → logout → blocked from `/dashboard`).

### Phase 3: State & Networking

* [ ] Create Recoil atoms and derived selectors in `store/`.
* [ ] Build `useDebounce.js` and `useFetch.js` (with `AbortController`).
* [ ] Connect `Dashboard.jsx` to fetch real snippets into `snippetsAtom`.

### Phase 4: UI & DOM Polish

* [ ] Build collapsible `Sidebar.jsx`, `Topbar.jsx` (with `Cmd+K` shortcut), `SnippetGrid.jsx`, `SnippetCard.jsx`, and `SnippetModal.jsx`.
* [ ] Build `PinModal.jsx` with 4-box `useRef([])` auto-focusing inputs and wire it to `isVaultUnlockedAtom`.
* [ ] Test full end-to-end flow: create, search, filter, favorite, copy, lock/unlock, edit, and delete.

### Phase 5: Deployment & College Syllabus Stretch Goals

* [ ] Deploy `backend/` on **Render** and `frontend/` on **Vercel** with production `FRONTEND_URL` & `VITE_API_URL` env vars.
* [ ] *(Optional)* Switch JWT storage from `localStorage` to **`httpOnly` cookies** (`cookie-parser` + `credentials: true`) to revise Sessions & Cookies.
* [ ] *(Optional)* Add a `.json` snippet bulk-import endpoint using **`multer`** (`multipart/form-data`).

---

## Next Upgrade Path (Week 14–15)

* Migrate the entire project from `.js` / `.jsx` to **TypeScript** (`.ts` / `.tsx`) with strict interfaces for API payloads, Mongoose documents, and Recoil state.
