
# Aircraft Maintenance Delay Tracker
I built this Flask and SQLite application for my Northeastern University INFO5001 capstone. Drawing on my aviation maintenance and safety experience, I designed it to help users identify recurring delay causes, review delay trends and costs, and track the status of root cause investigations.

# Aircraft Maintenance Delay Tracker — Final Milestone

**Course:** INFO5001 — Application Modeling and Design, Fall 2026

**University:** Northeastern University, Vancouver
**Developer:** Hulya Sevik

## 1. Project overview

This Flask and SQLite application helps maintenance and quality management teams analyze aircraft maintenance delays, financial impact and root cause investigation results. All records, costs and investigation outcomes are fictional and intended for educational purposes.

The application addresses four business questions:

1. How do monthly average and median maintenance delays change over time?
2. What is the operational trend and financial impact of maintenance delays?
3. Which ATA chapters, technical areas and maintenance types contribute to delays and costs?
4. Which delay causes and confirmed root causes contribute most to delays, and where should corrective actions be prioritized?

## 2. Installation and startup

Requirements: Python 3, Flask and pandas. SQLite is included with Python. Chart.js 4.4.9 and its MIT licence are included under `static/vendor/`; no Node.js installation or external chart CDN is required.