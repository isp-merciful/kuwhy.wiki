# KUWHY Wiki – Group 13 “Merciful"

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
* [Project Document](https://docs.google.com/document/d/131_PXGYz7tKTbDQGwVTPiXUC1EjhQ9EdugwcNyNUobY/edit?usp=sharing)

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
[ER Diagrams and description](https://github.com/isp-merciful/kuwhy/wiki/Entity%E2%80%93Relationship-Diagram-(ERD))

### API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | /api/profile | Fetch user profile |
| PUT    | /api/profile | Update profile information |
| POST   | /api/posts   | Create new post |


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
#### Goals
- Establish the core project structure and workflow.
- Implement basic user authentication (login and registration).
- Enable users to create and post casual notes.
- Set up a starter page to provide a foundation for future features.
- Demo Video: *[Iteration 1 Presentation](https://www.youtube.com/watch?v=-kIwVKTTAkA)*

### Iteration 2
#### Goals
- Integrate Google login for secure authentication.
- Add Community Blog and Q&A features for user interaction.
- Develop a functional prototype with core features: Q&A, blog, and admin page.
- Refine project management using Jira based on feedback from professors and TAs.
- Demo Video: *[Iteration 2 Presentation](https://youtu.be/FUl6rNU6EiE?si=ku89KkIwvy0TvFfR)*

### Iteration 3
#### Goals
- Add notifications system to keep users updated.
- Completed: Enhance authentication and security measures.
- Containerize the application using Docker for easier deployment.
- Demo Video: *[Iteration 3 Presentation](https://youtu.be/1fFkATymeag?si=36GwJlWetsgoUnSg)*

### Iteration 4
#### Goals
- Add: About us page, Profile Setting page
- Feature: Credential login and OAuth
- Demo Video: *[Iteration 4 Presentation](https://youtu.be/PTpsgiO_zYg?si=sL44ek6UUPd4fbGJ)*

### Iteration 5
- Demo Video: *[Iteration 5 Presentation](https://youtu.be/oZNtN2JFQoU?si=msE1ztLNJFdoCxTS)*
- Completed: We refined the UI to be cleaner and easier to use,
added middleware for role-based access — like Admin or Member,
and made the user profile interactions smoother.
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
- **v1.0 (Iteration 1):** Groups, Polls, Blogs, Basic Feed
- **v1.1 (Iteration 2):** Admin Panel, Post and reply Blog
- **v1.2 (Iteration 3):** Authentication, Notifications, Docker
- **v1.3 (Iteration 4):** Profile Settings, Credential Login, Add Pages and Improve design

---

## Acknowledgements
- Team Merciful Group – Danita, Thanabordee, Chitiwat, Piyawat
- Advisors and instructors at Kasetsart University
- Open-source libraries and frameworks

> “Building a stronger KU community — one connection at a time.”
