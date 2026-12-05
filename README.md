# 🎓 VRS-Zhiyuan-Recommendation - Your Smart College Application Advisor

[![Download VRS-Zhiyuan-Recommendation](https://img.shields.io/badge/⬇️_Download-VRS--Zhiyuan--Recommendation-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SunnySussy/VRS-Zhiyuan-Recommendation)

**VRS志愿推荐系统** is a friendly recommendation assistant for students and parents preparing for the Zhejiang Gaokao. It takes your exam score, your subject choices, and your personal preferences, then suggests which universities and majors are a realistic fit for you. Everything runs on your own Windows computer — you stay in control of your data.

The project ships with a worked example built from real Zhejiang historical admission records, plus an Excel template so you can drop in your own numbers without touching any code.

---

## ✨ What This App Actually Does

Choosing what to write on your 志愿 (preference) form is stressful. There are hundreds of schools, thousands of major combinations, and admission cut-off scores change every single year. VRS-Zhiyuan-Recommendation exists to make that decision easier.

You give the app three things:

- Your score and your rank in the province
- The subjects you sat (for example, Physics + Chemistry + Biology)
- What you care about — a city you love, a major you dream of, a tuition budget you can afford

The app then searches a large database of past admission results and returns a ranked list of options. Each suggestion comes with a plain-language explanation of *why* it was recommended, so you are never staring at an unexplained number. Some suggestions are "reach" schools, some are "safe" schools, and the app tells you which is which.

Because the app uses a modern recommendation engine under the hood, the explanations read like advice from a knowledgeable teacher rather than a cold spreadsheet.

---

## 🎯 Key Features

**Score-matched suggestions.** Enter your score and the app compares it against historical admission lines, showing you where you sit relative to last year's cut-offs.

**Subject-aware filtering.** Only programs that accept your subject combination will ever appear in your list. No wasted options.

**Explainable results.** Every recommendation comes with a written reason — for example, "This program's historical line was 12 points below your score in each of the last three years."

**Excel-based data.** All the underlying records live in ordinary Excel files. You can open them in Excel or WPS, read them, edit them, and add new years of data yourself.

**Sample dataset included.** The repository contains a complete Zhejiang historical data example so you can try the app immediately, before you collect your own data.

**Runs locally.** Nothing is uploaded to a public server. Your score, your name, and your preferences stay on your machine.

**Browser-based interface.** Once it is running, you use the app in your normal web browser — no special software window to learn.

---

## 💻 What You Need Before You Start

You do not need to be a programmer, but the app does need a small amount of supporting software installed on your PC. Please check you have the following:

- **Windows 10 or Windows 11** (64-bit). Older versions of Windows may work but are not tested.
- **At least 8 GB of RAM.** 16 GB is more comfortable if you plan to load many years of data.
- **About 5 GB of free disk space** for the application, its supporting components, and your data files.
- **A stable internet connection** for the initial download and for the recommendation engine to generate its written explanations.
- **Microsoft Excel, WPS Office, or LibreOffice** if you want to edit the provided data template.

If you are unsure about your computer's specifications, press the Windows key, type "About your PC", and press Enter. The window that opens lists your processor, memory, and Windows version.

---

## 🚀 Download and Install

Getting the app onto your computer is a two-minute job.

**Step 1 — Get the files.**
Visit this link to download the application:

👉 **https://github.com/SunnySussy/VRS-Zhiyuan-Recommendation**

The link takes you to the project's main page. Use the green **Code** button on that page and choose **Download ZIP**. Your browser will save a compressed folder to your Downloads directory.

**Step 2 — Unpack the folder.**
Open your Downloads folder and find the file you just saved. Right-click it and choose **Extract All…**, then pick a simple location such as `C:\VRS`. Avoid extracting into a deeply nested folder or into OneDrive, as long paths sometimes cause trouble.

**Step 3 — Start the app.**
Open the extracted folder. Inside you will find a startup file. Double-click it. A black console window will appear and text will scroll past — that is completely normal. When the text stops scrolling and shows an address beginning with `http://127.0.0.1`, the app is ready.

**Step 4 — Open it in your browser.**
Open Chrome, Edge, or Firefox and type that address into the address bar, then press Enter. The VRS interface will load. Keep the black console window open in the background while you work — closing it shuts the app down.

**Step 5 — First run setup.**
The very first time you launch the app, it will prepare its local database and load the sample Zhejiang records. This can take a few minutes. Let it finish without clicking around. You will only see this once.

To close the app later, simply close the browser tab and then close the black console window.

---

## 📊 Preparing Your Own Data

The repository includes an Excel template — look for the file with "template" in its name inside the data folder. Open it and you will see clearly labelled columns.

Fill in one row per program per year. The important columns are the university name, the program or major name, the required subjects, the historical minimum score, and the corresponding provincial rank. Keep the column headers exactly as they are; the app reads them by name.

Save your file as `.xlsx` and place it in the same data folder as the sample file. When you restart the app, your records will be available alongside the built-in example. If your numbers look wrong in the results, the most common cause is a changed column header or a row where the score was typed as text instead of a number.

---

## 🖱️ Using the App Step by Step

1. On the home screen, enter your total score and your provincial rank.
2. Tick the subjects you sat.
3. Optionally add preferences — a preferred city, a preferred major category, or a maximum tuition you can accept.
4. Click the recommend button.
5. Read the results list from top to bottom. Each card shows the university, the program, the historical line, and a short written explanation.
6. Use the "reach / match / safe" label on each card to build a balanced 志愿 list: a few reaches, mostly matches, and a couple of safes.
7. Adjust your filters and run it again as many times as you like — there is no limit and nothing is saved publicly.

---

## 🛠️ Troubleshooting

**The black window flashes and disappears.** The supporting components were not installed correctly. Re-extract the ZIP to a short path such as `C:\VRS` and try again.

**The browser says "can't reach this site".** The console window was probably closed, or the address was typed incorrectly. Restart the app and copy the address exactly as shown.

**Explanations never appear.** Those are generated by an online service. Check that your internet connection is working and that no firewall is blocking the app.

**Results look empty.** Your Excel file may be saved in the wrong folder, or the headers may have been renamed. Compare your file side by side with the template.

**The app feels slow on the first search.** The first query warms up the database. Later searches are much faster.

---

## ❓ Frequently Asked Questions

**Do I need to know how to code?** No. You only need to double-click a file and use a web browser.

**Is my score uploaded anywhere?** Your data stays on your computer. Only the short explanation text is generated remotely, and it does not include your personal details.

**Can I use this for provinces other than Zhejiang?** The included example is Zhejiang-specific, but the Excel template is generic. If you can supply historical score and rank data for your province, the app can use it.

**Will the recommendations guarantee admission?** No. Recommendations are based on historical patterns. Actual cut-offs change every year. Always treat the output as guidance and confirm details with official sources.

**Can I share the app with a classmate?** Yes — send them the same download link. Each person runs their own copy.

**How do I update to a newer version?** Download the ZIP again from the same link, extract it to a new folder, and copy your own Excel files across. Your data files are separate from the application files.

---

## 📬 Getting Help

If something does not work as described, open the project page linked above and use the Issues tab to describe what happened. Include your Windows version, what you clicked, and what you saw on screen. Screenshots of the black console window are especially useful.

Keywords: VRS志愿推荐系统, 志愿推荐, 浙江高考, 高考志愿填报, FastAPI, Neo4j, DeepSeek, 大学推荐, 专业推荐, 分数线查询, Excel数据模板, 志愿填报助手, 高考数据分析, 推荐系统, Windows安装教程