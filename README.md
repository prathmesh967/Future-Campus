### Future Campus
# Future Campus

Future Campus is a college prediction and counselling platform built as a full-stack project.
It combines a React + Vite frontend with a Node.js/Express backend and a Python-based college prediction engine.

##  What it does

- Predicts college admission chances using percentile, rank, and student data
- Allows users to register, authenticate, and save predictions
- Provides college search and recommendation features
- Uses a React UI with Tailwind styling and Redux state management
- Connects to a backend API for authentication and prediction workflows

##  Tech stack

- Frontend: React, Vite, Tailwind CSS, Redux, React Router
- Backend: Node.js, Express, MongoDB (assumed), JWT authentication
- Prediction engine: Python Flask app with custom admission logic
- Utilities: Axios, Sonner toast notifications, FontAwesome icons


## ⚙️ Installation

1. Clone the repository

```bash
git clone https://your-repository-url.git
cd future-campus
```

2. Install root dependencies

```bash
npm install
```

3. Install backend dependencies

```bash
cd backend
npm install
```

4. Install frontend dependencies

```bash
cd ../frontend
npm install
```

5. Configure environment variables

Create a `.env` file in `backend/` with values such as:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```

6. Start the app

```bash
npm start
```

This runs both the backend and frontend concurrently.

##  Running locally

- Frontend: `npm run dev --prefix frontend`
- Backend: `npm run start --prefix backend`


<img width="1885" height="884" alt="Screenshot 2026-05-05 174311" src="https://github.com/user-attachments/assets/b322d6dd-f48b-4ef0-bb6f-4e3daa56f57f" />

<img width="1886" height="850" alt="Screenshot 2026-05-05 174323" src="https://github.com/user-attachments/assets/989d8eb8-9b6e-433e-9e1b-6cc0bce8aa12" />

<img width="1379" height="821" alt="Screenshot 2026-05-05 174400" src="https://github.com/user-attachments/assets/05ce6aed-d457-49eb-83a8-15a889788bb2" />

<img width="1888" height="969" alt="Screenshot 2026-05-05 174437" src="https://github.com/user-attachments/assets/368543e6-fd68-49ea-9d9f-cdf7f454d743" />

<img width="1883" height="976" alt="Screenshot 2026-05-05 174501" src="https://github.com/user-attachments/assets/8bfb06c2-8446-4ad4-afd2-f1727be14eae" />





