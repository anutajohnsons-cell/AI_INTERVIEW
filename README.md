🤖 AI Interview Platform

An AI-powered mock interview platform designed to help users practise and improve their interview skills through personalized interview questions, voice-based interaction, coding challenges, and AI-generated performance feedback.

The platform uses a React frontend and Node.js/Express backend, with integrations for Google Gemini, AssemblyAI, and Murf AI to create an interactive interview experience.

✨ Features

- AI-Powered Interviews – Generates personalized interview questions using Google Gemini based on the selected role and uploaded resume.
- Resume-Based Interviews – Upload a PDF resume and extract its text for generating personalized interview questions.
- Multiple Interview Roles – Supports role-based interview preparation.
- Difficulty Levels – Allows users to select different interview difficulty levels.
- Voice-Based Interaction – Record spoken answers during the interview.
- Speech-to-Text – Converts recorded interview responses into text using AssemblyAI.
- AI Follow-Up Questions – Generates interview responses and follow-up questions dynamically.
- Text-to-Speech – Uses Murf AI to generate spoken responses from the AI interviewer.
- Audio Streaming – Supports streaming generated audio responses from Murf AI.
- Coding Interviews – Includes a Monaco-based code editor for coding questions.
- AI Code Evaluation – Evaluates submitted code using Google Gemini and provides a score.
- Interview Feedback – Generates detailed performance feedback with category-wise scores.
- Interview History – Stores previous interviews and allows users to view their performance history.
- User Authentication – Supports JWT-based authentication with password hashing.
- Protected Routes – Restricts authenticated application features to logged-in users.

🛠️ Tech Stack

Frontend

- React 19
- Vite 6
- JavaScript (ES Modules)
- React Router DOM
- Axios
- Monaco Editor
- React Hot Toast
- React Icons
- CSS

Backend

- Node.js
- Express.js 5
- JavaScript (ES Modules)
- MongoDB
- Mongoose

AI & Voice Integrations

- Google Gemini API – Generates interview questions, interviewer responses, follow-up questions, feedback, and code evaluations.
- AssemblyAI – Converts recorded interview audio into text using the Universal-2 speech model.
- Murf AI – Converts AI-generated text into speech and supports streamed audio responses.

Other Libraries & Tools

- JWT – Authentication
- bcryptjs – Password hashing
- Multer – File uploads
- PDF.js – PDF text extraction
- CORS – Cross-origin resource sharing
- dotenv – Environment variable management

🔄 Interview Workflow

1. The user creates an account or logs in.
2. The user selects an interview role and difficulty level.
3. The user uploads their resume in PDF format.
4. The backend extracts the resume text using PDF.js.
5. Resume information and the selected role are sent to Google Gemini.
6. Gemini generates personalized interview questions.
7. The AI interviewer presents the questions to the candidate.
8. The candidate can answer using text or voice.
9. Voice responses are transcribed using AssemblyAI.
10. The transcribed answer is processed by the interview system.
11. Gemini can generate dynamic follow-up questions.
12. For coding questions, the candidate can write code using the Monaco Editor.
13. Submitted code is evaluated using Gemini.
14. After completing the interview, the system generates detailed feedback.
15. The candidate can view category-wise scores and overall performance.
16. Interview results are stored and can be accessed through Interview History.

🎙️ Voice Interaction Workflow

The platform integrates AssemblyAI and Murf AI to provide bidirectional voice interaction.

Candidate speaks
       ↓
Voice Recording
       ↓
AssemblyAI
       ↓
Speech-to-Text
       ↓
Interview Processing
       ↓
Google Gemini
       ↓
AI-generated response
       ↓
Murf AI
       ↓
Text-to-Speech
       ↓
Audio Streaming
       ↓
Candidate

💻 Coding Interview Workflow

For coding-based interview questions:

1. The AI generates or provides a coding question.
2. The candidate writes the solution using the Monaco Editor.
3. The candidate selects the programming language.
4. The code is submitted to the backend.
5. Google Gemini evaluates the submitted code.
6. The system returns an evaluation score.
7. The result is included in the interview feedback.

📊 Interview Feedback

After completing an interview, the platform provides an AI-generated feedback report containing:

- Overall score
- Communication skills
- Technical knowledge
- Problem-solving
- Code quality
- Confidence
- Strengths
- Areas for improvement

The feedback is displayed through a dedicated feedback page.

📁 Project Structure

AI_Interview/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── AudioPlayer/
│   │   │   ├── CodeEditor/
│   │   │   ├── ConversationalMic/
│   │   │   ├── InterviewCard/
│   │   │   ├── Navbar/
│   │   │   ├── ProtectedRoute/
│   │   │   ├── ScoreCard/
│   │   │   └── VoiceRecorder/
│   │   │
│   │   ├── constants/
│   │   ├── context/
│   │   ├── pages/
│   │   │   ├── FeedbackPage/
│   │   │   ├── HistoryPage/
│   │   │   ├── HomePage/
│   │   │   ├── InterviewPage/
│   │   │   ├── InterviewSetupPage/
│   │   │   └── LoginPage/
│   │   │
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── src/
│   │   ├── config/
│   │   ├── constants/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   │   ├── assemblyai.service.js
│   │   │   ├── auth.service.js
│   │   │   ├── gemini.service.js
│   │   │   ├── history.service.js
│   │   │   ├── interview.service.js
│   │   │   ├── murf.service.js
│   │   │   └── resume.service.js
│   │   └── utils/
│   │
│   ├── server.js
│   ├── package.json
│   └── .gitignore
│
└── README.md

⚙️ Installation & Setup

1. Clone the Repository

git clone https://github.com/anutajohnsons-cell/AI_INTERVIEW.git

2. Navigate to the Project

cd AI_INTERVIEW

3. Set Up the Backend

cd server
npm install

Create a ".env" file inside the "server" directory.

Example:

PORT=5000
CLIENT_URL=http://localhost:5173

MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

GEMINI_API_KEY=your_gemini_api_key
ASSEMBLYAI_API_KEY=your_assemblyai_api_key
MURF_API_KEY=your_murf_api_key

Use the exact environment variable names expected by the backend configuration.

4. Start the Backend

For development:

npm run dev

Or:

npm start

The backend runs on:

http://localhost:5000

5. Set Up the Frontend

Open another terminal:

cd client
npm install

6. Start the Frontend

npm run dev

Open the local URL displayed by Vite in your browser.

🔐 Environment Variables

The backend requires credentials for the database and external AI services.

Variable| Purpose
"PORT"| Backend server port
"CLIENT_URL"| Frontend URL used for CORS
"MONGODB_URI"| MongoDB database connection
"JWT_SECRET"| JWT authentication secret
"GEMINI_API_KEY"| Google Gemini API access
"ASSEMBLYAI_API_KEY"| AssemblyAI speech-to-text
"MURF_API_KEY"| Murf AI text-to-speech

«Important: Never upload your ".env" file or expose API keys and database credentials in a public GitHub repository.»

🔒 Security

The application uses:

- JWT for authentication
- bcryptjs for password hashing
- Protected API routes
- Environment variables for sensitive credentials
- CORS configuration for frontend-backend communication
- Middleware-based error handling

🚀 Future Improvements

- Enhanced AI interview evaluation
- More interview roles and categories
- Additional programming languages
- Improved speech recognition
- More advanced interview analytics
- Real-time interview performance tracking
- Improved conversational AI interaction
- More detailed candidate performance reports

👩‍💻 Developer

Anuta Johnson

GitHub: "@anutajohnsons-cell" (https://github.com/anutajohnsons-cell)

📄 License

This project is developed for educational and learning purposes.