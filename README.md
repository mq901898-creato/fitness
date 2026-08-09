# AI Fitness Coach — Frontend

Competition frontend for the AI Fitness Coach project.

## Stack
- React 18
- Vite 5
- React Router 6
- Axios

## Run

```bash
npm install
npm run dev
```

Frontend runs on:

http://localhost:5173

The frontend expects the backend at:

http://localhost:5000/api

To use another backend URL, create `.env`:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

## Backend endpoints used

- POST `/api/auth/register`
- POST `/api/auth/login`
- GET `/api/fitness/profile`
- POST `/api/fitness/profile`
- PUT `/api/fitness/profile`
- POST `/api/plan/generate`
- GET `/api/plan`
- GET `/api/admin/stats`
- GET `/api/admin/users`
- PATCH `/api/admin/users/:id/status`
- DELETE `/api/admin/users/:id`

## Important

Gemini is called by the backend only. No Gemini API key belongs in this frontend.

The frontend unwraps the backend's `{ profile: ... }` and `{ plan: ... }` response shapes and renders the actual Gemini workout structure:

- `workoutPlan.schedule`
- `workoutPlan.exercises.upperBodyA`
- `workoutPlan.exercises.lowerBodyA`
- `workoutPlan.exercises.upperBodyB`
- `workoutPlan.exercises.lowerBodyB`
- `nutritionPlan.macros`

## Main user flow

Register → Login → Fitness Profile → Generate AI Plan → Workout / Nutrition / Recommendations

Admin flow:

Admin Login → Admin Dashboard → User Management
