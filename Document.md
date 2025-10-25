# KUWHY Wiki – Group 13 “Merciful"

## Home

Welcome to the official KUWHY project Wiki!
KUWHY is a web platform for Kasetsart University students to connect, collaborate, and share ideas across faculties.

### Quick Links
- [Project Documentation](#project-documentation)
- [Iteration Presentations](#iteration-presentations)
- [Development Guide](#development-guides)
- [User Guide](#user-guide)
- [FAQ / Troubleshooting](#faq--troubleshooting)

---

## Project Documentation

### Overview
KUWHY aims to provide a central hub for KU students to:
- Connect and collaborate across faculties
- Share casual and academic content
- Organize campus activities
- Access announcements and resources

### System Architecture
- **Frontend:** React, Next.js
- **Backend:** Node.js, Express.js
- **Database:** MySQL
- **Authentication:** Google OAuth & Email Login

### ER Diagrams
*(Insert diagrams here)*

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/profile | Fetch user profile |
| PUT    | /api/profile | Update profile information |
| POST   | /api/posts   | Create new post |

*(Add more endpoints here)*

### Database Schema
| Table  | Fields |
|--------|--------|
| Users  | id, name, email, password, image, bio, location, website, phone |
| Posts  | id, user_id, content, created_at, updated_at |
| Groups | id, name, description, members |
| Events | id, title, description, date, location |

---

## Iteration Presentations

### Iteration 1
- Goals & Objectives
- Features Implemented: Login, Registration, Basic Feed
- Demo Video: *(YouTube Link)*
- Screenshots: *(Insert here)*

### Iteration 2
- Added: Groups, Polls, Blogs
- Demo Video: *(YouTube Link)*
- Screenshots: *(Insert here)*

### Iteration 3
- Completed: Profile Settings, Notifications, Admin Panel
- Demo Video: *(YouTube Link)*
- Screenshots: *(Insert here)*

---

## Development Guides

### Setup Frontend
```bash
cd kuwhy/frontend
npm install
npm run dev
```

### Setup Backend
```bash
cd kuwhy/backend
npm install
npm start
```

### Environment Variables
- `DB_HOST` – Database host
- `DB_USER` – Database username
- `DB_PASSWORD` – Database password
- `OAUTH_CLIENT_ID` – Google OAuth client ID
- `OAUTH_CLIENT_SECRET` – Google OAuth secret

### Git Workflow
- Branch naming: `type/scope/short-description` (e.g., `feat/frontend/login-page`)
- Commit messages: `type(scope): subject` (e.g., `feat(frontend): implement login page`)
- Pull Requests must reference related issues and include checklists

---

## User Guide

### Register & Login
- Email or Google OAuth login
- Optional guest access

### Creating Content
- Post casual notes, polls, or blogs
- Join or create groups & events

### Profile & Settings
- Edit personal information
- Change profile picture and password
- Manage preferences

### Admin Panel
- Moderate content
- Manage users and review reports

---

## FAQ / Troubleshooting

**Q:** I can’t log in with Google OAuth  
**A:** Check your `.env` keys and redirect URI configuration

**Q:** Images not uploading  
**A:** Verify backend file permissions and storage path

*(Add more common issues)*

---

## Changelog
- **v1.0 (Iteration 1):** Login, Registration, Basic Feed
- **v1.1 (Iteration 2):** Groups, Polls, Blogs
- **v1.2 (Iteration 3):** Profile Settings, Notifications, Admin Panel

---

## Acknowledgements
- Team Merciful Group – Danita, Thanabordee, Chitiwat, Piyawat
- Advisors and instructors at Kasetsart University
- Open-source libraries and frameworks

> “Building a stronger KU community — one connection at a time.”
