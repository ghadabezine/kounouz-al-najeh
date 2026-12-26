# Kounouz Al Najeh

**A learning platform for students, with a mobile app, an admin dashboard and quizzes generated from course files.**

Administrators organise subjects and chapters and upload course PDFs. Students read them on their phone, take quizzes, keep notes and track their study streak. An AI service writes new quiz questions from the text of a chapter's files.

![Admin dashboard, subjects page (sample data)](docs/images/subjects.png)

## Features

| Students (mobile) | Administrators (web) |
|---|---|
| Courses, chapters and files | Manage subjects, chapters and users |
| Quizzes, including AI-generated ones | Upload and organise course files |
| Study assistant chat | Create, edit and delete quizzes |
| Notes, daily streak and GPA calculator | Export a statistics report as PDF |

## Architecture

```
Mobile app (React Native, Expo) ──┐
                                  ├─► API (Node.js, Express) ─► MongoDB + GridFS (files)
Admin dashboard (React) ──────────┘            ▲
                                               │ reads chapter text, saves quizzes
Mobile app ─► AI service (Flask) ──────────────┘
                     └─► OpenAI GPT-4
```

When a PDF is uploaded, the API extracts its text. The AI service combines the text of a chapter, asks GPT-4 for five multiple-choice questions in JSON, and saves the quiz through the API.

| Folder | Content |
|---|---|
| `backend/` | REST API: authentication (bcrypt, JWT), subjects, chapters, files, quizzes, notes, streaks |
| `backend/flask/` | AI service: quiz generation and chat |
| `frontend/` | Admin dashboard |
| `FrontMobile/` | Student mobile app |

## Getting started

You need Node.js 20 or later, Python 3 and a MongoDB database (local or Atlas).

**1. API** (port 5001)

```bash
cd backend
cp .env.example .env    # then set MONGO_URI and JWT_SECRET
npm install
npm start
```

**2. AI service** (port 5002, optional)

```bash
cd backend/flask
pip install -r requirements.txt
export OPENAI_API_KEY=your-key    # Windows PowerShell: $env:OPENAI_API_KEY="your-key"
python App.py
```

**3. Admin dashboard** (port 3000)

```bash
cd frontend
npm install --legacy-peer-deps
npm start
```

The dashboard accepts one account, `admin@gmail.com`. Create it once, with your own password:

```bash
curl -X POST http://localhost:5001/api/auth/register -H "Content-Type: application/json" -d '{"firstName":"Admin","lastName":"User","email":"admin@gmail.com","password":"choose-a-password"}'
```

**4. Mobile app**

```bash
cd FrontMobile
npm install
npx expo start
```

Replace `172.20.10.7` in `FrontMobile/components/` with your computer's local IP address, so that the phone can reach the API.

## Known limitations

This is a student project and is not ready for production.

- Only the notes and profile routes check the login token. The routes for subjects, chapters, files, quizzes and users are open, and the admin check is done in the browser.
- The dashboard's home page shows sample values for recent activity and performance.
- The mobile app has the API address written in its screens, and its link to open a file has no matching API route yet.
- There are no automated tests.

## Team

| Member | Main work, from the git history |
|---|---|
| Ghada Bezine (`ghadabezine`) | API and database, file uploads, AI quiz generation and chat, notes and streaks |
| Saloua Chouihi (`saloua-ch`) | Admin dashboard: subjects, chapters, quizzes and users |
| `duyaan` | Mobile app design and screens, profile |
