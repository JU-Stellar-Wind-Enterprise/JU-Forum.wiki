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

#  User Interface (UI) Design & Layouts

This section describes the layout, key structural components, and UI/UX flows of the **University Discussion Forum**. The interface is built using an **Academic Minimalist** approach to ensure high readability and distraction-free navigation.

---

## 1. User Registration
- Full Name
- JU Email
- Phone Number
- Password & Confirm Password
- Upload JU ID Card
- Register Button

**Validation**
- Only JU email
- Required fields
- Unique email
- ID Card: JPG/JPEG/PNG, Max 5 MB
![Registration Flow](images/reg.png)
---

## User Login
- User ID
- Password
- Login Button
- Forgot Password
- Logout

**Validation**
- Valid User ID & Password
- OTP for Password Reset
- Security alert for unusual login
---
![User Login Flow](images/login.png)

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

###  Admin User Verification Queue
* **Layout:** A structured data table displaying incoming registrations.
* **Action Items:** Instant action buttons to `Verify & Set Role` (`Student`, `Teacher`, or `Staff`) based on institutional rosters.

###  Moderator Report Command Center
* **Layout:** A split-screen interface displaying reported content on one side and the community guidelines on the other.
* **Action Items:** Quick-access tools allowing moderators to `Ignore`, `Lock Thread`, `Delete Content`, or <span style="color:#dc3545;">**Suspend User**</span> instantly.
* **Visual Cues:** High-priority unresolved reports are automatically flagged with an <span style="color:#fd7e14;">**amber alert tag**</span> to ensure immediate attention.

##  <span style="color:#fd7e14;">**Audio Style**</span>
* **Functional & Non-Intrusive:** Because the platform is primarily intended for use in academic settings—such as libraries, study halls, and classrooms—the audio profile is designed to be completely unobtrusive.
* **UI Sound Effects:** Low-frequency, soft haptic-like clicks for navigation and gentle, muted tones for real-time notifications that inform the user without causing a distraction.
* **User Control:** A **global mute system** that strictly adheres to the device's native silent settings, ensuring a quiet browsing experience by default.

## 5. **Poll Workspace (`Create & Vote Poll`)**

The interactive workspace where students, teachers, and staff can create polls, vote, and instantly view community opinions.

* **Layout Structure:** A clean, card-based interface displaying the poll question, voting options, progress indicators, and live results.
* **Key Components:**

  * **Poll Header:** Displays the **Poll Title**, category, creator name, creation date, and poll closing date using clear, high-contrast typography.
  * **Poll Question & Description:** Shows the main question with an optional description to provide additional context.
  * **Voting Options:** Radio button (single-choice) or checkbox (if multiple-choice is enabled) list with a **Vote** button.
  * **Live Results Panel:** Displays the total number of votes, percentage bars for each option, and indicates whether the poll is **Active** or **Closed**.
  * **User Status & Permission Badge:** Clearly shows whether the user has already voted and whether they have permission to create or manage polls.
  * **Action Bar:** Instant inline utility buttons for **Vote**, **Edit Poll** (if creator), **Close Poll** (if creator or moderator), **Delete Poll** (if authorized), and **Report Poll**.

## 6. **Direct Message Workspace (`Private Chat`)**

The private messaging workspace where students, teachers, and staff can communicate securely through one-to-one conversations for academic and university-related discussions.

* **Layout Structure:** A modern two-panel chat interface with a **Conversation List** on the left and the **Active Chat Window** on the right for smooth navigation.
* **Key Components:**

  * **Conversation List:** Displays recent chats with the recipient's name, **User Identity Badge** (e.g., `[Student]`, **[Teacher]**, **[Staff]**), profile picture, last message preview, unread message count, and timestamp.
  * **Search & New Message:** A search bar to quickly find registered users by name or university email and start a new conversation.
  * **Chat Window:** Shows messages in chronological order using separate message bubbles for sender and receiver, along with timestamps and optional read/delivered status.
  * **Message Composer:** A text input field with a **Send** button for composing and sending messages instantly.
  * **Notification & Status:** Displays unread message indicators, online/offline status (if available), and alerts users when a new message is received.
  * **Action Bar:** Instant inline utility buttons for **Send**, **Edit** (if supported before being read), **Delete Conversation**, **Block User** (if permitted), and **Report User/Message**.

## 7. Edit User Profile
- Nickname
- Profile Picture
- About Me
- Interest Tags
- Save Changes

**Validation**
- Unique nickname
- Single word, starts with capital letter
- Max 10 tags
- Profile picture: JPG/JPEG/PNG, Max 5 MB
- About Me: Max 500 characters
![Edit User Profile Flow](images/edituserprofile.png)

# Usage

## 1. User Registration
1. Fill in the registration form.
2. Upload JU ID Card.
3. Submit the request.
4. Admin approves the registration.
5. Verify OTP sent to JU email.
6. Login using User ID and Password.

## User Login
1. Enter User ID and Password.
2. System verifies credentials.
3. Access is granted.
4. Use Forgot Password if needed.
5. Logout after use.

---

## 2. Edit User Profile
1. Open Edit Profile.
2. Update nickname, profile picture, About Me, or interest tags.
3. Preview changes.
4. Save the profile.
5. System displays **"Profile updated successfully."**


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

