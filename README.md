# TaskMatrix — AI-Powered Task Management Platform

**ProDesk IT · Sprint 16 · The AI Injection Polish**

TaskMatrix is a full-stack task management application for organizing personal work, tracking progress, and turning larger tasks into smaller actionable steps with Google Gemini AI. It includes account authentication, task CRUD operations, task status and priority management, an AI subtask suggestion flow, and a 30-day Premium subscription flow integrated with Razorpay.

## Features

### Workspace and task management
- Register and sign in with an email address and password.
- View a personal dashboard with total, active, completed, and high-priority task counts.
- Create, view, edit, and delete tasks.
- Set task descriptions, due dates, priority (`Low`, `Medium`, `High`), and status (`Todo`, `In Progress`, `Done`).
- Search tasks by title or description and filter by status.
- View selected task details and add generated subtasks.

### Gemini AI task breakdown
- Request up to five short, actionable subtasks for a selected task.
- Keep the Gemini API key on the backend; the browser calls the TaskMatrix API.
- Validate the request and constrain the generated response before returning suggestions.

### Premium subscription and payments
- Display the Premium plan in the application.
- Create a Razorpay order for the configured fixed plan amount (₹99 / 30 days in the current implementation).
- Verify the Razorpay signature and confirm order/payment details on the backend before activating Premium.
- Store subscription plan, status, expiry, and Razorpay order/payment identifiers on the user record.

### Validation and security-related controls
- Hash passwords with `bcryptjs`.
- Issue and verify JWT access tokens.
- Validate request bodies with Zod.
- Protect task, AI, and payment endpoints with authentication.
- Apply rate limits to authentication and AI endpoints.
- Use Helmet and configured CORS middleware.
- Keep credentials in environment variables rather than source code.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite 6, JavaScript, CSS |
| UI utilities | Lucide React, Sonner |
| Backend | Node.js, Express 4 |
| Database | MongoDB, Mongoose 8 |
| Authentication | JSON Web Token, bcryptjs |
| AI | Google Generative AI SDK (Gemini) |
| Validation | Zod |
| Security middleware | Helmet, CORS, express-rate-limit |
| Payments | Razorpay Node SDK and Checkout |

## Repository structure

```text
TaskMatrix-Sprint-16/
├── backend/
│   ├── src/
│   │   ├── config/          # MongoDB connection
│   │   ├── controllers/     # Auth, tasks, AI, payments
│   │   ├── middleware/      # JWT auth, validation, rate limits, errors
│   │   ├── models/          # User and Task schemas
│   │   ├── routes/          # API route definitions
│   │   ├── utils/           # AppError and async handler
│   │   ├── validators/      # Zod request schemas
│   │   ├── app.js
│   │   └── server.js
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/      # Auth, task modal, AI subtasks, subscription
│   │   ├── context/         # Authentication context
│   │   ├── services/        # API request helper
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── styles.css
│   ├── .env.example
│   └── package.json
├── .gitignore
├── README.md
└── Prompts.md
```

## Prerequisites

Install or arrange the following:

- Node.js and npm
- MongoDB local instance or MongoDB Atlas database
- Google AI Studio Gemini API key (for AI suggestions)
- Razorpay account credentials (for payment testing)

## Local setup

Open two terminals from the repository root.

### 1. Configure the backend

```powershell
cd backend
npm install
Copy-Item .env.example .env
```

Edit `backend/.env` and set your own values:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/taskmatrix_sprint16
JWT_SECRET=replace_with_a_long_random_secret_at_least_32_characters
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.0-flash
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

`JWT_SECRET` must contain at least 32 characters or the backend will stop during startup. Use a real MongoDB connection string. Payment credentials are required only when testing the Razorpay flow; Gemini credentials are required for AI suggestions.

Start the API:

```powershell
npm run dev
```

The backend defaults to `http://localhost:5000`.

### 2. Configure the frontend

In a second terminal:

```powershell
cd frontend
npm install
Copy-Item .env.example .env
```

The frontend `.env` should contain:

```env
VITE_API_URL=http://localhost:5000/api
```

Start Vite:

