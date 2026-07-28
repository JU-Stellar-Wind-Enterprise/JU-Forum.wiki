# Level 2 DFD for Process 1.0 – User Registration


<img width="781" height="619" alt="Level 2 1 User Registration drawio" src="https://github.com/user-attachments/assets/284af8ac-bca2-4150-9154-cd050b68eaeb" />

## Overview

A **Level 2 Data Flow Diagram (DFD)** expands **Process 1.0: User Registration** from the Level 1 DFD by showing the internal subprocesses, data flows, external entities, and data stores involved in the registration process.

---

## Core Components

### External Entity

- **Unregistered User** (Yellow Box)
  - The user who is attempting to create a new account.

### Processes

- **1.1 Validate Registration Form**
- **1.2 Check Existing User**
- **1.3 Store Registration Request**
- **1.4 Provision User Account**

### Data Stores

- **D1 Users** (Red Box)
  - Stores active user accounts and profile information.

- **D2 Registration** (Red Box)
  - Stores registration requests and registration logs.

---

# Step-by-Step Data Flow

## 1.1 Validate Registration Form

### Input

- Receives registration details from the **Unregistered User**.

### Validation

- Checks whether all required fields are completed.
- Validates email format, password rules, and input correctness.

### Failure Path

- If validation fails:
  - Sends **Invalid Data** back to the **Unregistered User** for correction.

### Success Path

- If validation succeeds:
  - Sends **Validated Data** to **Process 1.2 – Check Existing User**.

---

## 1.2 Check Existing User

### Lookup

- Reads records from **D1 Users** using **Lookup User Record**.
- Verifies whether the email or username already exists.

### Duplicate Path

- If a matching account is found:
  - Sends **Duplicate Found** notification to the **Unregistered User**.

### Success Path

- If no duplicate exists:
  - Sends **Unique Registration Data** to **Process 1.3 – Store Registration Request**.

---

## 1.3 Store Registration Request

### Storage

- Saves the registration request into **D2 Registration** using **Store Request**.

### Forwarding

- After successful storage:
  - Sends **Confirmed Request** to **Process 1.4 – Provision User Account**.

---

## 1.4 Provision User Account

### Account Creation

- Creates the new user account.
- Stores the user information in **D1 Users** using **Provision User**.

### Confirmation

- Sends **Registration Confirmation** to the **Unregistered User**, indicating that the registration process has been completed successfully.

---
DFD Level 2.2 : Admin dashboard
<img width="821" height="571" alt="2 1 Admin Dash Board drawio" src="https://github.com/user-attachments/assets/8943e6ae-ff61-437c-9ba0-cf643b825db6" />

# Level 2 DFD for Process 3.0 – User Login
<img width="781" height="600" alt="2 3 User Log in drawio" src="https://github.com/user-attachments/assets/d69feb3f-99fa-43d0-bb68-f2b4c12c9ee5" />
## Overview

A **Level 2 Data Flow Diagram (DFD)** expands **Process 3.0: User Login** from the Level 1 DFD by showing the internal subprocesses, data flows, external entities, and data stores involved in the login process.

---

## Core Components

### External Entity

- **Registered User** (Yellow Box)
  - A user who already has an account and wants to log into the system.

### Processes

- **3.1 Capture Login Credentials**
- **3.2 Validate Credentials**
- **3.3 Fetch User Profile**
- **3.4 Grant Session Access**

### Data Stores

- **D1 Users** (Red Box)
  - Stores registered user accounts and login credentials.

- **D3 Profiles** (Red Box)
  - Stores user profile information and account details.

---

# Step-by-Step Data Flow

## 3.1 Capture Login Credentials

### Input

- Receives login credentials (such as email/username and password) from the **Registered User**.

### Processing

- Captures the submitted login information.

### Output

- Sends **Raw Login Data** to **Process 3.2 – Validate Credentials**.

---

## 3.2 Validate Credentials

### Validation

- Verifies the submitted credentials by checking records in **D1 Users** using **Lookup Credentials**.

### Failure Path

- If the credentials are incorrect:
  - Sends **Invalid Login Credentials** back to the **Registered User**.

### Success Path

