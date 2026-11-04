Welcome to the forest_tracker wiki!

# 🌳 Forest Bud

**Forest Bud** is a lightweight, productivity-boosting Chrome Extension (Manifest V3) designed to help you organize tasks, run uninterrupted focus sessions, and visualize your daily progress. Each completed session plants a tree in your dynamic, adaptive grid forest and logs your focus statistics with synchronized color-coded charts.

---

## ✨ Features

- **📋 Task & Goal Management:**
  - Create and manage focus tasks/goals.
  - Set active tasks with a single click.
  - Deterministic color palette automatically codes each task across the task list, 12-hour donut chart, and daily bar graph.

- **⏱️ Persistent Focus Timer:**
  - Configurable focus duration (1 to 180 minutes).
  - Background service worker integration using `chrome.alarms` to ensure sessions remain accurate even if Chrome restarts or the popup closes.
  - Dedicated standalone alert window when a focus session concludes.

- **🌲 Adaptive Growing Forest:**
  - Automatically expanding grid matrix that scales dynamically as you complete more sessions ($1\times2 \to 2\times2 \to 3\times3 \to N\times N$).
  - Random tree artwork variations with custom duration badges and task tooltips.
  - One-click forest reset option.

- **📊 Daily Progress & Visual Analytics (Chart.js):**
  - **12-Hour Focus Budget (Donut Chart):** Shows the exact time breakdown spent across different goals today compared against a 12-hour focus budget.
  - **Daily Tree Breakdown (Stacked Bar Chart):** Visualizes your consistency and trees planted per goal over time with a clean design.

---

## 📁 File Structure

```text
forest-bud/
├── manifest.json         # Extension manifest (MV3) configuration
├── background.js         # Service worker handling persistent timer alarms & alerts
├── popup.html            # Main popup UI containing the 4 tabs and chart canvases
├── popup.js              # UI controller, timer syncing, and Chart.js integration
├── styles.css            # Extension styling, grid layouts, badges, and tooltips
├── chart.umd.min.js      # Local Chart.js UMD bundle (MV3 CSP compliant)
├── icon.png              # Extension toolbar and store icon
└── trees/                # Tree artwork folder
    ├── tree1.png
    ├── tree2.png
    ├── tree3.png
    ├── tree4.png
    ├── tree5.png
    └── tree6.png
```

---

## 🚀 Installation & Setup

1. **Clone or Download** this repository to a folder on your computer.
2. Ensure you have downloaded [`chart.umd.min.js`](https://cdn.jsdelivr.net/npm/chart.js/dist/chart.umd.min.js) and placed it in the extension root directory.
3. Open Google Chrome and navigate to:
   ```text
   chrome://extensions/
   ```
4. Enable **Developer mode** using the toggle in the top-right corner.
5. Click **Load unpacked** in the top-left corner.
6. Select the folder containing your `manifest.json`.
7. Pin **Forest Bud** to your toolbar for easy access!

---

## 🛠️ Tech Stack & Permissions

- **Platform:** Chrome Extension Manifest V3
- **Languages:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Charting Engine:** [Chart.js](https://www.chartjs.org/) (Local UMD bundle)
- **Permissions:**
  - `storage`: Preserves tasks, timer states, and planted trees locally.
  - `alarms`: Schedules persistent timer completions across browser sessions.
  - `windows`: Spawns focus-completion alert windows.

---

## 🧪 Testing Stats (Quick Ingestion)

To view historical charts immediately without waiting multiple days:
1. Right-click inside the popup window and select **Inspect**.
2. Go to the **Console** tab and run:

```javascript
const sampleTasks = ['Coding Feature A', 'Writing Documentation', 'Bug Fixing', 'Reviewing PRs'];
const mockTrees = [];

for (let i = 4; i >= 0; i--) {
  const d = new Date();
  d.setDate(d.getDate() - i);
  const dateStr = d.toISOString().split('T')[0];
  const count = Math.floor(Math.random() * 4) + 2;

  for (let j = 0; j < count; j++) {
    mockTrees.push({
      img: `trees/tree${Math.floor(Math.random() * 6) + 1}.png`,
      task: sampleTasks[Math.floor(Math.random() * sampleTasks.length)],
      duration: [15, 25, 45, 60][Math.floor(Math.random() * 4)],
      date: dateStr
    });
  }
}

chrome.storage.local.set({
  treesPlanted: mockTrees.length,
  treeObjects: mockTrees
}, () => console.log('Mock historical trees injected!'));
```