```powershell
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

### 3. Production frontend build

From the `frontend` directory:

```powershell
npm run build
npm run preview
```

## Environment variables

### Backend

| Variable | Purpose |
|---|---|
| `PORT` | Express server port (defaults to `5000`) |
| `NODE_ENV` | Runtime environment |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign and verify JWTs; minimum 32 characters |
| `JWT_EXPIRES_IN` | JWT lifetime (defaults to `7d`) |
| `CLIENT_URL` | Allowed frontend origin for CORS |
| `GEMINI_API_KEY` | Google Gemini API key |
| `GEMINI_MODEL` | Gemini model name; code defaults to `gemini-3.5-flash-lite` if unset |
| `RAZORPAY_KEY_ID` | Razorpay key ID |
| `RAZORPAY_KEY_SECRET` | Razorpay key secret |

### Frontend

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend API base URL, including `/api` |

Use the committed `.env.example` files as templates. Never commit real `.env` files, API keys, database credentials, JWT secrets, or payment secrets.

## API overview

All endpoints are mounted under `/api`.

| Method | Endpoint | Authentication | Purpose |
|---|---|---|---|
| POST | `/auth/register` | No | Create an account |
| POST | `/auth/login` | No | Sign in |
| GET | `/auth/me` | Bearer token | Get the current user |
| GET | `/tasks` | Bearer token | List the signed-in user's tasks |
| POST | `/tasks` | Bearer token | Create a task |
| GET | `/tasks/:id` | Bearer token | Get one owned task |
| PATCH | `/tasks/:id` | Bearer token | Update an owned task |
| DELETE | `/tasks/:id` | Bearer token | Delete an owned task |
| POST | `/ai/suggest` | Bearer token | Generate AI subtask suggestions |
| POST | `/payments/create-order` | Bearer token | Create a Razorpay order |
| POST | `/payments/verify` | Bearer token | Verify payment and activate Premium |

Protected requests use:

```http
Authorization: Bearer YOUR_JWT_TOKEN
Content-Type: application/json
```

### Example request bodies

Register:

```json
{
  "name": "Your Name",
  "email": "you@example.com",
  "password": "at-least-8-characters"
}
```

Create a task:

```json
{
  "title": "Prepare project presentation",
  "description": "Create slides and rehearse the demo",
  "status": "Todo",
  "priority": "High",
  "dueDate": null,
  "subtasks": []
}
```

Generate AI subtasks:

```json
{
  "taskTitle": "Prepare project presentation",
  "description": "Create slides and rehearse the demo",
  "count": 5
}
```

Payment verification expects the Razorpay Checkout response fields:

```json
{
  "razorpay_order_id": "order_id_from_razorpay",
  "razorpay_payment_id": "payment_id_from_razorpay",
  "razorpay_signature": "signature_from_razorpay"
}
```

## Data model overview

- **User:** name, email, password hash, subscription plan/status/expiry, Razorpay order ID, and payment ID.
- **Task:** owning user, title, description, status, priority, due date, subtasks, and timestamps.

Task queries are scoped to the authenticated user so users work with their own task records.

## Important implementation notes

- The current Premium checkout uses a fixed amount of ₹99 (9900 paise) and a 30-day subscription period in the payment controller and frontend.
- The backend verifies the Razorpay signature and fetches the order and payment before updating the user's subscription fields. Use Razorpay test credentials and test mode before any live use.
- The AI endpoint requires `GEMINI_API_KEY`. The selected Gemini model must be available to the configured Google AI project.
- Configure `CLIENT_URL`, MongoDB network access, and deployment environment variables for your hosting provider before deploying.
- The repository contains application code and example environment files; it does not include live credentials or prove that external services have been configured.

## Suggested manual verification

1. Register a new account and sign in.
2. Create a task with a title, description, priority, status, and due date.
3. Search for the task and filter the list by status.
4. Edit the task and verify the updated values.
5. Mark the task complete and confirm the dashboard counts update.
6. Delete a task and confirm it disappears.
7. Select a task and request AI subtask suggestions (requires Gemini configuration).
8. Add a suggested subtask to the task.
9. Test Premium checkout using Razorpay test credentials; verify successful and failed payment paths.
10. Try accessing protected endpoints without a token and confirm access is rejected.

## Author

**Niranjan Kumar**  
ProDesk IT — Sprint 16

---

This README describes the implementation present in this repository. External service setup, deployment, and live payment operation must be configured and tested separately.
