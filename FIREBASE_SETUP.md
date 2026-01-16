# Firebase Setup Guide - Favorites Feature

## Quick Fix: Update Firestore Security Rules

The "Missing or insufficient permissions" error means your Firestore database security rules don't allow client writes to the `favorites` collection.

### Solution: Update Your Firestore Rules

1. **Go to [Firebase Console](https://console.firebase.google.com)**
2. **Select your project** (seproject-916c2)
3. **Navigate to:** Firestore Database → Rules
4. **Replace the rules** with this configuration:

```firestore
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    // Allow users to read/write their own favorites
    match /favorites/{document=**} {
      allow read, create: if request.auth != null && request.auth.uid == request.resource.data.userId;
      allow update, delete: if request.auth != null && request.auth.uid == resource.data.userId;
    }
  }
}
```

5. **Click "Publish"** to save the rules

### What These Rules Mean

- ✅ Authenticated users can create new favorite documents (with their own `userId`)
- ✅ Users can only read/modify their own favorites
- ❌ Unauthenticated users cannot access favorites
- ❌ Users cannot modify other users' favorites

### Verification

After updating the rules, test the favorites feature:

1. Open the Library page
2. Click the **heart icon** on any book
3. Verify the heart fills in with color (now favorited)
4. Click **"My Favorites"** tab to view your saved books
5. Check browser console (F12) for any errors

### Troubleshooting

**Still getting "Missing or insufficient permissions"?**

- Wait 1-2 minutes for the rules to propagate
- Hard refresh the browser (Ctrl+F5 or Cmd+Shift+R)
- Check that you're logged in
- Verify the rules were saved by going back to the Firestore Rules tab

**"My Favorites" shows all books instead of just your favorites?**

- Make sure the security rules are correctly updated
- Check the browser console for error messages
- Verify the `userId` field is being saved correctly

**Need Help?**

- Check the [Firebase Documentation](https://firebase.google.com/docs/firestore/security/start)
- Review error messages in the browser console (F12 → Console tab)
- Make sure your user account is properly authenticated
