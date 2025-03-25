# Setup Guide

## Clone Repository
Run the following commands in a new directory:

```bash
git clone https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2025-team-3.git
cd ./term-project-2025-team-3/sk-vaccine-app/
```

## Download Dependencies
Make sure you have [Node.js](https://nodejs.org) installed.

Run the following in the `sk-vaccine-app` directory:

```bash
npm install
```

## [Set Up Android Emulator](https://docs.expo.dev/get-started/set-up-your-environment/?mode=development-build&platform=android&device=simulated#set-up-android-studio)
- Select **"Mac" or "Windows"** based on your operating system.

## Run emulator  

### Option 1

1. Open Android Studio -> Click "More Actions" -> "Virtual Device Manager".

2. Create a new device if one does not exist, if there is already a device press the start button.

3. To install the `.apk` navigate to the project directory (`sk-vaaccine-app`) and run `eas build:list` (might have to run `npx eas build:list`).

4. Find the newest successful build.


Run:  
```bash
npx start --android
```


