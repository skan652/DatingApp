# DatingApp

A mobile dating application developed using React Native and Expo. This app allows users to create profiles, view other profiles, and interact with a "Top 10" list of users.

## Features

* User Authentication (Sign In)
* User Profile Management
* Browse All Profiles
* View User Characteristics
* "Top 10" User Ranking

## Technologies Used

* **React Native:** For building native mobile applications using JavaScript and React.
* **Expo:** A framework and platform for universal React applications, enabling fast development and deployment.
* **React Navigation:**
    * `@react-navigation/stack`: For stack-based navigation.
    * `@react-navigation/bottom-tabs`: For tab-based navigation.
* **Axios:** For making HTTP requests to APIs.
* **React Native UUID:** For generating unique IDs.

## Setup and Installation

To get started with this project, follow these steps:

### Prerequisites

* Node.js (LTS version recommended)
* npm or yarn package manager
* Expo CLI (`npm install -g expo-cli` or `yarn global add expo-cli`)

### Installation

1. **Clone the repository:**

```bash
git clone https://github.com/skan652/DatingApp.git
cd DatingApp
```

2. **Install dependencies:**

```bash
npm install
# or
yarn install
```

## Running the Application

To run the application in development mode:

```bash
npm start
# or
expo start
```

This will open the Expo developer tools in your browser. From there, you can:

* Run on an Android emulator or device (press 'a')
* Run on an iOS simulator or device (press 'i')
* Run in a web browser (press 'w')

## Project Structure

```text
.
├── App.js                  # Main application component
├── app.json                # Expo configuration
├── babel.config.js         # Babel configuration
├── package.json            # Project dependencies and scripts
├── README.md               # This README file
├── assets/                 # Static assets (images, fonts, etc.)
└── Components/             # Reusable UI components and feature-specific modules
    ├── Footer.js
    ├── Form.js
    ├── Header.js
    ├── SignIn.js
    ├── User.js
    ├── Welcome.js
    ├── allProfiles/
    │   ├── allProfiles.js
    │   ├── AllProfilesMain.js
    │   └── listProfiles.js
    ├── characteristics/
    │   └── AllCharacteristics.js
    ├── top10/
    │   ├── ListUsers.js
    │   └── Top10Main.js
    ├── top10people/
    │   ├── listUser.js
    │   ├── top10main.js
    │   └── User.js
    └── User/
        └── User.js
```
