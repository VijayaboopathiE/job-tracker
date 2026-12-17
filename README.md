<div align="center">

# 💼 Job Tracker

**Track applications. Manage opportunities. Stay organized.**

A React-based dashboard for managing job applications
and monitoring career opportunities.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

</div>

---

## 📖 Overview

Job Tracker is a client-side web application designed to
simplify job application management.

It provides a centralized dashboard to manage application
details, search companies, monitor application statuses,
and retain data across browser sessions.

## ✨ Key Features

| Feature | Description |
|---|---|
| Job Management | Add and view job applications |
| Application Dashboard | Track application status counts |
| Real-time Search | Case-insensitive company search |
| Form Validation | Prevent invalid job submissions |
| Job Details | View individual job descriptions |
| Theme Switcher | Persistent light and dark mode |
| Data Persistence | Store applications using LocalStorage |
| Sidebar Navigation | Collapsible navigation panel |

## 🚦 Application Statuses

- 🔵 Applied
- 🟡 Interview
- 🟢 Selected
- 🔴 Rejected

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React | Component rendering and state management |
| JavaScript | Application logic |
| Tailwind CSS | User interface styling |
| LocalStorage | Client-side data persistence |
| Vite | Development and build tooling |

## 🏗️ Application Architecture

```text
User Interface
      │
      ▼
React State Management
      │
      ├── Job Management
      ├── Search & Filtering
      ├── Application Tracking
      └── Theme Management
      │
      ▼
Browser LocalStorage
```

## 📂 Project Structure

```text
job-tracker/
├── public/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/VijayaboopathiE/job-tracker.git
```

### Install dependencies

```bash
cd job-tracker
npm install
```

### Start the development server

```bash
npm run dev
```

### Build for production

```bash
npm run build
```

## 🧠 Concepts Implemented

- React Hooks — useState and useEffect
- Controlled form components
- Conditional rendering
- Immutable state updates
- JavaScript array methods
- JSON serialization and deserialization
- Dynamic Tailwind CSS styling
- Browser storage management

## 📌 Roadmap

- [x] Job application creation
- [x] Job details view
- [x] Application tracking dashboard
- [x] Search functionality
- [x] Light and dark themes
- [x] LocalStorage integration
- [ ] Edit and delete applications
- [ ] Advanced filtering and sorting
- [ ] Spring Boot REST API integration
- [ ] PostgreSQL database integration
- [ ] User authentication
- [ ] Cloud deployment

> Currently, application data is stored locally in the
> browser. Backend integration is planned.

## 👨‍💻 Author

**Vijayaboopathi Easwaramoorthi**

MCA Graduate | Aspiring Java Full-Stack Developer

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/VijayaboopathiE)

---

<div align="center">

Developed as part of my Java Full-Stack Development journey.

⭐ If you find this project useful, consider starring the repository.

</div>
