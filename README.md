# Mother of Pearl – Digital Wedding Invitation

A digital wedding invitation web app inspired by the **Mother of Pearl** theme (Alessia & Matteo · Lake Como Wedding).

## ✨ Features

- **Interactive Wax-Seal Envelope**:
  - Animated envelope opening on click
  - Pearlescent ginkgo leaf and wax-seal aesthetic
- **Background Music**:
  - Romantic acoustic soundtrack (`Until We're Gone`)
  - Floating play/pause mute control button
- **Hero & Invitation Card**:
  - Bride & Groom: *Alessia & Matteo*
  - Date & Destination: *12 September 2027 · Lake Como, Italy*
  - Embossed ivory floral styling with Cormorant Garamond & Jost typography
- **Live Countdown Timer**:
  - Real-time countdown for Days, Hours, Minutes, and Seconds
- **Interactive Scratch Card**:
  - Scratch with mouse or touch to reveal the couple photo underneath
- **Wedding Itinerary & Timeline**:
  - Welcome Dinner
  - Lakeside Ceremony
  - Cocktail Reception
  - Dinner under the stars
  - Dancing party
- **Dress Code Guide**:
  - "Dress beautifully, feel comfortable"
  - Color palette swatches and formal attire illustrations
- **Where to Stay & Getting There**:
  - Recommended hotels (Hotel Bellagio Lago di Como, etc.)
  - Lake Como boat tour and shuttle schedule details
- **Wedding Registry / Gift**:
  - Thoughtful note and bank details with easy copy button
- **Interactive RSVP**:
  - Open/closed envelope animation
  - Guest RSVP form (Attending Yes/No, Guest count, Dietary preferences, Personal message)
  - Animated RSVP confirmation celebration
- **Offline / Local Ready**:
  - 100% self-contained with all 44 local media assets (MP4 video, MP3 audio, fonts, WebP, PNG illustrations)

---

## 🚀 How to Run Locally

### Option 1: Using Node.js (Recommended)
```bash
# Run with Node.js built-in server (zero external dependencies required)
npm start
# OR
node server.js
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### Option 2: Using Python
```bash
python -m http.server 3000
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### Option 3: Using VS Code Live Server
Right-click on `index.html` and choose **"Open with Live Server"**.

---

## 📁 Project Structure

```
├── index.html              # Main HTML entry point
├── server.js               # Node.js streaming HTTP server with range support
├── package.json            # Project manifest & npm scripts
├── assets/                 # Compiled CSS, JS bundle, and local frames
├── __l5e/assets-v1/        # Audio, video animations, fonts, and illustrations
├── public/                 # Static assets mirror
└── README.md               # Documentation
```
