# PhotoAdda — Smart Photo Finder

A browser-based PhotoAdda prototype with:
- Event-wise photo collections
- Bulk photo upload and local IndexedDB storage
- Search by photo filename and event
- Photo gallery with downloads
- Optional selfie-based face matching using face-api.js (runs in the browser)

## Run it

**Option 1 — easiest (Python installed):**
1. Extract the ZIP.
2. Open a terminal inside the `PhotoAdda` folder.
3. Run: `python -m http.server 8000`
4. Open: http://localhost:8000

**Option 2 — VS Code:** Open the folder, install the Live Server extension, right-click `index.html`, and choose **Open with Live Server**.

Face matching downloads face-api.js and its model weights from public CDNs the first time it is used, so an internet connection is required for that feature. Camera capture is not included; upload a selfie instead. The gallery and uploaded images are stored in the current browser on the current device using IndexedDB. Clearing browser site data will remove them.

## Important implementation notes
- This is a runnable frontend prototype, not a deployed multi-user service.
- Face matching is approximate and should not be treated as identity verification. Results depend on image quality, lighting, pose and the model.
- There is no server-side authentication, cloud sync, or shared database. For a production deployment, add a secure backend, access controls, consent and retention policies, and scalable image storage.
- Your project synopsis names HTML, CSS, JavaScript, Java/Spring Boot and React; the longer report describes React, Tailwind CSS, Node.js/Express and browser-based face-api.js. This starter is intentionally kept dependency-light (HTML/CSS/JS) so it can be run immediately without installing a build tool.
