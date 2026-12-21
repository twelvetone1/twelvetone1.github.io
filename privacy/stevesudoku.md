---
title: Steve Sudoku — Privacy Policy
---

# Privacy Policy for Steve Sudoku

Last updated: December 21, 2026

Steve Sudoku is a Sudoku app for Android, with a companion web app, developed by Steven Kahn ("I").

## What the app accesses

- **Your screenshots.** With your permission, the app looks for the newest screenshot on your
  phone so it can import a puzzle from it. The screenshot is read on the phone. The app asks
  before deleting it.
- **Your sign-in, only if you sign in.** Cloud sync uses an existing email-and-password account
  in Google Firebase. The app can't create accounts.
- **An Anthropic API key, only if you enter one.** It's stored only on your phone, isn't included
  in backups, and is sent only to Anthropic (`api.anthropic.com`), with each request described
  below.

## What the app sends, and to whom

- **Google Firebase, when you're signed in.** The game in progress, its moves and your score
  history are stored in Google Cloud Firestore under your account, so the same game continues
  on your other devices.
- **Anthropic, only when a scan fails and you've entered a key.** If a screenshot can't be read
  on the phone, the cropped image of the puzzle is sent to Anthropic's API to be read.
- **Google ML Kit.** Text recognition runs on the phone through Google Play services. ML Kit
  may send Google usage and performance diagnostics; it doesn't send your images.
- **Nothing is sent to me.** The app has no advertising, analytics or crash reporting of its own.
- All network traffic is encrypted in transit (HTTPS).

## What stays on your phone

- **Scan recordings.** The app keeps a record of the 20 most recent scans: what was read and
  how. For a scan that failed, it also keeps the screenshot and the cropped image. They leave
  your phone only if you tap **Share diagnostics** in **Settings → Diagnostics** and choose
  where to send them.
- **Backups.** **Backup & Restore** writes a ZIP file only where you choose. It contains your
  score history and settings, not your API key.

## Data retention and deletion

- Signing out stops syncing. To have your synced game and scores deleted from Firebase, contact
  me at the address below.
- Uninstalling the app deletes everything it kept on your phone.

## Children

- The app is not directed at children under 13.

## Changes and contact

- Changes to this policy are posted at this address.
- Questions: kskahn@gmail.com
