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

# 🖥️ User Interface (UI) Design & Layouts

This section describes the layout, key structural components, and UI/UX flows of the **University Discussion Forum**. The interface is built using an **Academic Minimalist** approach to ensure high readability and distraction-free navigation.

---

## 1. Auth Gate (Login & Registration Page)

The entry point of the platform, designed to be clean, centralized, and secure.

* **Layout Structure:** A split-screen or centered card layout with a clean academic backdrop.
* **Key Components:**
  * `<input>` fields with real-time validation for the **Valid University Email** (e.g., checks for proper domain extensions).
  * Secure, masked Password input fields with a live **Password Strength Meter**.
  * A clear action toggle between `Sign In` and `Create an Account`.
* **Visual Cues:** * Errors (e.g., invalid email domain or weak password) are highlighted with a <span style="color:#dc3545;">**soft red border**</span> and inline warning helper text.
  * Successful inputs show a subtle <span style="color:#28a745;">**green checkmark**</span>.

---

## 2. Main Dashboard & Home Feed (`DiscussionBoards`)

The primary landing page after a successful login. It displays the main structural boards of the forum.

* **Layout Structure:** A **3-Column Grid Layout** optimized for desktop and beautifully stacked on mobile:
  * **Left Sidebar:** Navigation panel displaying User Profile summary, Shortcuts, and a nested list of authorized **Discussion Boards/Groups** (e.g., *CSE Department*, *Exam Notices*, *Extra-Curricular Clubs*).
  * **Center Feed:** A dynamic, scrollable list of recent **Discussion Threads** and **Official Announcements**.
  * **Right Sidebar:** Widgets for *Pinned Global Threads*, *Active Users*, and *Recent Guidelines*.
* **Visual Highlights:**
  * <span style="color:#0056b3;">**Official Announcements:**</span> Created by `Teachers`, these threads are prominently pinned at the top with a distinct, glowing accent boundary and a **[Notice]** badge.
  * **Card-Based Threads:** Each thread is encased in a clean white/slate-gray card showing the Title, Author's Nickname/Role, tags, and reply counts.

---

## 3. Thread View & Interactive Workspace (`Thread & Replies`)

The workspace where deep academic and administrative discussions take place in a nested structure.

* **Layout Structure:** A continuous vertical tree layout that handles deeply nested conversations cleanly.
* **Key Components:**
  * **Main Thread Post:** Features large, high-contrast typography for the Title and a rich-text format for the content body.
  * **User Identity Badges:** Distinct tags next to usernames to instantly verify roles (e.g., `[Student]`, <span style="color:#0056b3;">**[Teacher]**</span>, <span style="color:#fd7e14;">**[Moderator]**</span>).
  * **Nested Reply Sections:** Indented comment blocks showing clear visual connectors (vertical lines) to maintain conversational context.
  * **Action Bar:** Instant inline utility buttons for `Reply`, `Edit` (if owner), and <span style="color:#dc3545;">**Report Content**</span>.

---

## 4. Control Panels (Admin & Moderator Dashboards)

Dedicated management panels tailored for elevated roles (`Admins` and `Moderators`) to maintain community decorum.

### 🛡️ Admin User Verification Queue
* **Layout:** A structured data table displaying incoming registrations.
* **Action Items:** Instant action buttons to `Verify & Set Role` (`Student`, `Teacher`, or `Staff`) based on institutional rosters.

### ⚖️ Moderator Report Command Center
* **Layout:** A split-screen interface displaying reported content on one side and the community guidelines on the other.
* **Action Items:** Quick-access tools allowing moderators to `Ignore`, `Lock Thread`, `Delete Content`, or <span style="color:#dc3545;">**Suspend User**</span> instantly.
* **Visual Cues:** High-priority unresolved reports are automatically flagged with an <span style="color:#fd7e14;">**amber alert tag**</span> to ensure immediate attention.

##  <span style="color:#fd7e14;">**Audio Style**</span>
* **Functional & Non-Intrusive:** Because the platform is primarily intended for use in academic settings—such as libraries, study halls, and classrooms—the audio profile is designed to be completely unobtrusive.
* **UI Sound Effects:** Low-frequency, soft haptic-like clicks for navigation and gentle, muted tones for real-time notifications that inform the user without causing a distraction.
* **User Control:** A **global mute system** that strictly adheres to the device's native silent settings, ensuring a quiet browsing experience by default.


# User Interface

# Direct Message:
## 1. Direct Message List Screen

* Displays a list of recent conversations with user names, profile pictures, last message preview, and message timestamps.
* Includes a **Search** bar to find registered users by name or university email.
* A **New Message** button allows users to start a new conversation.
* **Sound:** Soft click sound when opening a conversation or starting a new message.

## 2. Chat Conversation Screen

* Shows the recipient's name and profile picture at the top.
* Messages are displayed in **chat bubbles** in chronological order, with sent messages aligned to the right and received messages aligned to the left.
* Includes a text input box and a **Send** button.
* Empty messages are prevented, and error messages appear below the input field if needed.
* **Sound:** A click sound when sending a message and a short notification sound after successful delivery.

## 3. Message Notification Screen

* When a new message arrives, a notification badge appears on the message icon and a popup notification is displayed.
* Opening the notification takes the user directly to the conversation.
* If message delivery fails, an error message is shown with the option to try again.
* **Sound:** A brief notification sound for new incoming messages.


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

##  Documentation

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

## Security Assets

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

## Testing Assets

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

##  Development Tools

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

##  Deployment Assets

Resources required for deployment.

- Production server
- Environment variables (.env)
- Database backup
- Deployment scripts
- Domain name (optional)



---

##  Miscellaneous Assets

Additional resources.

- Sample user accounts
- Demo data
- Email templates
- Notification templates
- Error pages (404, 500)
- Loading screens
- Terms & Conditions
- Privacy Policy