# 🎨 ShareLearner Client

<p align="center">
  Frontend application for <b>ShareLearner</b> — a modern platform for collaborative learning and knowledge sharing.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React.js-blue?style=for-the-badge&logo=react" />
  <img src="https://img.shields.io/badge/TailwindCSS-gray?style=for-the-badge&logo=tailwind-css" />
  <img src="https://img.shields.io/badge/Redux-purple?style=for-the-badge&logo=redux" />
  <img src="https://img.shields.io/badge/Active-success?style=for-the-badge" />
</p>

---

## 🧠 Overview

**ShareLearner Client** is the frontend of the ShareLearner platform, designed to provide a clean, fast, and intuitive user experience.

It interacts with the backend API to enable:

- User authentication
- Content browsing & sharing
- Real-time user interactions (future-ready)

---

## ✨ Features

- 🎯 Modern UI/UX
- 🔐 Authentication (Login / Signup)
- 📚 Learning content browsing
- ⚡ Fast & responsive design
- 🧠 State management with Redux Toolkit
- 🌐 API integration with backend
- 📱 Fully responsive (mobile + desktop)

---

## 🏗️ Architecture

```mermaid
flowchart TD
    UI[React Components]
    State[Redux Store]
    API[API Layer]
    Backend[ShareLearner Server]

    UI --> State
    State --> API
    API --> Backend
    Backend --> API
    API --> State
    State --> UI
```

---

## 🛠️ Tech Stack

| Layer      | Technology    |
| ---------- | ------------- |
| Frontend   | React.js      |
| Styling    | Tailwind CSS  |
| State Mgmt | Redux Toolkit |
| Routing    | React Router  |
| API Client | Axios         |

---

## 📁 Project Structure

```
sharelearner-client/
│
├── src/
│   ├── apiServices/    # API service functions
│   ├── components/     # Reusable UI components
│   ├── conf/           # Configuration files
│   ├── context/        # Socket context
│   ├── helper/         # Helper functions
│   ├── hooks/          # Custom hooks
│   ├── page/           # Application pages / routes
│   ├── store/          # Redux store & slices
│   ├── services/       # API calls
│   ├── lib/            # Helpers
│   └── assets/         # Images & static files
│
├── public/
├── package.json
└── vite.config.js
```

---

## ⚙️ Getting Started

### 1️⃣ Clone Repo

```bash
git clone https://github.com/kuntal-hub/sharelearner-client.git
cd sharelearner-client
```

---

### 2️⃣ Install Dependencies

```bash
npm install
```

---

### 3️⃣ Setup Environment Variables

Create `.env` file:

```env
VITE_BACKEND_URL=http://localhost:8080
VITE_TINY_API_KEY=your-tiny-api-key
```

---

### 4️⃣ Run App

```bash
npm run dev
```

---

## 🔗 API Integration

The client communicates with:

👉 **ShareLearner Server**

- Handles authentication
- Fetches user data
- Manages content
- Supports real-time interactions (future)

---

## 🔐 Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant Client
    participant Server

    User->>Client: Enter Credentials
    Client->>Server: API Request
    Server-->>Client: JWT Token
    Client->>Client: Store Token
    Client->>Server: Authenticated Request
```

---

## 🎨 UI Highlights

- Clean and minimal design
- Smooth interactions
- Responsive layouts
- Optimized performance

---

## 🚀 Deployment

You can deploy this frontend using:

- ▲ Vercel (Recommended)
- Netlify
- AWS Amplify

---

## 📈 Future Improvements

- 🌙 Dark mode
- 🔔 Notifications
- 📊 Analytics dashboard
- 🧠 AI-based recommendations
- ⚡ Performance optimizations

---

## 🤝 Contributing

```bash
# Fork the repo
# Create a branch
git checkout -b feature/your-feature

# Commit changes
git commit -m "Added feature"

# Push
git push origin feature/your-feature
```

---

## 👨‍💻 Author

**Kuntal Maity**

- 🌐 Portfolio: [https://kuntalmaity.in](https://kuntalmaity.in)
- 📧 Email: [km7999319@gmail.com](mailto:km7999319@gmail.com)

---

## ⭐ Support

If you like this project:

👉 Give it a ⭐
👉 Share with others

---

