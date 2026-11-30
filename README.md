# Quiz Platform — React Frontend

A React interface for a quiz platform. The app includes learner quiz flows and admin screens for managing questions, generating quizzes, and reviewing submitted answers.

## Features

- Sign-in screens for learners and administrators
- Browse quizzes by technology and select a quiz
- Answer multiple-choice questions and submit responses
- Admin routes for question management, quiz generation, and answer review

## Tech stack

React, React Router, Axios, Bootstrap

## Run locally

Prerequisites: Node.js and a running backend API.

```bash
git clone https://github.com/gurusumiran25/Quiz-app.git
cd Quiz-app/quiz-app-master
npm install
npm start
```

The development server opens at http://localhost:3000.

## Backend connection

The frontend currently calls the API at `http://localhost:8080` from its page components. If the backend runs elsewhere, update those API URLs in the source before starting the frontend.

The companion Java API is in [Quiz-app.](https://github.com/gurusumiran25/Quiz-app.).

## Current scope

This repository contains the React frontend. It does not include a hosted demo or the backend source.
