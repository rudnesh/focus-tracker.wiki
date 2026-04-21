# Getting Started

## 1. Hosting on GitHub Pages
1. Go to **Settings** > **Pages**.
2. Select the `main` branch.
3. Your app will be live at `https://<username>.github.io/<repo-name>/`.

## 2. Firebase Configuration
To get the sync working, you must create a Firebase project:
1. Enable **Google Auth** in the Firebase Console.
2. Add `rudnesh.github.io` to the **Authorized Domains**.
3. Create a **Realtime Database** and set the rules to:
   ```json
   {
     "rules": {
       "users": {
         "$uid": {
           ".read": "$uid === auth.uid",
           ".write": "$uid === auth.uid"
         }
       }
     }
   }