| Purpose            | Color           | Hex Code  |
| ------------------ | --------------- | --------- |
| Background         | Light Beige     | `#F8F4EF` |
| Section Background | Cream           | `#FFFDF9` |
| Navbar             | Dark Brown      | `#5C4033` |
| Primary Button     | Chocolate Brown | `#8B5E3C` |
| Button Hover       | Dark Chocolate  | `#6F4E37` |
| Secondary Button   | Tan             | `#D2B48C` |
| Cards              | White           | `#FFFFFF` |
| Main Text          | Dark Brown      | `#3E2723` |
| Secondary Text     | Gray Brown      | `#7B6855` |
| Borders            | Light Brown     | `#E6D5C3` |
| Links              | Coffee Brown    | `#8B4513` |

+---------------------------------------------------------------+
|                          TASK ANALYTICS                       |
|---------------------------------------------------------------|
|                                                               |
|          +----------------------+   +----------------------+   |
|          |                      |   |                      |   |
|          |    Welcome Back!     |   |   Create Account     |   |
|          |                      |   |----------------------|   |
|          |  Manage your tasks   |   | Full Name           |   |
|          |  Track productivity  |   | [______________]    |   |
|          |  Achieve your goals  |   |                    |   |
|          |                      |   | Email Address      |   |
|          |   (Illustration)     |   | [______________]    |   |
|          |                      |   |                    |   |
|          |                      |   | Username           |   |
|          |                      |   | [______________]    |   |
|          |                      |   |                    |   |
|          |                      |   | Password           |   |
|          |                      |   | [______________👁]  |   |
|          |                      |   |                    |   |
|          |                      |   | Confirm Password   |   |
|          |                      |   | [______________👁]  |   |
|          |                      |   |                    |   |
|          |                      |   | □ Accept Terms     |   |
|          |                      |   |                    |   |
|          |                      |   | [Create Account]   |   |
|          |                      |   |                    |   |
|          |                      |   | ------ OR ------   |   |
|          |                      |   | [Google Sign Up]   |   |
|          |                      |   |                    |   |
|          |                      |   | Already have an    |   |
|          |                      |   | account? Login     |   |
|          +----------------------+   +----------------------+   |
|                                                               |
+---------------------------------------------------------------+

+------------------------------------------------------------------+
|                                                                  |
|                                                                  |
|                  +--------------------------------+              |
|                  |                                |              |
|                  |        Welcome Back 👋         |              |
|                  |                                |              |
|                  |  Sign in to continue using     |              |
|                  |  Task Analytics Dashboard      |              |
|                  |                                |              |
|                  |  Email Address                 |              |
|                  |  [_________________________]   |              |
|                  |                                |              |
|                  |  Password                     |              |
|                  |  [_____________________ 👁 ]   |              |
|                  |                                |              |
|                  |  □ Remember Me                |              |
|                  |             Forgot Password?   |              |
|                  |                                |              |
|                  |  [      LOGIN      ]          |              |
|                  |                                |              |
|                  | -------- OR --------          |              |
|                  |                                |              |
|                  | [ Continue with Google ]      |              |
|                  |                                |              |
|                  | Don't have an account?         |              |
|                  | Register                       |              |
|                  +--------------------------------+              |
|                                                                  |
|                                                                  |
+------------------------------------------------------------------+

Phase 1 Dashboard (Build this first)

Only 6 sections:

1. 🧭 Sidebar
Dashboard
My Tasks
Analytics
Calendar
Profile
Settings
Logout
2. 🔝 Top Navbar
Search
Notifications
Dark Mode
Profile
3. 📊 Statistics Cards (4 Cards)
Total Tasks
Completed
Pending
Today's Progress
4. ✅ Task List

Shows today's tasks with:

Checkbox
Task Name
Priority
Due Date
Edit
Delete
5. ➕ Quick Add Task

A small form to create a task quickly.

6. 📈 Analytics Preview

