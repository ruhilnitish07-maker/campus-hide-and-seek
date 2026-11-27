# Campus Hide & Seek

A real-life hide-and-seek game for university students, played from the phone browser. Players join a room with a 4-letter code, get secretly assigned as hiders or seekers, and prove every catch with a QR code, GPS proximity or a photo.

**Live:** [campushiders.netlify.app](https://campushiders.netlify.app)

## Features

- **Rooms:** create a room and share the 4-letter code (up to 30 players per room)
- **Two modes:** *Infection* (a found hider becomes a seeker) and *Classic* (a found hider is out)
- **Rotating QR catch:** each hider has a QR code and a 4-digit code that change every 20 seconds; seekers scan it with the camera or type the code
- **GPS radar:** hiders and seekers within 10 m of each other get an alert, and a live radar shows who is nearby
- **Sonar ping:** a seeker can reveal hider locations once every 5 minutes, and hiders get warned
- **Photo proof:** if a hider refuses to show the QR, the seeker sends a photo and everyone in the room votes if it is real
- **Scoring and badges:** points for finds, photo catches and surviving, plus Bronze, Silver and Gold badges for wins
- **Accounts and history:** optional email login (Firebase Authentication) that keeps stats and game history across devices; guests are stored on the phone
- **Admin page:** open `/#admin` to create rooms, start rounds, see who is online and review photo proofs
- **3D background:** floating shapes built with three.js, which can be turned off

## Tech stack

| Part | Technology |
| --- | --- |
| App | HTML, CSS and vanilla JavaScript in a single `index.html` |
| Realtime data | Firebase Realtime Database (REST API) |
| Login | Firebase Authentication (email and password) |
| QR code | qrcode-generator (create) and jsQR (scan) |
| 3D effects | three.js |
| Location and camera | Browser Geolocation and MediaDevices APIs |

## Run it

With no setup the game opens in **demo mode**, where rooms live in the browser's local storage, so it only works between tabs on one device.

To let other phones join:

1. Create a Firebase project and add a **Realtime Database**.
2. Open `index.html` and fill in the setup block at the top of the script:
   - `FIREBASE_URL`: your database URL, for example `https://my-game-default-rtdb.firebaseio.com`
   - `FIREBASE_API_KEY`: the Web API key from Firebase project settings (needed for login; leave empty for guest-only mode)
   - `ADMIN_HASH`: the SHA-256 hash of your admin password, for example `echo -n "your-password" | sha256sum`
3. Set your database security rules, and turn on Email/Password sign-in if you want login.
4. Host the file anywhere static (Netlify, GitHub Pages) over HTTPS. HTTPS is required for the camera and GPS.

The repository version has these three values left empty on purpose, so no keys or password hashes are published.

## Author

Nitish Ruhal — BTech CSE (AI & ML), IILM University, Gurugram · [GitHub](https://github.com/ruhilnitish07-maker) · [Website](https://aboutnitish.netlify.app)
