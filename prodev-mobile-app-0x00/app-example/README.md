# First Mobile App with Expo

## Scaffolding Steps
1. Ran `npx create-expo-app@latest prodev-mobile-app-0x00`.
2. Selected the Expo Router template.
3. Modified `app/(tabs)/index.tsx` by changing **Welcome!** to **First App Created**.
4. Tested the app using Expo Go.

## Observations After Running `npm run reset-project`
- The script asked: *"Do you want to move existing files to /app-example instead of deleting them?"*
- Selected **Y**.
- Existing files were moved to a new directory named `app-example/`.
- Confirmed the files exist in:
  - `app-example/app/(tabs)/index.tsx`
  - `app-example/constants/Colors.tsx`
- The main project was reset to its initial state.







# Welcome to your Expo app 👋

This is an [Expo](https://expo.dev) project created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   npm install
   ```

2. Start the app

   ```bash
   npx expo start
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo

You can start developing by editing the files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

## Get a fresh project

When you're ready, run:

```bash
npm run reset-project
```

This command will move the starter code to the **app-example** directory and create a blank **app** directory where you can start developing.

## Learn more

To learn more about developing your project with Expo, look at the following resources:

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.

## Join the community

Join our community of developers creating universal apps.

- [Expo on GitHub](https://github.com/expo/expo): View our open source platform and contribute.
- [Discord community](https://chat.expo.dev): Chat with Expo users and ask questions.
