# TaskMatrix — Sprint 16 Prompt Documentation

**Project:** TaskMatrix — AI-Powered Task Management Platform  
**Sprint:** ProDesk IT Sprint 16 — The AI Injection Polish  
**Project author / documentation owner:** Niranjan Kumar

This file provides reusable prompts for understanding, developing, testing, documenting, and reviewing the TaskMatrix codebase. These are prompt templates for future work; they are not a claim to reproduce the complete historical conversation or every prompt used during development.

## 1. Project context prompt

```text
I am working on TaskMatrix, a full-stack task management application.
The frontend is built with React and Vite. The backend uses Node.js and
Express, MongoDB with Mongoose, JWT authentication, Zod validation,
Google Gemini for AI-generated task subtasks, and Razorpay for a
30-day Premium subscription.

The repository has separate backend and frontend folders. Before
changing code, inspect the existing implementation and preserve its
architecture, API contracts, and working features. Give beginner-friendly
instructions with exact file paths and Windows PowerShell commands.
```

## 2. Repository analysis prompt

```text
Inspect the complete TaskMatrix repository.

Review:
- backend package scripts and dependencies
- Express app setup and server startup
- MongoDB connection and Mongoose models
- authentication, task, AI, and payment routes
- controllers, middleware, validation schemas, and error handling
- React pages/components, auth context, API service, and styles
- environment example files and .gitignore

Summarize the current architecture, feature flow, environment variables,
API endpoints, and any gaps you find. Do not assume a feature works
merely because a component or route exists. Distinguish implemented
code from configuration or live-service testing.
```

## 3. Gemini AI task breakdown prompt

```text
Review the TaskMatrix AI subtask generation feature.

The frontend sends taskTitle, description, and count to POST /api/ai/suggest.
The backend uses the Google Generative AI SDK and GEMINI_API_KEY, requests
JSON output, and returns a subtasks array.

Improve reliability while preserving the existing response contract:
- keep the API key on the server
- validate and bound the request
- request concise, actionable steps
- validate and sanitize model output
- handle missing credentials, malformed JSON, API failures, and rate limits
- return safe user-facing errors without exposing secrets
- explain exact changed files and test steps
```

## 4. Task CRUD and ownership prompt

```text
Review TaskMatrix task management.

Tasks support title, description, status (Todo, In Progress, Done),
priority (Low, Medium, High), dueDate, and subtasks. The API is mounted
under /api/tasks and requires JWT authentication.

Check create, list, read, update, and delete behavior. Ensure every query
is scoped to the authenticated user, validate task IDs and request bodies,
preserve existing data during partial updates, and return consistent
errors. Provide API examples and manual tests for each operation.
```

## 5. Authentication review prompt

```text
Review TaskMatrix registration, login, and current-user authentication.

Check password hashing, duplicate email handling, login error behavior,
JWT creation and expiry, bearer-token parsing, user lookup, protected
routes, and rate limiting. Ensure passwords and secrets are never returned
to the frontend or written to logs. Identify concrete issues and provide
the smallest safe code changes with test cases.
```

## 6. Razorpay subscription review prompt

```text
Review the TaskMatrix Premium subscription flow.

The current implementation creates a Razorpay order for ₹99 (9900 paise),
uses Razorpay Checkout in the frontend, verifies the HMAC signature on
the backend, fetches the order and payment, and grants 30 days of Premium
access after successful verification.

Check:
- order ownership and amount/currency checks
- signature verification and captured-payment checks
- duplicate verification behavior
- subscription expiry extension
- payment failure and modal-dismissal behavior
- test-mode configuration and secret handling

Do not claim live payments are operational without valid credentials and
end-to-end testing. Keep all secret keys on the backend.
```

## 7. Frontend UI/UX improvement prompt

