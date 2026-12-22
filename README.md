# interview-ai-project

AI interview prep app that turns a job description and your resume into a personalized interview plan. Built with React, Node.js, MongoDB and Gemini.

## What it does

Paste a job description, then upload your resume as a PDF or write a short description of yourself. The app sends both to Google's Gemini model and builds a plan for that specific job.

Each plan includes:

- **Match score:** how well your profile fits the job, from 0 to 100.
- **Skill gaps:** what you're missing for the role, marked low, medium or high.
- **Technical questions:** likely questions, why the interviewer asks them and how to answer.
- **Behavioral questions:** the same breakdown for behavioral questions.
- **Road map:** a day-by-day preparation plan with tasks.

## Other features

- Download a resume tailored to the job as a PDF.
- Go back to any plan you made earlier from the home page.
- Register, log in and log out. Each account can only open its own plans.

## Built with

| Part | Tools |
| --- | --- |
| Frontend | React 19, React Router, Vite, Sass, Axios |
| Backend | Node.js, Express 5, Mongoose, Zod |
| Database | MongoDB |
| AI | Google Gemini (`gemini-3-flash-preview`) |
| Login | JSON Web Tokens in a cookie, passwords hashed with bcrypt |
| PDFs | pdf-parse to read resumes, Puppeteer to create them |

## Run it on your computer

You need:

- [Node.js](https://nodejs.org) 20.19 or later in version 20, or 22.12 or later
- A MongoDB database, either local or on [MongoDB Atlas](https://www.mongodb.com/atlas)
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

### 1. Get the code

```bash
git clone https://github.com/drj1049/interview-ai-project.git
cd interview-ai-project
```

### 2. Add your settings

Create a file named `.env` inside the `Backend` folder with these three settings:

| Setting | What to put there |
| --- | --- |
| `MONGO_URI` | Your MongoDB connection string |
| `JWT_SECRET` | A long random string, used to sign logins |
| `GOOGLE_GENAI_API_KEY` | Your Gemini API key |

Write each one on its own line as `NAME=value`. Git ignores this file, so your keys stay out of the repository.

### 3. Start the backend

```bash
cd Backend
npm install
npm run dev
```

It runs on port 3000 and prints "Connected to Database" when MongoDB is working. The install also downloads a copy of Chrome, which Puppeteer uses to make the PDFs.

### 4. Start the frontend

In a second terminal, from the project folder:

```bash
cd Frontend
npm install
npm run dev
```

Open http://localhost:5173 and register an account to start.

Use those exact ports, because the frontend and backend addresses are written into the code.

## Good to know

- Resumes must be PDFs of 3 MB or less, and job descriptions can be up to 5,000 characters.
- Your resume text, self-description and job description are sent to Gemini and saved in your database.
- Logins last one day.

## Project structure

```
Backend/
  server.js          starts the server and connects to the database
  src/
    routes/          API addresses
    controllers/     what each address does
    services/        Gemini requests and PDF creation
    models/          database schemas
    middlewares/     login check and file upload
    config/          database connection
Frontend/
  src/
    app.routes.jsx   pages and their addresses
    features/
      auth/          login and register
      interview/     home page and interview plans
```

## API

| Method | Address | What it does | Login needed |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Create an account | No |
| POST | `/api/auth/login` | Log in | No |
| GET | `/api/auth/logout` | Log out | No |
| GET | `/api/auth/get-me` | Get the logged-in user | Yes |
| POST | `/api/interview/` | Create a plan | Yes |
| GET | `/api/interview/` | List your plans | Yes |
| GET | `/api/interview/report/:interviewId` | Get one plan | Yes |
| POST | `/api/interview/resume/pdf/:interviewReportId` | Create a tailored resume PDF | Yes |
