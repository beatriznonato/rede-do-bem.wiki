This page provides detailed instructions to properly configure Firebase in the **Rede do Bem** project.

---

## 🧪 Required Environment Variables

Create a `.env` file in the root of the project and add the following variables:

```env
VITE_API_KEY=
VITE_AUTH_DOMAIN=
VITE_PROJECT_ID=
VITE_STORAGE_BUCKET=
VITE_MESSAGING_SENDER_ID=
VITE_APP_ID=
VITE_WEATHER_API_KEY=
```

## 🔍 What Each Variable Does

| Variable                   | Description                                                                 |
| -------------------------- | --------------------------------------------------------------------------- |
| `VITE_API_KEY`             | Firebase API key                                                            |
| `VITE_AUTH_DOMAIN`         | Firebase Auth domain                                                        |
| `VITE_PROJECT_ID`          | Your Firebase project ID                                                    |
| `VITE_STORAGE_BUCKET`      | Cloud Storage bucket (used for potential file uploads)                      |
| `VITE_MESSAGING_SENDER_ID` | ID used for Firebase Cloud Messaging                                        |
| `VITE_APP_ID`              | Unique app identifier from Firebase                                         |
| `VITE_WEATHER_API_KEY`     | API key from [OpenWeatherMap](https://openweathermap.org/api) for forecasts |

> 🚨 Do not commit this file to version control.

## 🗝️ How to Get the Values for the Variables
1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.

<img width="600" alt="Screenshot 2025-06-06 at 22 07 25" src="https://github.com/user-attachments/assets/c5c8ec01-780f-4fe0-bcd8-4b5d9c1d80a4" />

<br></br>

2. Add a Web app to your project.

<img width="600" alt="Screenshot 2025-06-06 at 22 09 06" src="https://github.com/user-attachments/assets/11fc5aca-7408-4f7e-b28f-adbeefc0dd1c" />

<br></br>

3. Firebase will generate an SDK configuration for you. Simply copy those values into your `.env` file.

<img width="600" alt="Screenshot 2025-06-06 at 22 10 57" src="https://github.com/user-attachments/assets/ed548c52-7052-4540-a990-89cda5704a2d" />

<br></br>

## 🔐 Firebase Authentication and Firestore Database Setup
Before running the app, make sure you activate both Authentication and Firestore Database in your Firebase project.

1. Go to the Authentication tab in the [Firebase Console](https://console.firebase.google.com/) and click "Let’s get started."

<img width="600" alt="Screenshot 2025-06-06 at 22 13 33" src="https://github.com/user-attachments/assets/3da5f446-a9d5-4f67-88b9-863e49fb3a47" />

<br></br>

Add Email/Password as a sign-in method:

<img height="200" alt="Screenshot 2025-06-06 at 22 14 06" src="https://github.com/user-attachments/assets/c8c51104-844d-4b5e-bec8-7dcedcd34a06" />

<img height="200" alt="Screenshot 2025-06-06 at 22 14 51" src="https://github.com/user-attachments/assets/05283d6b-f1a2-4324-9992-1467e4055ba9" />

<br></br>

2. Go to the Firestore Database tab in the [Firebase Console](https://console.firebase.google.com/) and click Create database.

<img width="600" alt="Screenshot 2025-06-06 at 22 16 06" src="https://github.com/user-attachments/assets/ecfea0a7-8b89-48f7-9e7e-eacccde5605d" />

<br></br>

Select the location where your Cloud Firestore data will be stored.

<img width="600" alt="Screenshot 2025-06-06 at 22 16 38" src="https://github.com/user-attachments/assets/0c49879b-c4cd-467d-9efc-3a95e727605b" />

<br></br>

For now, leave the security rules as they are. You’ll update them later, see the [Firestore Security Rules](https://github.com/beatriznonato/rede-do-bem/wiki/%E2%9A%99%EF%B8%8F-Firebase-Setup#-firestore-security-rules) section for details.

<img width="600" alt="Screenshot 2025-06-06 at 22 17 35" src="https://github.com/user-attachments/assets/3b0e43a9-a0f6-4565-8f15-beedbde9bc1f" />

<br></br>

Click Start collection and name the collection users.

<img width="200" alt="Screenshot 2025-06-06 at 22 19 32" src="https://github.com/user-attachments/assets/bf5f0b55-5a09-45e5-ae61-572d4e2afed0" />

<img width="200" alt="Screenshot 2025-06-06 at 22 20 20" src="https://github.com/user-attachments/assets/89033a0f-4c09-418a-a987-e4acdcd878a8" />

<br></br>

And that’s it! You’re good to go! 🎉


## 🚧 Firestore Security Rules

To ensure data is only accessed by authenticated users, set up the following rules in your Firebase Console:

1. Go to Firebase Console
2. Navigate to Firestore Database > Rules
3. Replace the existing rules with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

> ⚠️ These rules allow access only to authenticated users. For stricter security, you can define role-based access later.

## 📜 Authentication Certificate (Optional)

The use of a serviceAccountKey.json file is not required for this project, but useful if you want to batch-create user profiles to simulate how the application would function. To generate an authentication certificate on Firebase, you'll need to:

1. Go to **Project Settings > Service Accounts**
2. Click on **Generate new private key**
3. Download the certificate.

After downloading the `.json` file:

1. Rename it to serviceAccountKey.json
2. Move it to the project's scripts folder together with the `seedUsers.js` file
  
To mock user data, simply run the following command in your CLI:

```bash
pnpm generate-users 10
```
🔑 **Important:** Replace `10` with the desired number of users you want to create. If you don’t pass a number, the default is 100 users.


## 🌦 Weather Alerts Integration

The VITE_WEATHER_API_KEY is used to retrieve real-time weather alerts and forecasts from OpenWeatherMap.

To get your API key:

1. Go to https://openweathermap.org/api
2. Create a free account
3. Navigate to API Keys and copy your key
4. Paste it into the .env file

## ✅ Final Check

Before running the project:

* `.env` is correctly filled
* Firestore rules updated
* Firebase project is properly configured
* OpenWeatherMap key added