A small chart showing task completion for the week.
dashboard.html
│
├── <body>
│
├── <div class="dashboard-container">
│   │
│   ├── <aside class="sidebar">
│   │     ├── Logo
│   │     ├── Navigation Menu
│   │     │     ├── Dashboard
│   │     │     ├── My Tasks
│   │     │     ├── Analytics
│   │     │     ├── Calendar
│   │     │     ├── Profile
│   │     │     ├── Settings
│   │     │     └── Logout
│   │     └── User Info (optional)
│   │
│   └── <main class="main-content">
│
│         ├── <header class="topbar">
│         │      ├── Search Bar
│         │      ├── Notifications
│         │      ├── Theme Toggle (optional)
│         │      └── Profile Avatar
│         │
│         ├── <section id="dashboard-page">
│         │      ├── Welcome Message
│         │      ├── Statistics Cards
│         │      ├── Recent Tasks
│         │      ├── Progress Chart
│         │      └── Activity Timeline
│         │
│         ├── <section id="tasks-page" hidden>
│         │      ├── Task Filters
│         │      ├── Task List
│         │      ├── Add Task Button
│         │      └── Task Details
│         │
│         ├── <section id="analytics-page" hidden>
│         │      ├── Productivity Charts
│         │      ├── Weekly Report
│         │      ├── Monthly Report
│         │      └── Performance Summary
│         │
│         ├── <section id="calendar-page" hidden>
│         │      ├── Calendar
│         │      ├── Upcoming Events
│         │      └── Deadlines
│         │
│         ├── <section id="profile-page" hidden>
│         │      ├── Profile Picture
│         │      ├── Personal Information
│         │      ├── Edit Profile
│         │      └── Change Password
│         │
│         └── <section id="settings-page" hidden>
│                ├── Account Settings
│                ├── Notifications
│                ├── Appearance (Dark/Light)
│                ├── Privacy
│                └── Security
│
└── script.js

Task                     Days Left    Alert
--------------------------------------------------
Login Page               12 days      🟢 Low
Sidebar                  5 days       🟡 Medium
Dashboard                2 days       🔴 High
Project Submission       Today        🚨 Critical
Assignment               -2 days      ❌ Overdue

Task Name             Progress       Days Left     Alert
------------------------------------------------------------
Login Page            ██████████ 100%   Done       ✅ Completed
Dashboard UI          ███████░░░ 70%    3 days     🟡 Medium
Backend API           ██░░░░░░░░ 20%    2 days     🔴 High
Documentation         ░░░░░░░░░░ 0%     8 days     🟢 Low


+--------------------------------------------------------------------------------------+
| ☰ Task Analytics                  🔍 Search          🔔    🌙    👤 Abhiram         |
+----------------------+---------------------------------------------------------------+
|                      |                                                               |
| 🏠 Dashboard         | 👋 Good Morning, Abhiram                                      |
|                      | Welcome back! Here's your productivity overview.              |
| ✅ My Tasks          |                                                               |
|                      | +------------+ +------------+ +------------+ +------------+  |
| 📊 Analytics         | | Total Tasks| | Completed | | Pending    | | Productivity|  |
|                      | |     120    | |     95    | |     25     | |     79%     |  |
| 📅 Calendar          | +------------+ +------------+ +------------+ +------------+  |
|                      |                                                               |
| 👤 Profile           |  📈 Productivity Chart            📊 Weekly Progress          |
|                      |  ┌─────────────────────┐         ┌──────────────────────┐    |
| ⚙️ Settings          |  │                     │         │                      │    |
|                      |  │      Line Chart     │         │      Bar Chart       │    |
| 🚪 Logout            |  │                     │         │                      │    |
|                      |  └─────────────────────┘         └──────────────────────┘    |
|                      |                                                               |
|                      | Recent Tasks                                                |
|                      | ----------------------------------------------------------- |
|                      | ✓ Design Login Page        High      Today                  |
|                      | ✓ Finish HTML Sidebar      Medium    Tomorrow               |
|                      | ⏳ JavaScript Dashboard    High      Friday                 |
|                      | ----------------------------------------------------------- |
|                      |                                                               |
|                      | Upcoming Deadlines           Calendar Preview                |
|                      | ┌──────────────────┐         ┌───────────────────────────┐  |
|                      | │ Project Report   │         │        July 2026          │  |
|                      | │ UI Submission    │         │     Mini Calendar         │  |
|                      | └──────────────────┘         └───────────────────────────┘  |
+----------------------+---------------------------------------------------------------+

Sidebar
Top Navigation
Welcome Section
Statistics Cards
Charts
Recent Tasks
Upcoming Deadlines
Calendar



📁 Office (12)
    🔴 3 High Alerts

📁 Personal (8)
    🟡 1 Medium Alert

📁 College (15)
    🔴 2 High Alerts

📁 Shopping (4)
    🟢 No Alerts


    