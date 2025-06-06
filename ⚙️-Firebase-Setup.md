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

## 🔐 Firestore Security Rules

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

The use of a serviceAccountKey.json file is not required for this project, since it is fully client-side.

However, if you need to use Firebase Admin SDK or server-side scripts in the future:

1. Go to Project Settings > Service Accounts
2. Click on Generate new private key
3. Rename the downloaded file to serviceAccountKey.json
4. Place it in a secure folder like /scripts/
5. Never commit this file to your repository

## 🧠 When to Use serviceAccountKey.json

| Scenario                      | Required? |
| ----------------------------- | --------- |
| Local development frontend    | ❌ No      |
| Production frontend (PWA)     | ❌ No      |
| Server-side scripts (Node.js) | ✅ Yes     |
| Firebase Admin SDK usage      | ✅ Yes     |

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
