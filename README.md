# Restaurant Management System (Android)

An **Android-based Restaurant Management System** built to digitalize end-to-end restaurant operations—including customer ordering, kitchen queue dispatch, hall table monitoring, inventory tracking, feedback, and billing—powered by **Firebase Realtime Database**.

## System Overview

Replaces manual paper-based restaurant workflows with a connected mobile system tailored for busy service hours:

- Reduces order-taking errors and kitchen bottlenecks via dish-assignment queues.
- Coordinates front-of-house hall managers, chefs, and administrators in real time.
- Tracks customer feedback, menu items, inventory levels, and billing trends.

For the full functional and non-functional requirements and analysis models, see the [Software Requirements Specification (SRS)](./documents/SRS%20(Latest).pdf).

## User Roles & Specifications

1. **Customer**
   - Browse the menu, place orders, modify active orders, request assistance, view/request bills, and submit service feedback.
2. **Head Chef / Kitchen Manager**
   - View incoming orders, assign dishes to chefs by specialty, approve order edit/cancellation requests, and mark dishes as prepared.
3. **Chef**
   - Work through assigned dish queues in real time.
4. **Hall Manager**
   - Monitor table occupancy status (empty / occupied), receive order-completion and customer-assistance notifications, print invoices, and mark bills as paid.
5. **Administrator**
   - Manage inventory, menu catalog, chef profiles, and operational records.

## Technical Specification

| Layer | Technology |
|---|---|
| Platform | Android (Java / XML) |
| Build System | Gradle (Android Studio) |
| Backend & Realtime Sync | Firebase Authentication & Firebase Realtime Database |
| PDF Generation | iText PDF |

## Interface Previews

<p align="center">
  <img src="./images/1.PNG" alt="Interface preview 1" />
</p>
<p align="center">
  <img src="./images/2.PNG" alt="Interface preview 2" />
</p>
<p align="center">
  <img src="./images/3.PNG" alt="Interface preview 3" />
</p>
<p align="center">
  <img src="./images/4.PNG" alt="Interface preview 4" />
</p>

## Repository Structure

```text
├── app/                      # Android application source code & resources
├── database/                 # Firebase Realtime Database backup JSON
├── documents/                # Software Requirements Specification (PDF)
├── gradle/                   # Gradle wrapper configuration
├── images/                   # Application screenshots
├── LICENSE                   # Copyright & Multi-License Notice (Arinde Maurice)
└── README.md
```

## Setup & Configuration

1. Open the repository root in **Android Studio**.
2. Create a Firebase project in the [Firebase Console](https://console.firebase.google.com/) and enable **Authentication** (Email/Password) and **Realtime Database**.
3. Import `./database/Firebase%20Realtime%20DB%20Backup.json` into your Firebase Realtime Database.
4. Copy `app/google-services.example.json` to `app/google-services.json` and populate your own Firebase project credentials.
5. Sync Gradle and run the application on an emulator or Android device.

### Demo Role Accounts (from seed database)
- `admin@gmail.com` — Administrator
- `chef@gmail.com` — Head Chef / Kitchen Manager
- `hallmanager@gmail.com` — Hall Manager

*(Demo password in the seed backup: `123456` — change before any production deployment.)*

## License

Copyright (c) 2026 Arinde Maurice. All Rights Reserved. Maintained as an authorized personal copy with multi-license options (Proprietary / MIT / Apache-2.0) — see [LICENSE](./LICENSE) for details.
