# Minimal GPA Calculator

A minimal, progressive-disclosure Semester GPA Calculator built with HTML5, CSS3, Vanilla JavaScript, and LocalStorage.

**Live Demo:** https://gpa-calculator-theta-roan.vercel.app/

## Files

- `index.html` — Three-stage semantic UI (`Semester Setup`, `Enter Subject Marks`, `Results Page`) and hidden global grading settings dialog.
- `style.css` — Dark obsidian styling inspired by Linear, Vercel, and Apple design principles.
- `script.js` — Reusable validation, marks conversion, grading, backlog detection, SGPA calculation functions, and UI state controller with LocalStorage persistence.

## Workflow

1. **Semester Setup**: Enter semester number, total number of subjects, total semester credits, and GPA scale (default `10`).
2. **Enter Subject Marks**: Enter `Marks Obtained / Maximum Marks` independently for `Internals`, `Mid-Semester`, and `End-Semester`. Total converted marks update live, subject cards can be added/removed/renamed, and per-subject adjustment settings (ratios, passing thresholds, and optional custom final weightages) remain hidden behind the sliders icon until opened.
3. **Results Page**: Displays the calculated SGPA, semester summary, subject-wise results table, and an expandable **View Calculation Breakdown** showing exact formula substitutions and any component-level backlog shortfalls.

## Calculation Formulas

- **Converted Marks**: `(Obtained Marks / Actual Maximum Marks) × Configured Ratio`
- **Final Subject Percentage (Default)**: `(Total Converted Marks / Total Configured Ratio) × 100`
- **Final Subject Percentage (Custom Weightage)**: `Sum of [(Obtained Marks / Actual Maximum Marks) × Component Percentage Weightage]` (raw converted total is retained independently)
- **SGPA**: `Sum of (Grade Point × Subject Credits) / Total Semester Credits` (subjects with backlogs are assigned `0` grade points while keeping their credits in the denominator)

*Note: The default 10-point grading system is illustrative and may differ from university regulations. Use the top-right settings icon to customize the grading table.*

## Running Locally

Open `index.html` directly in a browser or serve the folder over HTTP:

```bash
python3 -m http.server 8000
```
