# OMNISENSE — AI-Powered Assistive Application

OMNISENSE is an AI-powered assistive platform designed to enhance accessibility and communication for individuals with speaking, hearing, and visual impairments. It combines computer vision, speech processing, and web/mobile backend services with dedicated **Admin** and **Counselling Team** modules to support independence, safety, and inclusivity.

---

## Project Overview

OMNISENSE bridges the communication gap between differently abled users and their surroundings through intelligent perception and real-time interaction. The platform unifies three core assistive tools—sign language detection, voice-to-text transcription, and image recognition with audio output—alongside user complaint management, event participation, and a verified counselling team ecosystem.

## Problem Statement

Most existing assistive solutions are fragmented, focusing on a single disability rather than offering a unified platform:

- Individuals with speech and hearing impairments often rely on human sign language interpreters, limiting spontaneous everyday communication.
- Visually impaired users frequently depend on constant physical assistance or expensive standalone devices to identify objects and navigate surroundings.
- There is a lack of integrated platforms that combine real-time transcription, object perception, and dedicated emotional/professional counselling support.

## Objectives

- Bridge the communication and accessibility gap for individuals with hearing, visual, and speaking impairments using AI, computer vision, and speech processing.
- Provide **sign language-to-text** conversion for mute users, **voice-to-text** transcription for deaf users, and **image recognition with audio output** for visually impaired users.
- Deliver multi-language transcription and display so users can interact in their preferred language.
- Build a structured multi-tier platform with **Admin** and **Counselling Team** modules to manage verifications, user concerns, and accessibility events.
- Use open-source technologies and standard hardware (webcam and microphone) to keep the solution scalable and cost-effective.

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript, Bootstrap
- **Backend:** Python, Django (`omniprj`)
- **Database:** MySQL (designed in MySQL Workbench; normalized to 1NF, 2NF, 3NF)
- **AI & ML Libraries:** TensorFlow, OpenCV, MediaPipe, Speech Recognition APIs
- **Development Tools:** Visual Studio Code, PyCharm, Android Studio, Chrome/Firefox/Edge
- **Web Server / Environment:** Apache, Windows 11 (64-bit)

## System Modules

### 1. Admin Module
- Secure admin login and session management
- View registered users
- Verify and manage counselling team registrations (Accept / Reject)
- View user complaints and send replies

### 2. User Module
- User registration, login, and profile management (view/edit)
- Send complaints and view admin replies
- View accessibility events managed by the counselling team
- **Sign language detection and transcription** from video input (for mute users)
- **Voice-to-text conversion** in real time (for deaf users)
- **Image recognition and voice announcement** (for visually impaired users)

### 3. Counselling Team Module
- Team registration (requires Admin approval before login)
- Login and profile management (view/edit)
- Manage events (create, view, edit, delete with description, photo, and date)

## Key Features

- **Sign Language Detection & Transcription:** Captures gesture video input and converts sign language into readable text.
- **Voice-to-Text Conversion:** Transcribes spoken language into text in real time for deaf users.
- **Image Recognition with Audio Output:** Identifies objects from uploaded or captured images, converts them to text, and announces them via audio for visually impaired users.
- **Multi-Language Transcription:** Supports interaction and display in the user's preferred language.
- **Complaint & Support Workflow:** Users can submit concerns and track admin replies directly within the platform.
- **Counselling & Community Events:** Verified counselling team members publish and manage accessibility-focused events.

## System Architecture

### Logical Flow (DFD Level 0 & Modular Layers)

```text
   [Admin]                  [User]               [Counselling Team]
      │                        │                         │
      ▼                        ▼                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    OMNISENSE Platform                       │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Web / Client Interface (HTML, CSS, JS, Bootstrap)    │  │
│  └──────────────────────────┬────────────────────────────┘  │
│                             ▼                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Python / Django Backend (views, auth, JSON APIs)     │  │
│  │   ├── Admin & Verification Logic                      │  │
│  │   ├── User, Complaint & Event Endpoints               │  │
│  │   └── AI / CV / Speech Pipeline                       │  │
│  │        (TensorFlow, OpenCV, MediaPipe, Speech APIs)   │  │
│  └──────────────────────────┬────────────────────────────┘  │
│                             ▼                               │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  MySQL Database (Login, User, Counselling,            │  │
│  │                  Complaint, Event)                    │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘

## Database Design

Designed using **MySQL Workbench** with normalization up to **3NF** to minimize redundancy, maintain data integrity, and support role-based workflows across five tables:

| Table | Primary Key | Foreign Key | Description |
| :--- | :--- | :--- | :--- |
| `Login` | `login_id` | — | Stores credentials and role status (`username`, `password`, `usertype`: `admin`, `user`, `counselling`, `pending`, `reject`) |
| `User` | `user_id` | `login_id` | Stores registered user profile details (`f_name`, `l_name`, `address`, `age`, `email`, `phno`, `client_type`) |
| `Counselling` | `counselling_id` | `login_id` | Stores counselling team member profiles and contact records |
| `Complaint` | `complaint_id` | `user_id` | Stores submitted user complaints, admin replies, and dates |
| `Event` | `event_id` | `counselling_id` | Stores accessibility event descriptions, photos, and dates |

## Methodology

Followed a structured **SDLC** workflow paired with economical, technical, operational, and behavioural feasibility checks:

1. **System Analysis & Feasibility Study:** Reviewed limitations of fragmented assistive tools and validated requirements for speaking, hearing, and visual impairments.
2. **System & Architecture Modeling:** Created Level 0 and Level 1 DFDs, Use Case Diagram, Hierarchical Chart, and Gantt Chart (`22-12-25` to `30-03-26`).
3. **Database Schema Design:** Normalized entity tables (`Login`, `User`, `Counselling`, `Complaint`, `Event`) with primary/foreign key constraints.
4. **Backend & Module Implementation:** Built Django views, JSON APIs (`user_register`, `user_login`, `send_complaint`, `view_complaints`, `view_events`, `dashboard_data`, `get_profile`, `update_profile`), approval flows (`adminaccept`/`adminreject`), and AI/CV integration points.
5. **Multi-Level Testing:** Executed Unit, Integration, System, and User Acceptance Testing across 15 documented test cases (`T1`–`T15`), including unauthorized admin access checks and accessibility verification.

## Your Role and Contribution

- **Parvathy Raj** — Worked on system analysis, MySQL database schema design, Django backend logic and JSON endpoints, role-based authentication and counselling approval flows, complaint/event management, and end-to-end test case validation for **OMNISENSE**.

## Challenges

- Consolidating sign language detection, voice-to-text, and image recognition with audio output into a single accessible workflow.
- Handling real-time input edge cases such as missing/invalid gestures, microphone failures, and media upload errors.
- Enforcing access boundaries so unapproved (`pending`/`reject`) counselling accounts and unauthenticated requests cannot reach restricted views.
- Keeping hardware requirements lightweight so standard cameras, microphones, and browsers remain usable.

## Conclusion

OMNISENSE demonstrates how AI, computer vision, and speech processing can pair with a structured web/database backend to support inclusive communication. Beyond assistive recognition, its Admin and Counselling Team modules create a practical support ecosystem for user guidance, complaint resolution, and community events.

## Future Scope

- **Wearable Integration:** Smart glasses and haptic devices for hands-free navigation and object alerts.
- **Offline Edge AI:** Running gesture recognition and transcription locally without continuous connectivity.
- **Expanded NLP & Dialects:** Context-aware responses, emotion cues, and broader regional language support.
- **IoT Alerts:** Visual phone notifications or smartwatch vibrations for real-world cues like doorbells.
