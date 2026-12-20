# Firebase Free Auto-Sync Setup (Study IQ Ayurveda)

Yeh guide 5 minute mein free **Firebase Firestore** (Spark Plan — card required nahi) connect karne ke liye hai.

Ek baar setup hone ke baad:
- **Admin phone** par jo bhi naya MCQ, folder/category ya tree move karoge → **auto cloud sync** (koi file upload nahi!).
- **Dusre phones / students** ko login nahi karna padega — internet milte hi naye MCQs apne aap aa jayenge aur phone mein **permanently save** ho jayenge.
- **Offline mode:** Ek baar sync hone ke baad internet band karke bhi **100% offline** chalega.

---

## Step 1: Free Firebase Project banao
1. https://console.firebase.google.com/ open karo → **Add project** → naam do (e.g. `study-iq-ayurveda`) → Google Analytics off kar sakte ho → **Create project**.

## Step 2: Firestore Database chalu karo
1. Left menu → **Build → Firestore Database → Create database**.
2. Location: `asia-south1 (Mumbai)` choose karo (India ke liye fast!).
3. Mode: **Production mode** → **Create**.

## Step 3: Security Rules paste karo (Important!)
Firestore Database → **Rules** tab open karo, sab hata kar yeh paste karo (`YOUR_ADMIN_EMAIL@gmail.com` ki jagah apna email daalo), fir **Publish** dabao:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{collection}/{docId} {
      // Sabhi devices/students bina login ke read kar sakte hain
      allow read: if collection in ['questions', 'library_nodes', 'notes_shlokas'];
      // Add / Edit / Move / Delete sirf Admin email se allow
      allow write: if collection in ['questions', 'library_nodes', 'notes_shlokas']
                   && request.auth != null
                   && request.auth.token.email == 'YOUR_ADMIN_EMAIL@gmail.com';
    }
  }
}
```

## Step 4: Admin Login account banao
1. Left menu → **Build → Authentication → Get started**.
2. **Sign-in method** → **Email/Password** → **Enable** → **Save**.
3. **Users** tab → **Add user** → wahi `YOUR_ADMIN_EMAIL@gmail.com` aur ek strong password set karo.

## Step 5: `apiKey` aur `projectId` nikalo
1. Project Settings (gear icon) → **General** → neeche **Your apps** → `</>` (Web) icon dabao → app nickname daalo → **Register app**.
2. Screen par jo `firebaseConfig` dikhega, usme se `apiKey` aur `projectId` copy kar lo (ya poora snippet copy kar lo).

## Step 6: App mein connect karo (2 tareeke)
- **Tareeka A (Direct in-app):** Nayi APK install karo → **Admin & Backup → Auto Cloud Sync → ⚙️ Firebase Setup** → snippet/JSON paste karke **Save Config** dabao → apna Admin email/password se **Sign In** karo.
  - Purane 66 naye + 84 edited MCQs ek saath cloud par bhejne ke liye **Since ISO** mein `2026-12-19T23:55:15.529Z` daal kar **Push Since Date** dabao (sirf ek baar!).
- **Tareeka B (Sabke APK mein built-in — Recommended):** Apna `apiKey` aur `projectId` `www/firebase-config.js` mein daalne ke baad rebuild karwa lo, taaki students ko kuch paste hi na karna pade! *(Password kabhi kisi ko mat dena aur kabhi repo mein mat daalna.)*
