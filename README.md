# 📸 Instagram Clone
A frontend Instagram clone built with **React (Vite)**, **Bootstrap**, and **JSON Server** as a mock REST API backend.

---
## 🔗 Live Demo
| Service | Link |
|---|---|
| 🌐 Frontend (Vercel) | [https://instagram-clone-lemon-nu.vercel.app/](https://instagram-clone-lemon-nu.vercel.app/) |
| ⚙️ Backend API (Render) | [https://instagram-clone-backend-f269.onrender.com](https://instagram-clone-backend-f269.onrender.com) |

> ⏳ The backend is hosted on Render's free tier, so the first request after a period of inactivity may take 30–60 seconds while the server wakes up.

---
## 🛠️ Tech Stack
| Technology | Purpose |
|---|---|
| React (Vite) | Frontend UI |
| JSX | Component templating |
| JSON Server | Mock REST API (db.json) |
| Axios | HTTP requests |
| React Router DOM | Page navigation |
| Bootstrap CSS | Responsive layout and UI styling |
| CSS | Custom styling |
| Vercel | Frontend hosting |
| Render | Backend (JSON Server) hosting |

---
## 📁 Project Structure
```
instagram/
├── public/
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── Feed.jsx
│   ├── Posts.jsx
│   ├── Profile.jsx
│   ├── Sidebar.jsx
│   ├── Stories.jsx
│   ├── Suggestions.jsx
│   ├── ViewStory.jsx
│   ├── main.jsx
│   └── index.css
├── db.json
├── index.html
├── vite.config.js
└── package.json
```
---
## ✨ Features
- 📰 Feed with posts
- 👤 User profile page
- 👥 Followers & suggestions
- 📖 Stories viewer
- ➕ Follow / Unfollow functionality
- 🔄 Live data via JSON Server
- 📱 Responsive layout with Bootstrap
---
## 🚀 Getting Started
### 1. Clone the repository
```bash
git clone https://github.com/vishal-4696/instagram-clone.git
cd instagram-clone
```
### 2. Install dependencies
```bash
npm install
```
### 3. Start JSON Server (mock backend)
```bash
npx json-server --watch db.json --port 3000
```
### 4. Start React app (in a new terminal)
```bash
npm run dev
```
### 5. Open in browser
```
http://localhost:5173
```
> Make sure both the React app and JSON Server are running at the same time.

> To use the deployed backend instead of running JSON Server locally, point your Axios base URL to `https://instagram-clone-backend-f269.onrender.com`.

---
## ☁️ Deployment
- **Frontend:** deployed on [Vercel](https://instagram-clone-lemon-nu.vercel.app/)
- **Backend:** JSON Server deployed on [Render](https://instagram-clone-backend-f269.onrender.com)

---
## 📦 Available Scripts
| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server |
| `npx json-server --watch db.json --port 3000` | Start mock API server |
---
## 🙋‍♂️ Author
**Vishal D**  
B.Sc. Computer Science — VIT Chennai  
GitHub: [@vishal-4696](https://github.com/vishal-4696)
---
