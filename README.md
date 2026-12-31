# LazyOMR — Multi-Format Edition (A4, Letter & Legal)

**Open-source, offline-first OMR bubble sheet generator and scanner.**

* **Live App (GitHub Pages):** [Open LazyOMR App](https://pythonveloper.github.io/LazyOMR/))
* **Source Code:** [pythonveloper/LazyOMR](https://github.com/pythonveloper/LazyOMR)
* **License:** [MIT License](LICENSE)

LazyOMR is a lightweight Progressive Web App (PWA) that lets teachers and educators create printable MCQ answer sheets, scan them with a smartphone camera, and score them entirely offline—with no backend, no ads, and complete data privacy.

---

## App Preview

| Home & Exam Setup | Paper Size & Sheet Preview | On-Device Scanning |
| :---: | :---: | :---: |
| ![Home Screen](./screenshots/screenshot-n-1.jpg) | ![Sheet Preview](./screenshots/screenshot-n-2.jpg) | ![Scanning Results](./screenshots/screenshot-n-3.jpg) |

---

## What's New in This Edition

This fork enhances the original LazyOMR with practical features tailored for regional printing standards and true offline reliability:

* **Multi-Size Paper Support:** Print answer sheets directly in **Letter (Carta)**, **Legal (Oficio)**, or **A4** formats without manual scaling headaches.
* **True Offline Operation:** Bundles a local copy of `OpenCV.js` and updates the Service Worker cache so sheet detection and scoring work reliably with zero internet connection.
* **Calibrated Scanner Geometry:** Preserves the exact A4 optical recognition layout across all paper sizes so camera detection remains fast and accurate.

---

## Key Features

| Feature | Description |
| :--- | :--- |
| **Sheet Generator** | Create customizable bubble sheets for up to **50 multiple-choice questions**. |
| **Paper Selector** | Choose between **Letter (Carta)**, **A4**, and **Legal (Oficio)** in the print preview. |
| **On-Device Scanning** | Automatically detects corner markers, aligns perspective, and grades sheets via camera or photo upload. |
| **100% Private & Local** | Exams, answer keys, and student scores stay stored locally in your browser; photos are discarded immediately after scoring. |
| **CSV Export** | Export graded class results to `.csv` with one tap for easy spreadsheet import. |

---

## How to Use

1. **Open the App:** Visit **[pythonveloper.github.io/LazyOMR](https://pythonveloper.github.io/LazyOMR/)** on your smartphone or desktop browser.
2. **Install as PWA (Recommended):** Open your browser menu (`⋮`) and tap **Install App** or **Add to Home Screen** for full-screen offline access.
3. **Configure Institute:** Go to **Settings** to set your school or institution name and adjust bubble darkness thresholds if needed.
4. **Create & Print Exam:**
   * Tap **New exam**, enter the title, date, and question count (up to 50), and set the answer key.
   * Tap **Generate printable sheet**, select **Letter**, **A4**, or **Legal**, and print at **100% scale** (disable *"Fit to page"*).
   * Tap **Save exam**.
5. **Scan & Grade:**
   * Tap **Start scan**, select your exam, and point your camera at the completed answer sheet in good lighting.
   * Confirm the detected score, enter the student's name or ID, and tap **Save result**.
   * When finished, tap **Export CSV** to download all grades.

---

## Scanning Tips for Best Accuracy

* Use even lighting and avoid harsh shadows or glare over the four corner markers.
* Keep the entire sheet flat and visible inside the camera frame.
* Instruct students to fill bubbles completely with dark pen or pencil.

---

## Credits & License

This project is a modified version of **[LazyOMR]([https://github.com](https://github.com/Dilshan-H/LazyOMR)**, originally created by **Dilshan-H**.

* **Modifications by Edgar Díaz (`pythonveloper`):** Added Letter/Legal paper size selector, local `OpenCV.js` bundling, and updated PWA offline caching.
* **License:** Distributed under the **MIT License**. See the [`LICENSE`](LICENSE) file for full details.
