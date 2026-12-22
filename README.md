# Chatify

A real-time group chat app with AI built in. Sign in with Google, chat live, and let AI suggest a reply, rephrase your message or generate an image to send.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-4-646CFF?logo=vite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-9-FFCA28?logo=firebase&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)

**Video walkthrough:** [Watch on YouTube](https://youtu.be/sNDHYBeOQp4)

## Features

- **Google sign-in** with Firebase Authentication and protected routes, so only signed-in users reach the chat room.
- **Real-time messaging**: messages are stored in Cloud Firestore and stream to every client through `onSnapshot` listeners, with auto-scroll to the newest message.
- **Image sharing**: upload a picture from your device. It is stored in Firebase Storage and shown in the chat.
- **AI chatbot reply**: generate a reply from your draft through an AI text-generation API, with a fallback model if the main one doesn't respond. Edit the reply, then insert it into your message.
- **AI rephrase**: rewrite your draft message with a text-to-text model.
- **AI image generation**: turn your prompt into an image with a text-to-image model and send it like any other image.
- **Emoji picker** (emoji-mart), Lottie animations, loaders and SweetAlert2 prompts.
- **Responsive UI** built with Tailwind CSS and daisyUI chat bubbles.

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, Vite 4, React Router 6 |
| Styling | Tailwind CSS 3, daisyUI 2 |
| Backend-as-a-service | Firebase 9: Authentication (Google), Cloud Firestore, Storage |
| AI | External text-generation, rephrase and text-to-image APIs, configured through env vars |
| UI libraries | emoji-mart, react-lottie, react-spinners, SweetAlert2, react-modal |
| Deployment | Vercel (`vercel.json` SPA rewrites) |

## Project structure

```
Chatify/
├── public/
├── src/
│   ├── assets/        # icons and Lottie animations
│   ├── components/    # ChatBox, Message, SendMessage, Bot, Rephrase, ImageGen, Navbar
│   ├── context/       # AuthContext (Google sign-in, current user)
│   ├── pages/         # Login, ChatRoom
│   ├── routes/        # PrivateRoute
│   ├── firebase.jsx   # Firebase app, auth, Firestore and Storage setup
│   └── App.jsx
├── index.html
├── tailwind.config.cjs
└── vite.config.js
```

## Getting started

### Prerequisites

- Node.js 16+ and npm
- A Firebase project with Google sign-in, Firestore and Storage enabled
- API keys for the AI endpoints you want to use (optional)

### Install and run

```bash
git clone https://github.com/Ritikpcl/Chatify.git
cd Chatify
npm install
npm run dev        # http://127.0.0.1:5173
```

Other scripts: `npm run build` (production build to `dist/`) and `npm run preview`.

### Environment variables

Create a `.env` file in the project root:

| Variable | Description |
| --- | --- |
| `VITE_API_KEY` | Firebase API key |
| `VITE_AUTH_DOMAIN` | Firebase auth domain |
| `VITE_PROJECT_ID` | Firebase project ID |
| `VITE_STORAGE_BUCKET` | Firebase storage bucket |
| `VITE_MESSAGING_SENDER_ID` | Firebase messaging sender ID |
| `VITE_APP_ID` | Firebase app ID |
| `VITE_OPEN_AI_TEXT_URL` / `VITE_OPEN_AI_TEXT_API` | Endpoint and key for the main chatbot text generation |
| `VITE_ALTERNATE_TEXT_URL` / `VITE_ALTERNATE_TEXT_API` | Endpoint and key for the fallback text model |
| `VITE_REPHRASE_TEXT_URL` / `VITE_REPHRASE_TEXT_API` | Endpoint and key for the rephrase model |
| `VITE_IMAGE_GEN_URL` / `VITE_IMAGE_GEN_API` | Endpoint and key for the text-to-image model |

## How it works

1. `AuthContext` signs the user in with Google (`signInWithRedirect`) and tracks the session with `onAuthStateChanged`.
2. `SendMessage` writes `{ text | imgUrl, name, avatar, uid, createdAt }` documents to the Firestore `messages` collection.
3. `ChatBox` subscribes to that collection ordered by `createdAt` and renders every message live, aligned left or right depending on the sender.

## Future improvements

- Move AI API calls behind a serverless function so keys aren't shipped to the browser.
- Add multiple chat rooms and message pagination (`limit`) for large histories.
- Version Firestore and Storage security rules in the repo (writes limited to signed-in users).

## Author

**Ritik Panchal**: [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
