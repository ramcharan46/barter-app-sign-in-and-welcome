# Barter App — Sign-In and Welcome — PRO-C77

An early Expo barter app with a welcome screen, authentication flow, and an illustration animated with Lottie.

## Local setup

Use a Node.js and Expo toolchain compatible with the checked-in Expo SDK **36**. A current Expo Go client may require the project to be upgraded before it can load.

Set up your own Firebase project and update [config.js](config.js) for the services used by the app. Enable email/password authentication for the sign-in flow.

Run from the repository root.

```sh
npm ci
npm start
```

## Source guide

- [App.js](App.js) is the app entry point.
- [package.json](package.json) lists the Expo, React Native and related dependencies.
- Screens and navigation: [components/BarterAnimationScreen.js](components/BarterAnimationScreen.js), [screens/WelcomeScreen.js](screens/WelcomeScreen.js).
