# ◈ TimeTrack

A clean, dark-themed **HTML/CSS/JS time tracker** — no dependencies, no build tools, no accounts. Just open `index.html` and go.

![TimeTrack Screenshot](https://via.placeholder.com/800x420/141720/5b8cff?text=TimeTrack)

## ✨ Features

- **Start / Stop timer** — track exactly what you're working on
- **Projects** — color-coded project categories with total time summaries
- **Today view** — see all entries logged today at a glance
- **Full log** — browse all entries grouped by date, with filtering by project and date range
- **Reports** — today / week / month totals, per-project breakdown with bar charts, and a 14-day daily bar chart
- **CSV export** — download all your entries as a spreadsheet-ready `.csv`
- **Persistent storage** — everything saved to `localStorage`, survives page refresh
- **Zero dependencies** — pure HTML, CSS, and vanilla JavaScript

## 🚀 Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/time-tracker.git
cd time-tracker
open index.html   # macOS
# or just double-click index.html in your file browser
```

No install step. No `npm install`. No bundler. It just works.

## 📁 File Structure

```
time-tracker/
├── index.html   # App shell & markup
├── style.css    # All styles (CSS variables, dark theme)
├── app.js       # All logic (timer, projects, reports, CSV)
└── README.md
```

## 🧩 How to Use

1. **Type** what you're working on in the description field
2. Optionally **pick a project** from the dropdown
3. Hit **▶ Start** — the clock starts ticking
4. Hit **■ Stop** to save the entry, or **✕ Discard** to throw it away
5. Switch to the **Log** tab to browse history or export CSV
6. Switch to the **Report** tab to see your time breakdown

## 🛠 Customization

All colors are CSS variables in `style.css`:

```css
:root {
  --bg:      #0d0f14;   /* page background */
  --surface: #141720;   /* card background  */
  --accent:  #5b8cff;   /* primary accent   */
  --success: #3ecf6e;   /* stop button      */
  --danger:  #ff5b6e;   /* delete / discard */
}
```

To add more project colors, extend the `DEFAULT_COLORS` array in `app.js`.

## 📄 License

MIT — do whatever you want with it.
