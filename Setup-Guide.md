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

## Run emulator/application  

### Option 1

1. Open Android Studio -> Click "More Actions" -> "Virtual Device Manager".
![image](https://github.com/user-attachments/assets/9315d2a1-7a2a-485a-a561-a56776e338a1)
![image](https://github.com/user-attachments/assets/e1965c67-6523-4abe-b2da-f1338b66bbc7)
![image](https://github.com/user-attachments/assets/3d72188c-e20a-4e1c-baf5-25f2472b6882)


2. Create a new device if one does not exist, if there is already a device press the start button.

3. To install the `.apk` navigate to the project directory (`sk-vaaccine-app`) and run `eas build:list` (might have to run `npx eas build:list`).

```sh
cd sk-vaccine-app
npx eas build:list
OR
eas build:list
```

4. Find the newest successful build

![image](https://github.com/user-attachments/assets/090e5bb4-9bee-49aa-a445-3af1c7a1493f)

5. Then click on the artifact link and download it.

![image](https://github.com/user-attachments/assets/fd7423f0-1375-49da-a2cb-6205d785af45)

6. Once the `.apk` is downloaded there are two ways to install it
   Option 1
    - Simply drag the file overtop of the emulator while it is running
   Option 2
    - With the emulator running execute `adb install <path-to-artifact>/application-bd2ff4e9-cc8a-4591-a5b3-203e91d5e672.apk`

       **Note:** If `adb` is not in the path navigate to `Android/Sdk/platform-tools/adb` and run the same.
             The command will vary slightly depending on host OS

7. Now within the `sk-vaccine-app` directory run `npx expo start` then select option `a` for Android.

### Option 2

A much simpler way to run with android involves running straight to Android, though the application still needs to be installed

Run:  
```bash
npx start --android
```