- If the credentials are valid:
  - Sends **Valid User ID** to **Process 3.3 – Fetch User Profile**.

---

## 3.3 Fetch User Profile

### Retrieval

- Retrieves the user's profile information from **D3 Profiles** using **Retrieve Profile**.

### Processing

- Loads the user's account and profile details.

### Output

- Sends **Profile Data** to **Process 3.4 – Grant Session Access**.

---

## 3.4 Grant Session Access

### Session Creation

- Creates an authenticated user session.
- Generates a secure **Session Token** for the logged-in user.

### Confirmation

- Sends the **Session Token** to the **Registered User**, granting access to the application.

DFD Level 2.4 : New Feed
<img width="781" height="600" alt="2 4 New feed drawio" src="https://github.com/user-attachments/assets/c65d6e77-a345-4d47-93f4-91091af417f6" />
DFD Level 2.5 : Create Post
<img width="962" height="688" alt="2 5 Create Post drawio" src="https://github.com/user-attachments/assets/8434a9cb-b0b7-4ae6-994b-1147663c05a4" />
DFD Level 2.6 : Comment Section
<img width="982" height="628" alt="2 6  Comment Section drawio" src="https://github.com/user-attachments/assets/8203d61b-4706-4bf3-aaaf-45780d6edc08" />
DFD Level 2.7 : Report System
<img width="922" height="708" alt="2 7 Report system drawio" src="https://github.com/user-attachments/assets/9630a20a-5834-494f-9de5-7e13943f4127" />
DFD Level 2.8 : Create Poll
<img width="702" height="492" alt="2 8 Create Poll drawio" src="https://github.com/user-attachments/assets/f9f8c32b-4e51-468d-ba38-e64ebd786aae" />
DFD Level 2.9: Voting System
<img width="792" height="482" alt="2 9 Voting System drawio" src="https://github.com/user-attachments/assets/5a59695d-4d29-4eed-86c6-8abc67da2c02" />
# Level 2 DFD for Processes 2.10 & 2.11 – Edit and View Profile
<img width="732" height="482" alt="2 10 and 2 11 drawio" src="https://github.com/user-attachments/assets/03a2f793-28b3-4b4e-921e-097a6b6e229e" />
## Overview

A **Level 2 Data Flow Diagram (DFD)** expands **Processes 2.10 & 2.11: Edit and View Profile** from the Level 1 DFD by illustrating the internal subprocesses, data flows, external entities, and data stores involved in viewing and updating a user's profile.

---

## Core Components

### External Entity

- **Registered User** (Yellow Box)
  - A user who can view and update their personal profile information.

### Processes

- **10.1 / 11.1 Fetch & Display Profile (View)**
- **10.2 Input Profile Updates (Edit)**
- **10.3 Save Profile Changes**

### Data Store

- **D3 Profiles** (Red Box)
  - Stores user profile information and profile updates.

---

# Step-by-Step Data Flow

## 10.1 / 11.1 Fetch & Display Profile (View)

### Request

- Receives a profile view request from the **Registered User**.

### Retrieval

- Retrieves **Profile Data** from **D3 Profiles**.

### Display

- Displays the retrieved profile information to the **Registered User**.

---

## 10.2 Input Profile Updates (Edit)

### Input

- Receives **Profile Updates** from the **Registered User**.

### Processing

- Captures and prepares the updated profile information.

### Output

- Sends **Updated Info** to **Process 10.3 – Save Profile Changes**.

---

## 10.3 Save Profile Changes

### Update

- Receives the updated profile information from **Process 10.2**.

### Storage

- Saves the updated information to **D3 Profiles** using **Save Changes**.

### Confirmation

- Sends a **Success Status** back to the **Registered User**, confirming that the profile has been updated successfully.

---

DFD Level 2.12 : Subforum Creation
<img width="742" height="572" alt="2 12 Subforum Creation drawio" src="https://github.com/user-attachments/assets/ea662c13-0477-4a98-afc3-801739d7de3c" />
DFD Level 2.12 : Announcement
<img width="742" height="392" alt="announcement drawio" src="https://github.com/user-attachments/assets/04ab0b9d-59cc-49ab-91dc-96186526449c" />

