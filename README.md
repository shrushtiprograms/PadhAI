# PadhAI - AI-Powered Study Companion

PadhAI is an Android app that helps students revise faster using Artificial Intelligence.
Paste your notes, upload a PDF, or take a photo of printed or handwritten notes. PadhAI writes a
short summary, answers your questions in a chat, and creates a mind map, a quiz and flashcards
from the same notes. It also has a Focus timer, daily quests, XP and streaks to build a study
habit. Works in English and Hindi.

> Academic project, K.S. School of Business Management & Information Technology,
> M.Sc. (CA & IT), Semester IX, Group 34.

---

## Features

**Learn (chat-style screen)**
- Add notes by pasting text, attaching a PDF (up to 10 MB), choosing a gallery photo, or taking a camera photo
- AI summary in English or Hindi, shown as the first chat reply
- Ask questions about your notes in the chat
- Read the summary aloud (text-to-speech)
- Buttons under the summary: Mind Map, Quiz, Flashcards, Read aloud
- "Try with sample notes" button for new users
- A small 2048 game while the AI is working

**History**
- Save or discard a chat when starting a new one
- Full-screen History with search, open and delete
- When no chat is open, Quiz, Flashcards and Mind Map let you pick a saved chat

**Practice**
- AI-generated multiple-choice quiz with Save & Exit, Resume and score history
- Flashcards that you can flip
- Mind Map with zoom, drag, collapse and expand (saved on the phone for instant reopening)

**Study habit**
- Focus timer (Pomodoro, default 25 minutes, customizable) with alarm and an optional Do Not Disturb mode
- Analytics: day streak, level, XP, study time, quiz statistics and daily quests

**Account and help**
- Email/password login, Google Sign-In, and password reset with an OTP sent by email
- Every user's data is stored separately
- Light, Dark and Auto themes
- Welcome tour for new users, and a Help & Tips screen in Profile

---

## Screenshots

| Learn (chat) | Summary with buttons | History |
|---|---|---|
| ![Learn](docs/screenshots/learn.png) | ![Summary](docs/screenshots/summary.png) | ![History](docs/screenshots/history.png) |

| Quiz | Mind Map | Focus |
|---|---|---|
| ![Quiz](docs/screenshots/quiz.png) | ![Mind Map](docs/screenshots/mindmap.png) | ![Focus](docs/screenshots/focus.png) |

---

## Tech stack

| Layer | Technology |
|---|---|
| Android app | Kotlin, XML layouts with ViewBinding, Material Components, ViewModel + LiveData, Navigation Component, Coroutines |
| Image and text | ML Kit Text Recognition, CameraX, Android Text-to-Speech |
| Backend | Node.js, Express |
| AI services | Google Gemini (main), Groq and NVIDIA models as backup, with multiple API keys |
| Login and database | Firebase Authentication (email/password, Google), Cloud Firestore, Firebase Admin SDK |
| Email (OTP) | Nodemailer with Gmail SMTP |
| Local storage | SharedPreferences with Gson (JSON), separate for each user |
| Build | Gradle 7.5, Android Gradle Plugin 7.3.1, Kotlin 1.9.20, JDK 17 |

---

## Architecture

```
+------------------+      HTTP / JSON      +-----------------------+      +--------------------+
|  Android app     | --------------------> |  Node.js + Express    | ---> |  Gemini / Groq /   |
|  (Kotlin, MVVM)  | <-------------------- |  backend (REST API)   | <--- |  NVIDIA AI         |
+------------------+                       +-----------------------+      +--------------------+
   |        |                                   |           |
   |        | Firebase SDK                      |           +--> Gmail SMTP (OTP email)
   |        v                                   v
   |   Firebase Authentication            Firebase Admin SDK
   |   Cloud Firestore (user profile)     (password reset after OTP)
   v
 Phone storage: chats, quiz history, statistics, mind map cache (per user)
```

The app follows MVVM: Fragments and Activities (View), ViewModels with LiveData (state and logic),
and data classes with storage objects (Model).

---

## Project structure

