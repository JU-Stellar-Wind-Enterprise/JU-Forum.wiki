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

<html>
<body>
<!--StartFragment--><div class="adn ads" data-message-id="#msg-f:1869402321764605889" data-legacy-message-id="19f17381d311dfc1" style="border-left-width: medium; border-left-style: none; border-left-color: currentcolor; padding: 0px; display: flex; color: rgb(34, 34, 34); font-family: &quot;Google Sans&quot;, Roboto, RobotoDraft, Helvetica, Arial, sans-serif; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="gs" style="margin: 0px; min-width: 0px; padding: 0px 0px 20px; width: auto;"><div class="   "><div class="ii gt" jslog="20277; u014N:xr6bB; 1:WyIjdGhyZWFkLWY6MTg2OTQwMjMyMTc2NDYwNTg4OSJd; 4:WyIjbXNnLWY6MTg2OTQwMjMyMTc2NDYwNTg4OSIsbnVsbCxudWxsLG51bGwsMSwwLFsxLDAsMF0sMjgxLDE3NDAsbnVsbCxudWxsLG51bGwsbnVsbCxudWxsLDEsbnVsbCxudWxsLFswXSxudWxsLG51bGwsbnVsbCxudWxsLG51bGwsbnVsbCwwLDAsbnVsbCxudWxsLG51bGwsbnVsbCxbMCwxXV0." id=":lr" style="color: rgb(34, 34, 34); direction: ltr; margin: 8px 0px 0px; padding: 0px; position: relative; font-size: 0.875rem; overflow-x: hidden;"><div class="a3s aiL " id=":lq" style="direction: ltr; font: small / 1.5 Arial, Helvetica, sans-serif; overflow: auto hidden; position: relative;"><div id="avWBGd-21"><div dir="ltr">## 7. Documentation<br><br>Project documentation required for development and maintenance.<br><br>- Software Requirements Specification (SRS)<br>- GitHub Wiki<br>- README<br>- Installation Guide<br>- API Documentation<br>- User Manual<br>- Developer Guide<br>- UML Diagrams<br>- Use Case Diagram<br>- Class Diagram<br>- Sequence Diagram<br>- Activity Diagram<br>- ER Diagram<br><br>---<br><br>## 8. Security Assets<br><br>Security mechanisms and resources.<br><br>- Password hashing (bcrypt)<br>- Email verification<br>- Session management<br>- JWT authentication<br>- Role-based authorization<br>- Input validation<br>- SQL Injection protection<br>- XSS protection<br>- CSRF protection<br>- Rate limiting<br>- Secure HTTP headers<br><br>---<br><br>## 9. Testing Assets<br><br>Testing resources and documents.<br><br>- Unit test cases<br>- Integration test cases<br>- System test cases<br>- User Acceptance Test (UAT)<br>- Test datasets<br>- Bug reports<br>- Issue tracker<br>- Performance testing report<br>- Security testing checklist<br><br>---<br><br>## 10. Development Tools<br><br>Software and services used during development.<br><br>### Version Control<br>- Git<br>- GitHub<br><br>### Backend<br>- Node.js<br>- Express.js<br><br>### Frontend<br>- HTML<br>- CSS<br>- JavaScript<br>- TypeScript (if used)<br><br>### Database<br>- MySQL<br><br>### IDE<br>- Visual Studio Code<br><br>### API Testing<br>- Postman<br><br>### Design<br>- Figma<br><br>### Project Management<br>- GitHub Projects<br>- GitHub Issues<br><br>### Documentation<br>- GitHub Wiki<br>- Markdown<br><br>---<br><br>## 11. Deployment Assets<br><br>Resources required for deployment.<br><br>- Production server<br>- Environment variables (.env)<br>- Database backup<br>- Deployment scripts<br>- Domain name (optional)<br>- SSL Certificate<br>- Hosting platform (Render, Railway, Vercel, etc.)<br><br>---<br><br>## 12. Miscellaneous Assets<br><br>Additional resources.<br><br>- Sample user accounts<br>- Demo data<br>- Email templates<br>- Notification templates<br>- Error pages (404, 500)<br>- Loading screens<br>- Terms &amp; Conditions<br>- Privacy Policy</div><div class="yj6qo"></div><div class="adL"></div></div></div></div><div class="WhmR8e" data-hash="0" id="avWBGd-22" style="clear: both;"></div></div></div><div class="ajx" style="clear: both;"></div></div><div class="gA gt acV" style="font-size: 0.875rem; padding: 0px; width: auto; border-bottom-left-radius: 0px; border-bottom-right-radius: 0px; border-top-width: medium; border-top-style: none; border-top-color: currentcolor; margin: 0px; background: rgb(255, 255, 255); color: rgb(34, 34, 34); font-family: &quot;Google Sans&quot;, Roboto, RobotoDraft, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="gB xu" jslog="184332; u014N:cOuCgd,Kr2w4b,xr6bB; 4:WyIjbXNnLWY6MTg2OTQwMjMyMTc2NDYwNTg4OSIsbnVsbCxudWxsLG51bGwsMSwwLFsxLDAsMF0sMjgxLDE3NDAsbnVsbCxudWxsLG51bGwsbnVsbCxudWxsLDEsbnVsbCxudWxsLFswXSxudWxsLG51bGwsbnVsbCxudWxsLG51bGwsbnVsbCwwLDAsbnVsbCxudWxsLG51bGwsbnVsbCxbMCwxXV0." style="border-top: 0px; padding: 0px;"><div class="mVCoBd"></div><div class="ip iq" style="clear: both; margin: 0px; padding: 16px 0px; border-top-width: medium; border-top-style: none; border-top-color: currentcolor;"><div class="pLw6bb"></div><div class="bJvOmf " id="avWBGd-23">
  |  
-- | --


</div></div></div></div><!--EndFragment-->
</body>
</html>