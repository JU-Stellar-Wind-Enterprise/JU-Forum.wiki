Welcome to the JU Forum wiki!

# Team and Title Details

## Team members :
1. Abdul Kaium (366)
2. Md. Robiul Islam (373)
3. Jannatul Mawa (386)
4. Sabia Akter Trisha (387)
5. Orthita biswash (398)
6. Mariam Mahajabin (401)

## Project Title: JU Forum

# Overview of the Project

## Project Description: 
JU Forum is a university community platform where students, teachers, and staff can share announcements, ask questions, create polls, and communicate easily. It helps users stay connected, exchange ideas, and access important information in one place. The goal of JU Forum is to improve communication and build a more active and collaborative campus community.

## Visual Style
* **Academic Minimalism:** A clean, professional, and clutter-free user interface that minimizes distractions and maximizes readability.
* **Color Palette:** A cohesive **"Cool Tech & Institutional"** palette utilizing **Deep Navies/Blues** (representing trust and structure), **Clean Whites**, and **Subtle Slate Gray** backgrounds, with energetic accent colors for notifications and key actions.
* **Layout Structure:** Inspired by structured platforms like *Reddit* and *Discord* but stripped of chaotic visual elements. It features clear typography, a **card-based system for discussion threads**, and intuitive nested structures for different boards and departments.

## Project Flow Screens

```mermaid
---
config:
  layout: elk
---

flowchart TD
    classDef blue fill:#f0f9ff,stroke:#38bdf8
    classDef purple fill:#f5f3ff,stroke:#a78bfa
    classDef green fill:#f0fdf4,stroke:#4ade80

    subgraph Access["Access Control"]
        A1[Login Page]:::blue --> A2{Verify University Email?}
        A2 -->|Valid| A3[Forum Home]:::purple
        A2 -->|Invalid| A4[Access Denied]
    end

    subgraph Forum["Forum Navigation"]
        A3 --> F1[Categories List]
        F1 --> F2[Topic List]
        F2 --> F3[Post Detail / Replies]
        F3 --> F4[Add Reply / Start New Topic]
    end

    subgraph UserRoles["User Roles"]
        U1[Student]:::green --> A1
        U2[Teacher]:::green --> A1
    end
```

##  <span style="color:#fd7e14;">**Audio Style**</span>
* **Functional & Non-Intrusive:** Because the platform is primarily intended for use in academic settings—such as libraries, study halls, and classrooms—the audio profile is designed to be completely unobtrusive.
* **UI Sound Effects:** Low-frequency, soft haptic-like clicks for navigation and gentle, muted tones for real-time notifications that inform the user without causing a distraction.
* **User Control:** A **global mute system** that strictly adheres to the device's native silent settings, ensuring a quiet browsing experience by default.


#  Assets Required

## Images
- JU Forum logo
- University logo
- Default profile picture
- User profile picture
- Category icons
- Notification icon
- Search icon
- Report icon
- Friend request icon
- Message icon
- Announcement icon

## UI Pages
- Home page
- Login page
- Registration page
- News Feed
- Post page
- Comment section
- Direct Message page
- User Profile page
- Friend Request page
- Announcement page
- Report page
- Subforum page
- Admin Dashboard

## Database
- Users
- Roles
- Posts
- Comments
- Announcements
- Friend Requests
- Messages
- Reports
- Notifications
- Subforums

## Security
- Password encryption
- University email verification
- Admin approval
- Login security
- User roles
- Session management

## 7. Documentation

Project documentation required for development and maintenance.

- Software Requirements Specification (SRS)
- GitHub Wiki
- README
- Installation Guide
- API Documentation (TypeDoc)
- User Manual
- Developer Guide
- UML Diagrams
- Use Case Diagram
- Class Diagram
- Sequence Diagram
- Activity Diagram
- ER Diagram

---

## 8. Security Assets

Security mechanisms and resources.

- Password hashing (bcrypt)
- Email verification
- Session management
- JWT authentication
- Role-based authorization
- Input validation
- SQL Injection protection
- XSS protection
- CSRF protection
- Rate limiting
- Secure HTTP headers

---

## 9. Testing Assets

Testing resources and documents.

- Unit Test Cases
- Integration Test Cases
- System Test Cases
- User Acceptance Test (UAT)
- Test Datasets
- Bug Reports
- Issue Tracker
- Performance Testing Report
- Security Testing Checklist

---

## 10. Development Tools

Software and services used during development.

### Version Control

- Git
- GitHub

### Backend

- Node.js
- Express.js
- TypeScript

### Frontend

- HTML
- CSS
- TypeScript

### Database

- MySQL

### IDE

- Visual Studio Code

### API Testing

- Postman

### Design

- Figma

### Project Management

- GitHub Projects
- GitHub Issues

### Documentation

- Markdown
- GitHub Wiki
- TypeDoc
- JSdOC

---

## 11. Deployment Assets

Resources required for deployment.

- Production server
- Environment variables (.env)
- Database backup
- Deployment scripts
- Domain name (optional)



---

## 12. Miscellaneous Assets

Additional resources.

- Sample user accounts
- Demo data
- Email templates
- Notification templates
- Error pages (404, 500)
- Loading screens
- Terms & Conditions
- Privacy Policy