```
.
|-- padhai-android/            Android app (Kotlin)
|   `-- app/src/main/
|       |-- java/com/padhai/app/
|       |   |-- data/          data classes and StudyDataManager
|       |   |-- ui/
|       |   |   |-- auth/      login, signup, OTP password reset
|       |   |   |-- learn/     chat screen, History, Mind Map, 2048 game
|       |   |   |-- quiz/      quiz, flashcards, chat chooser
|       |   |   |-- focus/     Pomodoro timer
|       |   |   |-- analytics/ streaks, XP, quests
|       |   |   |-- profile/   profile and settings
|       |   |   |-- help/      welcome tour, Help & Tips
|       |   |   `-- camera/    camera capture
|       |   `-- utils/         UserScope, TTSManager, RewardsManager, ...
|       `-- res/               layouts, navigation, themes, drawables
|-- padhai-backend/            Node.js + Express server
|   |-- server.js
|   `-- src/
|       |-- azureClient.js     AI calls, multiple keys and fallback
|       |-- nvidiaClient.js    NVIDIA provider
|       `-- routes/            notes.js (AI APIs), auth.js (OTP), mindmap.js
|-- padhai-frontend/           React web frontend (separate from the Android app)
`-- docs/                      report and screenshots
```

---

## Getting started

### Prerequisites

- Android Studio Meerkat 2024.3.1 (or similar) with **JDK 17**
- Node.js v20 and npm
- A Firebase project
- At least one Google Gemini API key (free from https://aistudio.google.com/apikey)
- An Android phone with USB debugging, or an Android emulator

### 1. Clone the repository

```
git clone <your-repository-link>
cd <repository-folder>
```

### 2. Set up Firebase

1. Create a project at https://console.firebase.google.com
2. **Authentication:** enable **Email/Password** and **Google** sign-in.
3. **Firestore Database:** create a database in production mode and publish these rules:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
       match /notes/{noteId} {
         allow create: if request.auth != null && request.resource.data.userId == request.auth.uid;
         allow read, update, delete: if request.auth != null && resource.data.userId == request.auth.uid;
       }
     }
   }
   ```
4. **Android app:** register an Android app with the package name `com.padhai.app` and add your debug
   **SHA-1** (needed for Google Sign-In). Get it with:
   ```
   keytool -list -v -keystore %USERPROFILE%\.android\debug.keystore -alias androiddebugkey -storepass android -keypass android
   ```
5. Download `google-services.json` and place it in `padhai-android/app/`.
6. If the project contains `app/src/main/res/values/firebase_config.xml`, update its values
   (project id, app id, API key, web client id) from your `google-services.json`, or delete the file.
7. **Backend admin key:** Project settings > Service accounts > Generate new private key.
   Save it as `padhai-backend/firebase-service-account.json`.

### 3. Run the backend

```
cd padhai-backend
npm install
```

Create a `.env` file in `padhai-backend/` (see the table below), then start the server:

```
npm start
```

You should see `PadhAI backend listening on 4000`. Test it:

```
curl -X POST http://localhost:4000/api/notes/summarize -H "Content-Type: application/json" -d "{\"text\":\"Photosynthesis is how plants make food using sunlight, water and carbon dioxide.\"}"
```

### 4. Run the Android app

1. Open the **`padhai-android`** folder in Android Studio.
2. Set **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK = 17**.
   (Do not accept the "upgrade Android Gradle Plugin" prompt. This project uses Gradle 7.5.)
3. In `padhai-android/gradle.properties`, set the backend address:
   ```
   # Android emulator (10.0.2.2 points to your computer)
   BACKEND_BASE_URL=http://10.0.2.2:4000
   # Real phone on the same Wi-Fi: your computer's IP address
   PHONE_BACKEND_BASE_URL=http://192.168.x.x:4000
   ```
   Alternative for a real phone connected by USB, without Wi-Fi:
   ```
   adb reverse tcp:4000 tcp:4000
   ```
   and set `PHONE_BACKEND_BASE_URL=http://127.0.0.1:4000`.
4. Sync Gradle, then press **Run**.
5. Sign up with a new account. The welcome tour appears once.

---

