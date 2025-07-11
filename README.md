
# 🐾 Pet Blog - A Simple Pet Blogging Platform

A full-stack pet blog application for users to share and explore pet-related posts. Also includes a Java MVC demo.

## ✨ Features

- **User Management:** Register, login, manage profiles.
- **Blog System:** Create, edit, delete posts, add comments.
- **Image Upload:** Upload and display pet images.
- **Frontend:** Pet-themed static pages with dynamic data fetching.
- **Backend:** Express.js REST API + SQLite3 database.
- **Java Demo:** Demonstrates MVC architecture (`controller`, `model`, `view`).

## 🛠 Technology Stack

### Web Application
- **Frontend:** Svelte, HTML, CSS, JavaScript, Axios
- **Backend:** Node.js, Express.js, SQLite3 with Sequelize ORM
- **Image Upload:** Multer (Node.js)

### Java Demo
- Java MVC architecture:
  - `controller/`: Controllers
  - `model/`: Models
  - `view/`: View logic
- Compiled classes located in `out/production/final-project/`

## 📂 Project Structure

```
Final project-blog website/
├── admin/                    # Admin pages
├── backend/                   # Express.js backend (API, models, routes)
│   ├── uploads/               # Uploaded images
│   └── app.js                 # Backend entry point
├── frontend/                  # Static HTML/CSS/JS frontend
│   └── src/                   # Frontend JS source code
├── others/                    # Miscellaneous files
├── out/production/final-project/  # Java compiled files
│   ├── controller/
│   ├── model/
│   ├── view/
│   └── App.class
└── README.md
```

## 🚀 How to Start the Project

### 1. Start the Backend (Express + SQLite3)

Install dependencies and run the development server:

```bash
cd "Final project-blog website/backend"
npm install
npm run dev
```

By default, the API runs on: `http://localhost:5000/`  
The SQLite3 database will be created in the `backend/` directory.

### 2. Start the Frontend

```bash
cd "Final project-blog website/frontend"
npm install
npm run dev
```

Frontend will be served on: `http://localhost:3000/`

The frontend calls backend APIs (make sure the API base URL in your frontend is set correctly, e.g., `http://localhost:5000/api/...`).

### 3. Run the Java Demo (Optional)

Navigate to the compiled Java files and run:

```bash
cd out/production/final-project
java App
```

This demonstrates an MVC architecture for learning purposes.

## 📸 Image Uploads

Uploaded images are saved in:

```
backend/uploads/
```

They are accessible via the backend API, e.g., `http://localhost:5000/uploads/<image-name>`.

## 📌 Notes

- Requires Node.js v16+.
- The backend uses SQLite3, no additional database installation is needed.
- The Java demo is standalone and not connected to the web app.
- For production deployment, configure environment variables and security settings.

---

© University of Auckland Coursework | For learning purposes only.
