# 🩺 CareChart

An offline point-of-care charting demo for long-term care, built by a CNA who works the floor. 💜 It's one HTML file: open it in any browser, no internet, no install, no server. Everything you chart saves in that browser.

### ▶️ **[Open the live demo](https://x64cal.github.io/carechart/)**

> ⚠️ **Demo only.** Every resident in here is a placeholder (John Doe, Jane Doe, and so on). Don't enter real resident information. This isn't a medical record system and isn't HIPAA compliant.

---

## ✨ What it does

- 🏥 **Unit census**: residents by room, flagged for code status, fall risk, no BM in 3+ days, skin issues, behaviors, and thickened liquids.
- 📋 **Needs attention this shift**: who's due for a turn, a NOC round, fluids, or a bowel check.
- ➕ **Check in a resident**: full admission form with diagnoses, allergies, code status, diet and liquid consistency, aids, emergency contact, mobility, wheelchair, therapy orders, precautions, and preferences.
- 🧍 **ADLs & transfers** on the Section GG scale (06 Independent → 01 Dependent, plus refused and not attempted): eating, oral and personal hygiene, upper and lower body dressing, footwear, bed mobility, chair/bed-to-chair, toilet, tub, and car transfers, walking, picking up an object, and wheeling 50 and 150 feet.
- 🚽 **Bowel & bladder**: Bristol stool type, size, continence, voids, urine color, days since last BM, and a 7-day chart.
- 🩹 **Skin & turning**: skin checks with location and blanching, plus a q2h turn log that flags overdue turns.
- 🍽️ **Meals & vitals**: meal %, fluids in mL, vital signs with pain 0 to 10, and weights.
- 🧠 **Behavior & mood**: behaviors seen, interventions tried, and whether they worked, with a 7-day summary.
- 🏃 **Therapy & limits**: PT, OT, and speech sessions vs. ordered frequency, weight-bearing status, precautions, and special limits.
- ♿ **Wheelchair & walking**: chair type, cushion, footrests, anti-tippers, self-propelling, and how far they can go.
- 🌙 **NOC rounds, shift notes**, staff initials on every entry, print, export/import, and a reset button.

## 🚀 Run it

1. ✅ Use the hosted demo: [x64cal.github.io/carechart](https://x64cal.github.io/carechart/)
2. 💻 Or download `index.html` and double-click it. Works fully offline.

## 🛠️ Tech

Plain HTML, CSS, and JavaScript in one file. Data lives in the browser's local storage. No framework, no tracking, no network calls.

## 📄 License

MIT. See [LICENSE](LICENSE). Built by Calvin Spear, CNA. ⚕️💻
