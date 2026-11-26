# React Native Notes Application

A cross-platform notes application built with Expo and React Native. It includes account authentication, category-based note organization, search and sorting, profile management, and local persistent storage.

## Features

- Create, edit, and delete notes
- Organize notes with Work, Study, and Personal categories
- Search notes by title, category, or body
- Sort notes by ascending or descending date
- Register, sign in, sign out, and restore sessions
- Update profile names and passwords
- Persistent local storage with AsyncStorage
- Separate notebooks and accounts on the same device
- Responsive support for Android, iOS, and web

## Technology

- Expo SDK 58
- Expo Router
- React 19
- React Native 0.88
- TypeScript
- React Native AsyncStorage
- Noble hashes PBKDF2
- Expo Crypto

## Project Structure

```text
src/
  app/              Expo Router screens and layouts
  components/       Reusable interface components
  constants/        Themes and application constants
  context/          Authentication provider
  hooks/            Theme and color scheme hooks
  screens/          Authentication, notes, and profile screens
  services/         Authentication, storage, and note services
  types/            Shared TypeScript types
  utils/            Validation, search, and sorting helpers
assets/             Application icons and images
```

## Prerequisites

- Node.js 20 or newer
- npm
- One of the following for device testing:
  - Expo Go
  - Android Studio with an Android emulator
  - Xcode with an iOS simulator on macOS

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Boipelo-85/React-Native-Notes-Application.git
   cd React-Native-Notes-Application
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start Expo:

   ```bash
   npm start
   ```

4. Open the app using one of the options shown in the Expo terminal:
   - Scan the QR code with Expo Go
   - Press `a` to open Android
   - Press `i` to open iOS
   - Press `w` to open the web app

## Available Commands

| Command           | Description                       |
| ----------------- | --------------------------------- |
| `npm start`       | Start the Expo development server |
| `npm run android` | Start Expo and open Android       |
| `npm run ios`     | Start Expo and open iOS           |
| `npm run web`     | Start Expo and open the web app   |
| `npm run lint`    | Run Expo ESLint checks            |

## Storage and Security

The application stores accounts, sessions, and notes locally on the device using AsyncStorage.

- Passwords are verified with a salted PBKDF2-SHA256 verifier.
- Accounts and notebooks are isolated by normalized email address.
- This project is intended as a local application prototype. It does not provide server-side authentication, remote synchronization, or encrypted note storage.
- Clearing app data removes accounts, notes, and saved sessions.

## Development

Run the lint checker before submitting changes:

```bash
npm run lint
```

Routes are managed through Expo Router in `src/app`. Reusable application logic is kept outside the route files in `src/services`, `src/context`, `src/components`, and `src/utils`.

## Author

- **Name:** Boipelo Harry Motileng
- **GitHub:** [github.com/boipelo](https://github.com/Boipelo-85)
- **LinkedIn:** [linkedin.com/in/boipelo](https://www.linkedin.com/in/boipelo-motileng)
