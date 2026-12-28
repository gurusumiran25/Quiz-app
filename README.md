# Quiz Platform — React Frontend

A React-based quiz application with separate learner and administrator screens. Learners can choose a technology, take an available multiple-choice quiz, and submit answers. Administrators can add and maintain questions, generate quizzes, and review submitted responses.

> **Project status:** This repository contains the frontend only. The application expects a separately running Java backend and is not documented as a publicly hosted or production-ready service.

## Application capabilities

### Learner experience
- Sign in through the backend login endpoint.
- Browse available quizzes grouped by technology.
- Load quiz questions and select one of four options per question.
- Submit selected answers and display a score calculated in the frontend.

### Administrator experience
- Sign in through the backend login endpoint.
- Add multiple-choice questions with four options, a correct-option number, and a technology category.
- View, edit, and delete questions.
- Generate a quiz from questions in a selected technology category (up to five questions are selected when more than five are available).
- Review user-submitted answers alongside the correct option.

## Technology stack
- React 18
- React Router 6
- Axios
- Bootstrap 5 and React Bootstrap
- Create React App (react-scripts)

## Repository structure

The React application is inside `quiz-app-master/`.

    Quiz-app/
    ├── README.md
    └── quiz-app-master/
        ├── package.json
        ├── package-lock.json
        ├── public/
        └── src/
            ├── App.js
            ├── Login.js
            ├── AdminLogin.js
            ├── QuizPage.js
            ├── QuizGenerator.js
            ├── ShowQuestions.js
            ├── ShowUserResponse.js
            ├── EditQuestionModal.js
            ├── HeaderNav.js
            └── UserHeaderNav.js

## Run locally

### Prerequisites
- Node.js and npm
- The companion backend running and reachable by the frontend

### Start the frontend

From the repository root:

    cd quiz-app-master
    npm install
    npm start

The Create React App development server is configured to run at [http://localhost:3000](http://localhost:3000).

### Backend connection

The current source calls the backend at `http://localhost:8080`. The frontend uses endpoints including:

| Purpose | Endpoint |
|---|---|
| Login | `POST /login` |
| Add/list questions | `POST /api/questions/addquestion`, `GET /api/questions/getAllQuestion` |
| Update/delete questions | `PUT /api/questions/{id}`, `DELETE /api/questions/{id}` |
| Create/list quizzes | `POST /api/quizzes`, `GET /api/quizzes` |
| Load quiz questions | `GET /api/quizzes/getQuizQuestById/{quizId}` |
| Submit/list answers | `POST /api/user-answers`, `GET /api/user-answers` |

The API base URL is currently hard-coded in the page components. Change those references if the backend is hosted at a different address. The companion backend repository is [Quiz-app.](https://github.com/gurusumiran25/Quiz-app.).

## Available npm scripts

Run these commands from `quiz-app-master/`:

| Command | Purpose |
|---|---|
| `npm start` | Start the development server |
| `npm test` | Run the Create React App test runner |
| `npm run build` | Create an optimized production build |

## Engineering notes and known limitations

The following are observations from the current frontend source, not claims that these issues have been fixed:
- The learner submission code sends a hard-coded `userId: 1`; it should use the authenticated user identity from a trusted backend session or token.
- The displayed score is calculated in the browser using question data returned to the client. Scoring should be performed and validated by the backend.
- Routes are not protected by a frontend authorization guard. Hiding or showing screens in the client is not a substitute for backend authorization.
- API addresses are hard-coded to localhost rather than configured through an environment variable.
- Login state is passed through router navigation state; it is not a persistent authentication/session implementation.
- Error handling is mostly generic, and some operations rely on console messages rather than clear success/error feedback.
- The checked-in test setup includes the default Create React App test scaffold; meaningful component, API, and user-flow coverage should be added and verified.
- This README does not claim a hosted demo, production deployment, or end-to-end test coverage.

## Recommended next improvements

1. Move the API base URL into environment-based configuration.
2. Implement backend-enforced authentication and role-based authorization, then protect frontend routes accordingly.
3. Submit answers as an authenticated user and calculate scores on the server.
4. Add loading, empty, validation, and actionable error states.
5. Add component and integration tests for login, quiz selection, answer submission, and admin question management.
6. Add screenshots or a short demo only after capturing the current working application.

## Related repository
- [Quiz Platform backend](https://github.com/gurusumiran25/Quiz-app.)
