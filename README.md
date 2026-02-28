# Mode Architecture Pro | Master Edition

**[Try It Now](https://jaizzer.github.io/mode-mastery-engine/)**

**Mode Architecture Pro** is a high-performance training tool designed for musicians and composers to master the relationship between parent scales (Major and Natural Minor) and their derivative modes. It focuses on speed, accuracy, and mental visualization.

<img src="Demo.png" width="500"/>    

---

## 🚀 Core Features

- **Dual-Parent Support:** Practice modes derived from both the **Major Scale** (Ionian through Locrian) and the **Natural Minor Scale**.
- **Adaptive Grid System:** Interactive selection for both the correct pitch and the correct mode name.
- **Dynamic Settings Drawer:**
    - **Root Control:** Lock to a specific key or practice with randomized roots.
    - **Accidental Preferences:** Choose between Flats (♭), Sharps (#), or Enharmonic (F#/G♭) naming conventions.
    - **Degree Filtering:** Isolate specific modes (e.g., practice only "dark" modes like Phrygian and Locrian).
- **High-Stakes Timers:**
    - **Question Timer:** Customizable countdown per question to build "at-a-glance" recognition.
    - **Session Timer:** Set a total practice duration (e.g., a 5-minute sprint).
- **Persistent State:** All settings (timers, filters, and preferences) are automatically saved to **Local Storage**, so the app stays configured exactly how you like it across browser reloads.
- **Visual Feedback:** Professional glassmorphism UI with "Glow Indicators" for correct (Green) and incorrect (Red) answers.

---

## 🎹 How to Use

1.  **Configure:** Open the **☰ Settings** drawer to set your preferred Parent Scale, Root Key, and Timers.
2.  **Identify:** Look at the challenge (e.g., *"The 3rd mode of Eb Major Parent?"*).
3.  **Select Note:** Tap the correct note on the first grid (e.g., **G**).
4.  **Select Mode:** Tap the correct mode name on the second grid (e.g., **Phrygian**).
5.  **Score:** Points are awarded for accuracy. If you miss a part of the answer, your streak resets, providing immediate feedback for correction.

---

## 🛠 Technical Overview

- **Stack:** Vanilla JavaScript (ES6+), HTML5, and CSS3.
- **Layout:** Responsive CSS Grid layout optimized for Desktop and Mobile devices.
- **Persistence:** Utilizes the `localStorage` API for seamless state management.
- **Performance:** CSS transforms and keyframes for hardware-accelerated UI feedback.

---

## 📦 Installation

This is a portable, single-file application. No build steps or dependencies are required.

1.  Save the code as `index.html`.
2.  Open the file in any modern web browser.

> **Note:** For the best visual experience, use a browser that supports `backdrop-filter` (Chrome, Safari, Edge).

---

## ⚖️ Theory Logic

The app uses the following interval sets for calculation:

| Parent Type | Interval Pattern (Semitones) |
| :--- | :--- |
| **Major** | 0, 2, 4, 5, 7, 9, 11 |
| **Minor** | 0, 2, 3, 5, 7, 8, 10 |

*Created for musicians who want to stop thinking and start knowing.*