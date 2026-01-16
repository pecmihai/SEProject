# Firestore Security Rules - Favorites Fix

## The Problem

Your current favorites rules are missing proper READ logic and the CREATE rule logic needs adjustment. When you try to add a favorite, the write fails because the rules don't properly validate that you own the document you're creating.

## The Solution

Replace your favorites rules with these corrected rules:

```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /articles/{articleId} {
      allow read: if true;
      allow write: if request.auth != null &&
        request.auth.token.email in [
          "mihai.pecican@student.upt.ro",
          "alexandru.trofin@student.upt.ro"
        ];
    }

    match /favorites/{document=**} {
      // Allow users to read only their own favorites
      allow read: if request.auth != null &&
        request.auth.uid == resource.data.userId;

      // Allow users to create new favorites with their own userId
      allow create: if request.auth != null &&
        request.auth.uid == request.resource.data.userId;

      // Allow users to update/delete only their own favorites
      allow update, delete: if request.auth != null &&
        request.auth.uid == resource.data.userId;
    }

    match /books/{bookId} {
      allow read: if true;
    }
  }
}
```

## Key Changes Explained

| Rule              | Before     | After               | Why                                                  |
| ----------------- | ---------- | ------------------- | ---------------------------------------------------- |
| **read**          | ❌ Missing | ✅ Added            | Users need to READ their favorites from the database |
| **create**        | Has logic  | ✅ Improved spacing | Better formatted for clarity                         |
| **update/delete** | ✅ OK      | ✅ Kept same        | These were already correct                           |

## Step-by-Step Fix

1. **Open Firebase Console**
   - Go to https://console.firebase.google.com
   - Select your project (seproject-916c2)
   - Click on **Firestore Database**

2. **Go to Security Rules**
   - Click the **Rules** tab at the top

3. **Paste the Updated Rules**
   - Clear all existing rules
   - Paste the corrected rules from above
   - Click **Publish**

4. **Verify in Your App**
   - Hard refresh: **Ctrl+F5** (Windows) or **Cmd+Shift+R** (Mac)
   - Try to favorite a book - should work now
   - Click "My Favorites" - should show only your saved books

## Debug Checklist

If it still doesn't work, verify:

- [ ] You are **logged in** to the app
- [ ] Your Firebase user UID is being passed correctly
- [ ] The rules were **published** (not just saved)
- [ ] You **hard refreshed** the browser after publishing rules
- [ ] Check browser console (F12) for detailed error messages

## Common Issues & Solutions

### Error: "Missing or insufficient permissions"

- Make sure you're logged in
- Verify the rules were published
- Hard refresh the browser
- Check that `userId` field is being saved in the document

### "My Favorites" shows all books

- Check browser console for read errors
- Verify the read rule has proper formatting
- Make sure userIds match between document and auth

### Heart icon doesn't change color

- Check browser console for write errors
- Verify you're authenticated (check auth-context)
- Make sure the document was actually created in Firestore Console

## Direct Firestore Check

To verify documents are being created:

1. Go to Firestore Database → Data tab
2. Click on **favorites** collection
3. You should see documents with structure:
   ```
   {
     userId: "your-firebase-uid",
     bookId: "book-id",
     title: "Book Title",
     imageUrl: "url",
     authors: [...],
     addedAt: timestamp
   }
   ```

If documents aren't appearing, the write is being blocked by the rules.
