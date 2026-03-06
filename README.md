# DABubble

> Slack-style real-time chat messenger built with Angular and Firebase — training project from Developer Akademie.

![Angular](https://img.shields.io/badge/Angular-19-dd0031?logo=angular)
![Firebase](https://img.shields.io/badge/Firebase-11-ffca28?logo=firebase)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178c6?logo=typescript)

## Disclaimer

This is a **training project** built as part of my education at [Developer Akademie](https://developerakademie.com/). It is not a commercial product and is not intended for real-world use.

This is a demo application — **do not enter real personal data**. No real services are provided, no transactions are processed, and no guarantees are made regarding availability, security, or data protection. Messages are stored server-side without end-to-end encryption.

## About

DABubble is a Slack-inspired chat application featuring real-time messaging with channels, direct messages, and threaded conversations. It was originally built as a **group project** during the Developer Akademie frontend curriculum. This repository is my personal version with updated legal pages, code improvements, and additional refinements.

The original team repository can be found here: [SimonHeistermann/DA-Bubble](https://github.com/SimonHeistermann/DA-Bubble)

## Tech Stack

- **Frontend:** Angular 19, TypeScript, SCSS, Angular Material & CDK
- **Backend:** Google Firebase (Authentication, Firestore, Realtime Database, Storage, Hosting)
- **Libraries:** RxJS, emoji-js, moment.js, simplebar-angular, uuid

## Features

- Email/password and Google OAuth authentication
- Guest login with temporary sessions
- Real-time channel messaging
- Direct private conversations
- Threaded replies on messages
- Emoji reactions
- User online/offline status
- Message search across channels and conversations
- Channel creation and member management
- User profiles with avatar selection
- Responsive layout (desktop, tablet, mobile)
- Unread message counters

## Getting Started

### Prerequisites

- Node.js (v18+)
- Angular CLI (`npm install -g @angular/cli`)
- A Firebase project (configure in `src/app/core/constants/firebase.config.ts`)

### Installation

```bash
git clone <repository-url>
cd own-version
npm install
```

### Firebase Configuration

Copy the example config and add your Firebase credentials:

```bash
cp src/app/core/constants/firebase.config.example.ts src/app/core/constants/firebase.config.ts
```

Then edit `firebase.config.ts` with your Firebase project details. This file is gitignored and will not be committed.

### Running

```bash
ng serve
```

Open [http://localhost:4200](http://localhost:4200) in your browser.

### Building

```bash
ng build
```

## Legal

- [Impressum / Legal Notice](src/app/features/auth/components/legal-notice/legal-notice.component.html)
- [Datenschutzerklärung / Privacy Policy](src/app/features/auth/components/privacy-policy/privacy-policy.component.html)

## Author

**Simon Maximilian Heistermann**
- Website: [simon-heistermann.de](https://simon-heistermann.de)
- Email: simon@heistermann-solutions.de
- LinkedIn: [Simon Heistermann](https://www.linkedin.com/in/simon-heistermann/)

## License

This project is part of a training curriculum and is not licensed for commercial use.