## Backend environment variables (`padhai-backend/.env`)

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | Server port (default 4000) |
| `MODEL_PROVIDER` | Yes | Use `google` |
| `GOOGLE_API_KEY` | Yes | Gemini API key. More keys: `GOOGLE_API_KEY_2` ... `GOOGLE_API_KEY_5` |
| `GROQ_API_KEY` | Optional | Groq key used as backup (`GROQ_API_KEY_2` ... also supported) |
| `NVIDIA_API_KEY` | Optional | NVIDIA key used as backup (`NVIDIA_API_KEY_2` ... also supported) |
| `NVIDIA_MODEL` | Optional | NVIDIA model name |
| `EMAIL_USER` | Yes (for OTP) | Gmail address that sends the OTP email |
| `EMAIL_PASS` | Yes (for OTP) | Gmail **app password** (Google Account > Security > 2-Step Verification > App passwords) |
| `OTP_SECRET` | Yes (for OTP) | Any long random string |
| `POPPLER_PATH` | Optional | Path to Poppler `bin` folder, for scanned PDFs |
| `AZURE_SPEECH_KEY`, `AZURE_SPEECH_REGION` | Optional | Only if you use Azure speech |

Example:

```
PORT=4000
MODEL_PROVIDER=google
GOOGLE_API_KEY=your_gemini_key
GROQ_API_KEY=
NVIDIA_API_KEY=
EMAIL_USER=your_gmail@gmail.com
EMAIL_PASS=your_gmail_app_password
OTP_SECRET=put_a_long_random_string_here
```

---

## Backend API

| Method and path | Purpose |
|---|---|
| `POST /api/notes/summarize` | Summary of pasted text |
| `POST /api/notes/pdf` | Summary of a PDF |
| `POST /api/notes/ocr` | Read text from an image |
| `POST /api/notes/chat` | Answer a question using the notes |
| `POST /api/notes/quiz` | Generate quiz questions |
| `POST /api/notes/flashcards` | Generate flashcards |
| `POST /api/notes/mindmap` | Generate the mind map |
| `POST /api/notes/keypoints`, `/api/notes/explain` | Key points and simple explanation |
| `POST /api/notes/tts` | Speech support |
| `POST /api/auth/password-reset/send-otp` | Send the OTP email |
| `POST /api/auth/password-reset/verify-otp` | Verify the OTP and set a new password |

More details are in `padhai-backend/API_REFERENCE.md`.

---

## Testing

The app was tested manually on an Android emulator during development and on a real phone for the
complete final testing (login, Google Sign-In, OTP reset, summary from text, PDF and photos,
chat, quiz, flashcards, mind map, Focus timer, analytics, History, separate data for two accounts,
and behavior without internet). Automated UI and unit tests are planned (the JUnit and Espresso
libraries are already included).

---

## Troubleshooting

| Problem | What to do |
|---|---|
| "Unsupported Java version" or Gradle JDK errors | Set Gradle JDK to **17** (not 21 or 23) |
| Gradle or JDK download times out in Android Studio | Download it manually and point the project to the local copy |
| "Firebase initialization failed" | Check `google-services.json` and `firebase_config.xml` are from the same Firebase project |
| Google Sign-In fails (error 10) | Add your debug SHA-1 in Firebase project settings and download `google-services.json` again |
| AI request timed out | Check that the backend is running and the phone can reach it (same Wi-Fi, firewall, or `adb reverse`) |
| 404 "model no longer available" | The AI provider retired the model; update the model name in `padhai-backend/src/azureClient.js` |
| OTP email not received | Check `EMAIL_USER`, `EMAIL_PASS` (app password) and the spam folder |

---

## Security notes

- Never commit `.env`, `firebase-service-account.json`, `google-services.json`, `local.properties`
  or any API keys. They are listed in `.gitignore`.
- AI keys, the email password and the Firebase admin key stay only on the server.
- Firestore rules allow each logged-in user to reach only their own records.

---

## Known limitations

- The backend runs on the developer's computer; it is not hosted online yet.
- Chats and history are stored on the phone and are not synced between devices.
- The AI services have free usage limits, and AI answers can sometimes be wrong.
- PDFs larger than 10 MB are not accepted.

## Future scope

Online backend hosting, cloud sync of History, quiz/flashcards/mind map history inside each chat,
spaced repetition, study planner, voice notes, automated tests, Google Play release, iOS version.

---

## Team

| Roll No. | Name |
|---|---|
| 5028 | Urvisha Gothadiya |
| 5059 | Shrushti Panchal |

Group Id: 34 | K.S. School of Business Management & Information Technology, Gujarat University
M.Sc. (CA & IT), Semester IX, 2026-27

## License

This project was created for academic purposes.
