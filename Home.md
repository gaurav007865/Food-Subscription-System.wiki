# 🍱 TiffinTrack – Food Donation & Distribution System

> **TiffinTrack** is a web-based Food Donation & Distribution Management System designed to connect food donors, administrators, and NGOs for efficient collection and distribution of surplus food.

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Problem Statement](#-problem-statement)
3. [Objectives](#-objectives)
4. [Project Vision](#-project-vision)
5. [System Users](#-system-users)
6. [System Architecture](#-system-architecture)
7. [Complete System Flow](#-complete-system-flow)
8. [Modules](#-modules)
9. [Home Module](#-1-home-module)
10. [User Module](#-2-user-module)
11. [Admin Module](#-3-admin-module)
12. [NGO Module](#-4-ngo-module)
13. [Donation Workflow](#-donation-workflow)
14. [Food Requirement System](#-food-requirement-system)
15. [Reward Points System](#-reward-points-system)
16. [Notification System](#-notification-system)
17. [Database Design](#-database-design)
18. [Functional Requirements](#-functional-requirements)
19. [Non-Functional Requirements](#-non-functional-requirements)
20. [Security](#-security)
21. [Advantages](#-advantages)
22. [Limitations](#-limitations)
23. [Future Enhancements](#-future-enhancements)
24. [Technology Stack](#-technology-stack)
25. [Use Cases](#-use-cases)
26. [Project Workflow](#-project-workflow)
27. [Installation](#-installation)
28. [Testing](#-testing)
29. [Conclusion](#-conclusion)

---

# 🍱 Project Overview

**TiffinTrack** is a web-based platform created to manage the donation and distribution of surplus food.

The system connects three major types of users:

- 👤 **Food Donors / Users**
- 🛡️ **Administrators**
- 🏢 **NGOs**

The main purpose of the system is to reduce food wastage by allowing users to donate surplus food and enabling NGOs to collect that food for distribution.

The system provides:

- User registration and login
- Admin login
- NGO login
- Food/menu management
- Area selection
- Food donation
- Donation request management
- Donation status tracking
- NGO donation collection
- Bulk donation acceptance
- User reward points
- Status notifications
- Admin user management

---

# ❗ Problem Statement

A large amount of food is wasted every day from:

- Homes
- Restaurants
- Hotels
- Offices
- Events
- Parties
- Functions
- Catering services
- Educational institutions

At the same time, many people and communities require food.

Traditional food donation methods can have problems such as:

- Lack of coordination
- Difficulty identifying areas where food is required
- Difficulty finding available donations
- Lack of donation tracking
- Lack of collection status
- Manual record keeping
- Lack of communication between donors and NGOs

TiffinTrack attempts to solve these problems through a centralized digital platform.

---

# 🎯 Objectives

The main objectives of TiffinTrack are:

1. Provide an online food donation platform.
2. Allow users to register and log in.
3. Allow users to view today's food/menu information.
4. Allow users to identify areas where food is needed.
5. Allow users to donate surplus food.
6. Allow users to submit donation requests.
7. Allow users to track donation status.
8. Allow administrators to manage food items.
9. Allow administrators to manage users.
10. Allow administrators to view absent users.
11. Allow administrators to update donation status.
12. Allow administrators to manage user points.
13. Allow administrators to donate surplus food directly.
14. Allow NGOs to log in and view available donations.
15. Allow NGOs to accept donations.
16. Support bulk donation acceptance.
17. Allow NGOs to update collection status.
18. Update donor reward points.
19. Send donation status notifications.
20. Reduce unnecessary food wastage.

---

# 🌎 Project Vision

The vision of TiffinTrack is:

> **"To create a simple digital platform that connects surplus food with people and communities who need it."**

The system aims to make food donation more organized, trackable, and accessible.

---

# 👥 System Users

TiffinTrack has three primary user roles.

| Role | Description |
|------|-------------|
| 👤 User | Donates food and tracks donations |
| 🛡️ Admin | Manages users, food, donations and points |
| 🏢 NGO | Views and collects available donations |

---

# 🏗️ System Architecture

```text
                         TIFFINTRACK
                              |
             +----------------+----------------+
             |                |                |
             ↓                ↓                ↓
           USER             ADMIN             NGO
             |                |                |
             ↓                ↓                ↓
         Donate Food     Manage System      Collect Food
             |                |                |
             +----------------+----------------+
                              |
                              ↓
                         DATABASE
                              |
             +----------------+----------------+
             |                |                |
             ↓                ↓                ↓
           Users          Donations          Food
                              |
                              ↓
                       Status & Points

