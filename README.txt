FATHER'S DAILY CARE - ANDROID PWA STARTER
==========================================

WHAT THIS IS
A first working, mobile-friendly caregiver tracker for:
- Medication list, scheduled times, and daily given/undo tracking
- Meal and fluid records
- Ankle pain, swelling, skin and mobility observations
- Home safety checklist
- Daily caregiver notes
- JSON backup/restore and printing

IMPORTANT LIMITATIONS
- Data is stored in this browser on this device. It is not automatically synced.
- This starter does not send medication notifications or contact emergency services.
- It does not determine medication doses or safe ankle activity.
- Enter medication and weight-bearing details only from the current discharge paperwork
  or direct instructions from the treating clinician.
- Export backups and keep them private because they may contain health information.

HOW TO INSTALL ON ANDROID
A Progressive Web App must be served from an HTTPS website (or localhost) to install.
1. Upload the contents of this folder to an HTTPS web host.
2. Open the website in Chrome on the Android phone.
3. Open Chrome's menu and choose "Install app" or "Add to Home screen".
4. Follow the prompts. The app should then have its own icon.

For testing on a computer, open index.html. Some install/offline features require HTTPS.

GOOGLE SITES PHASE
Google Sites can host a companion information page and embed a web app, but it is not
itself a full database/app platform. For shared records across phone and website, the
next phase should use a controlled backend such as AppSheet with Google Sheets, or a
secured custom web app. We should decide who needs access before putting health details
in a shared cloud system.
