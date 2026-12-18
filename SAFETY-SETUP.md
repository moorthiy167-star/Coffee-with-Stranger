# Coffee With Stranger: safety update, setup notes

## 1. Put the new file on your website (5 minutes)

1. Open your GitHub repository for the website.
2. Click **Add file**, then **Upload files**.
3. Drag the new `index.html` into the box. It replaces the old one (keep your old file safe somewhere first).
4. Click **Commit changes**. Wait 1 to 2 minutes, then open your site and refresh.

## 2. What is new in the website

- **Report or block** under every person in My matches. Blocked people never see each other again, and a planned meetup with them is cancelled.
- **I need help** and **Share with a friend** on every confirmed meetup, plus a short "Before you go" safety checklist.
- **Admin page** (open `#admin`): a new **Safety reports** section. You can pause a member (they stop seeing and being shown in matches, their meetups are cancelled), reinstate them, or mark a report handled. A **Pause** button is also on every member in the Members list.
- **Terms, Privacy Policy, Safety section and FAQ** updated to describe all of this.
- **Optional SMS code check** for phone numbers (switched OFF until you turn it on, see section 4).

## 3. Firestore rules (do this once)

Reports are saved in a new Firestore collection called `reports`. Anyone must be able to send a report, but only you may read it.

In Firebase Console go to **Firestore Database**, then **Rules**. Add this block inside your existing rules, next to the other `match` blocks. Do not delete your other rules.

```
function isAdmin() {
  return request.auth != null && request.auth.uid == 'uBVoyGcGxycBffmaLdSlGwPVykw1';
}

match /reports/{id} {
  allow create: if true;
  allow read, update, delete: if isAdmin();
}
```

Also look at your rules for `contacts` (phone numbers and emails), `notifs` and `requests`. They should be readable by you only:

- `contacts`: `allow create, update: if true;` and `allow read: if isAdmin();`
- `notifs`: `allow read, write: if isAdmin();`
- `requests`: `allow create: if true;` and `allow read, update, delete: if isAdmin();`

If your rules already look like this, leave them. After any change, register a test member and open the admin page to make sure everything still works.

If reports cannot be saved, the website tells the member and offers to send the report on WhatsApp instead, so nothing is lost.

## 4. Turn on the SMS code check (optional, do it carefully)

This makes every member confirm their phone number with a 6-digit SMS code when they register or sign in. It stops people using someone else's number.

1. Firebase Console, **Authentication**, **Sign-in method**, turn on **Phone**.
2. **Authentication**, **Settings**, **Authorized domains**: add `moorthiy167-star.github.io` (and your own domain later).
3. Sending real SMS to Indian numbers may need the Firebase **Blaze (pay as you go)** plan. Check the current pricing before you switch it on.
4. In Authentication, Phone, add a **test phone number** and try the whole flow with it first.
5. Only then open `index.html`, find `otpRequired: false` near the top of the script, and change it to `otpRequired: true`. Upload the file again.

Do not set it to `true` before steps 1 to 4 are done. Until Phone sign-in works in Firebase, nobody could register.

## 5. Things this update does NOT fix (please read)

- **The checks run in the browser.** The SMS code stops normal misuse, but a technical person who talks to Firestore directly could bypass it. Real protection needs member accounts tied to Firebase sign-in and stricter Firestore rules. That is a bigger change that I would do step by step, and test against your Firebase project.
- **Member profiles are readable by every visitor.** The website loads the whole `users` collection so it can match people, which includes names, ages and the "about" text (not phone numbers or emails). Moving matching to a server fixes this.
- **The café desk key is not private.** It is stored in the `cafes` data, which every visitor can read. The "Verify without code" button also lets café staff skip the code.
- **There is no ID check.** The Terms already say we do not do police verification. I recommend not collecting Aadhaar or other ID yourself.
