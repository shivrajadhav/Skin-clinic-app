# Skin Clinic App

Prescriptions, bills, patient records and before/after photos for the clinic.
Works on phone and computer, and works offline once opened.

## Upload to GitHub and get your app link (one time, about 5 minutes)

1. Sign in at **github.com** and click **New repository**.
   Name it `skin-clinic-app`, choose **Public**, click **Create repository**.
2. Click **uploading an existing file**, drag in **all files and folders from this folder**
   (`index.html`, `manifest.json`, `sw.js`, `.nojekyll`, the `icons` folder), then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Branch** choose `main` and `/ (root)`, then **Save**.
4. Wait 1–2 minutes. Your app link will be:
   `https://YOUR-USERNAME.github.io/skin-clinic-app/`

## Install on an Android phone

1. Open the app link in **Chrome**.
2. Tap the green **Install** bar at the bottom of the screen (or Chrome menu ⋮ → **Install app**).
3. The **Skin Clinic** icon appears on the home screen. It opens full screen like a normal app and works offline.

Camera, photo upload, Print / Save as PDF and WhatsApp sharing all work in the installed app.
Allow **Camera** when Android asks, the first time you take a photo.

iPhone: open the link in Safari, tap Share, then **Add to Home Screen**.

## Installation PIN

The first time the app is opened on a phone it asks for the clinic's **12-digit installation PIN**.
Enter it once. The phone remembers it and never asks again. A new phone, or a phone whose browser data was cleared, asks again.

- Keep the PIN private. Never write it in any file you upload to GitHub.
- After 5 wrong tries the app makes the person wait 30 seconds, and the wait grows with more wrong tries.
- To change the PIN, ask whoever built the app for a new `index.html` and upload it (see "To update the app later" below).

## Editing prescriptions, header and footer

- Open a prescription (Records tab) and tap **Edit prescription** to correct it. It saves over the same prescription.
- Tap **Edit header & footer** to change the clinic name, tagline, doctor, qualification, registration no., phone, address, footer note and OPD places/timings. The prescription updates as you type. The same fields are also in **Settings**.
- Header and footer changes apply to every prescription and bill printed afterwards, including old ones when they are opened again.

## Important

- Patient data and photos are stored **inside the phone/browser**, not on GitHub. Use **Settings → Download backup** regularly.
- **Settings → Download backup** saves patients, prescriptions, bills, medicines and settings. It does **not** include photos.
- **Settings → Download photos** saves all before/after photos in a `.zip` file (in several files if there are very many). Do this regularly too.
- **New phone:** open the app link, enter the installation PIN, then **Restore backup**, then **Restore photos** (choose all the photo files).
- Use the app on the same phone and the same link each time, so the data stays in one place.
- The repository is public, so don't put patient data in any file you upload. The app has none by default.
- To update the app later, upload a new `index.html` to the repository (Add file → Upload files). Installed phones get it on next open when online.