```text
Improve the TaskMatrix React dashboard without removing existing features.

Preserve authentication, task search/filtering, task statistics,
create/edit/delete flows, task details, AI subtask suggestions, and the
Premium subscription modal.

Focus on responsive desktop/mobile layouts, accessible labels,
keyboard interactions, readable typography, consistent spacing,
loading/empty/error states, and clear success feedback. Avoid unnecessary
dependencies. List changed files and explain how to verify the UI.
```

## 8. API documentation prompt

```text
Generate API documentation from the actual TaskMatrix Express route,
controller, middleware, and Zod schema files.

Document each method, path, authentication requirement, request body,
success response shape, and likely validation/authentication errors.
Do not invent endpoints or fields. Include example Bearer-token headers
and sample JSON payloads. Note any behavior that depends on external
MongoDB, Gemini, or Razorpay configuration.
```

## 9. Security review prompt

```text
Perform a practical security review of TaskMatrix.

Inspect:
- JWT secret strength and token verification
- bcrypt password hashing
- Zod validation and strict request schemas
- task ownership checks
- Helmet, CORS, and rate limit configuration
- MongoDB query and ObjectId handling
- Gemini and Razorpay secret storage
- payment signature and amount verification
- error responses and logging
- .gitignore and accidentally committed environment files

Report findings by severity with file paths and recommended fixes.
Do not label the app fully secure based only on the presence of middleware.
```

## 10. Debugging prompt

```text
Help me debug this TaskMatrix issue.

Error:
[PASTE THE COMPLETE ERROR]

What I expected:
[DESCRIBE EXPECTED RESULT]

What happened:
[DESCRIBE ACTUAL RESULT]

Relevant file or endpoint:
[PASTE PATH OR API URL]

First identify the likely root cause from the supplied code and logs.
Then provide the smallest safe fix, exact file path, complete replacement
code if needed, and Windows PowerShell commands to run and verify it.
Do not guess missing environment values or ask me to share secrets.
```

## 11. Manual test plan prompt

```text
Create a manual test checklist for TaskMatrix Sprint 16.

Cover account registration/login, protected routes, task create/read/update/
delete, task ownership isolation, search and status filters, dashboard
counts, AI subtask generation, AI configuration failure, Premium order
creation, Razorpay signature verification, payment failure, and expiry
handling.

For each test include preconditions, steps, expected result, and whether
it requires MongoDB, Gemini, or Razorpay test credentials. Do not mark
tests as passed unless test evidence is provided.
```

## 12. Deployment preparation prompt

```text
Prepare TaskMatrix for deployment without exposing secrets.

Inspect the frontend and backend configuration. Provide separate
deployment instructions for the API and Vite frontend, including build
and start commands, MongoDB connection, CORS origin, VITE_API_URL,
JWT_SECRET, GEMINI_API_KEY, GEMINI_MODEL, and Razorpay credentials.

Explain which variables belong only on the backend and which VITE_
variables are exposed to the browser. Include a post-deployment smoke
test and common troubleshooting steps. Do not claim deployment is complete
until a live URL is tested.
```

## 13. README maintenance prompt

```text
Update the TaskMatrix README using only the current repository contents.

Verify the actual dependencies, folder structure, scripts, environment
variables, API routes, data models, and implemented features. Include
local Windows PowerShell setup, API examples, security notes, and manual
verification steps. Clearly label external services that still require
credentials or testing. Do not invent deployment URLs, test results,
or features.
```

## 14. Final code quality review prompt

```text
Perform a final Sprint 16 code quality review of TaskMatrix.

Check for broken imports, inconsistent API paths, missing environment
variables, frontend/backend contract mismatches, validation gaps,
unhandled asynchronous errors, responsive layout issues, and accidental
secrets or generated files.

Run or recommend the relevant backend and frontend checks. Return:
1. confirmed issues
2. possible risks that need manual verification
3. exact files to change
4. commands to test
5. a final submission checklist

Do not rewrite unrelated working code.
```

---

**Documentation note:** These prompts are reusable templates based on the repository's observed stack and feature areas. They are not a record of every prompt historically used.
