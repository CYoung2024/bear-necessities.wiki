# 🔧 How to Install for Development

Disclaimer: I've got no clue if this still works. We wrote this in Fall 2023. Mr Gold has secret-config.ts, but the code was changed to have secrets uploaded to expo

Install NodeJS https://nodejs.org/en

Clone the repo

Install Expo command line interface: `npm install expo-cli --global`

Navigate in cmd to somewhere easily accessible. (maybe your desktop)

Create a temporary app. We're going to steal a folder from this app. `npx create-expo-app --template`

Enter `Y` to proceed.

Choose the Blank template.

Name the temporary app whatever you want.

Copy \node_modules from your temporary app into \cadet-app in the repo.

Also copy \node_modules into \ood-app in the repo.

We won't need the temporary app from this point onward, you can delete it.

Navigate to \cadet-app in the command line.

Download some dependencies `npm install expo-updates`

You'll need to download these dependencies inside \ood-app as well.

Ask someone on the dev team for secret-config.ts. Place this file inside \ood-app and \cadet-app

Start the app `npx expo start`

Enter `w` to open the app in your browser. You can download expo go on your iOS or Android device to see what the app looks like on a cell phone. The app can also be launched on an emulator on your device.

If you see our login screen, you're good to go!

Now you can get started developing :D

# 🖥️ Additional Set-up

We're using VSCode with Prettier and React Native Tools