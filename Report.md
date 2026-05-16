# Practical 4: Implement Push Notifications for Android and iOS

    **Name:** Sonam Choki 
    **Student No.:** 02240361
    **Course:** SWE201 

---
## Aim

To implement and demonstrate push notification functionality on both Android and iOS devices for a React Native application.

---
## Objective

- Configure platform-specific push notification services (FCM for Android, APNs for iOS).
- Integrate push notification handling into the project.
- Receive and display push notifications in foreground, background, and when the app is killed.
- Demonstrate sending test notifications from an online console or server.

---
## Learning Outcome

- Understand platform requirements for push notifications on Android and iOS.
- Learn how to configure Firebase Cloud Messaging and Apple Push Notification service.
- Implement notification listeners and handle notification data in a React Native app.
- Troubleshoot common push-notification setup issues.

---
## Requirements

- Hardware: Android device/emulator, iOS device/simulator (note: simulator has limitations for APNs; a real device is recommended).
- Accounts: Firebase project (for FCM), Apple Developer account (for APNs / push capabilities).
- Software:
  - Node.js (LTS)
  - Yarn or npm
  - React Native CLI or Expo (specify which stack you used)
  - Android Studio (for Android builds)
  - Xcode (for iOS builds)
- Libraries (example options):
  - `@react-native-firebase/app` and `@react-native-firebase/messaging` (native RN + Firebase)
  - or `expo-notifications` and `expo-application` (if using Expo)

---
## Procedure

1. Create or open the React Native project.
2. Create a Firebase project and add Android and iOS apps in the Firebase console.
   - Download `google-services.json` for Android and place it under `android/app/`.
   - For iOS, download `GoogleService-Info.plist` and add to Xcode project.
3. Configure Android:
   - Add `google-services` plugin to `android/build.gradle` and `android/app/build.gradle` as per Firebase docs.
   - Add required permissions in `AndroidManifest.xml`.
4. Configure iOS:
   - Enable Push Notifications and Background Modes (Remote notifications) in Xcode capabilities.
   - Upload APNs key/certificate to Firebase (or configure APNs directly if not using Firebase).
5. Install necessary libraries (example using Firebase native modules):

   ```bash
   yarn add @react-native-firebase/app @react-native-firebase/messaging
   npx pod-install ios
   ```

6. Request notification permissions in the app and get FCM/APNs token.
7. Implement handlers to process notifications in foreground, background, and quit states.
8. Test by sending messages from Firebase Console or using cURL to FCM server key.

---
## Example code snippet (permission + token retrieval)

```ts
import messaging from '@react-native-firebase/messaging';

async function requestPermissionAndGetToken() {
  const authStatus = await messaging().requestPermission();
  const enabled = authStatus === messaging.AuthorizationStatus.AUTHORIZED ||
                  authStatus === messaging.AuthorizationStatus.PROVISIONAL;
  if (!enabled) return null;
  const token = await messaging().getToken();
  return token;
}

// Example listener for foreground messages
useEffect(() => {
  const unsubscribe = messaging().onMessage(async remoteMessage => {
    // show local notification or update UI
    console.log('FCM Message Data:', remoteMessage.data);
  });
  return unsubscribe;
}, []);
```

---
## Repository Link
https://github.com/sonamchokss/SWE201_P4_02240361

---
## Output
Notification received on Android device
![alt text](screenshot/Output1.png)
![alt text](screenshot/Output2.png)

---
## Observation

- Android: FCM token retrieved successfully; notifications received in foreground and background on a physical device.
- iOS: APNs setup required an Apple Developer account; notifications received on a real device after APNs key upload.
- Simulator: iOS simulator does not receive remote push notifications; testing performed on physical device.

---

## Problems Encountered
- Incorrect placement of `google-services.json` caused Android not to register for FCM.
- Missing APNs key or incorrect provisioning profile prevented iOS from receiving pushes.
- Emulator limitations: some emulators/simulators do not support push notifications; real devices were needed for end-to-end verification.
- Permission prompts: users need to accept notification permissions; provisional permissions on iOS behave differently.

---

## Conclusion
Push notifications were implemented by configuring platform services (FCM and APNs), integrating notification libraries, requesting runtime permissions, and handling incoming messages in app lifecycle states. Testing confirmed successful delivery on physical devices. The implementation improves app engagement by enabling server-to-device messaging.

---

**References**

- Firebase Cloud Messaging docs: https://firebase.google.com/docs/cloud-messaging
- React Native Firebase messaging: https://rnfirebase.io/messaging/usage
