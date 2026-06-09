# KB Gap Finder

This is a simple web-based tool built with Python and Flask. It helps support teams save time by automatically finding "gaps" in their documentation. 

The app reads a list of closed support tickets from a CSV file, groups similar customer complaints together, and checks a local folder to see if there is already a Knowledge Base (KB) article written for that issue. If an article is missing, it uses the Gemini AI API to automatically draft a new troubleshooting guide in Markdown format.

## Architecture Overview

The project is split into four simple files to keep the code organized and clean:

* **`app.py`:** Controls the website. It handles the web pages, file uploads, and buttons.
* **`db.py`:** Manages the data directories. It automatically creates sample support tickets and a sample KB article so you can test the app immediately.
* **`ai_engine.py`:** Does the heavy lifting. It handles the text matching, groups the similar tickets together, and talks to the Gemini API to write the missing documentation.
* **`templates/index.html`:** The HTML file that builds the clean user interface dashboard.

  ## Folder Structure

The project uses a clean, modular layout to keep data files, web pages, and core code separated:

```text
KB/
│
├── .gitignore             # Tells Git which files to ignore (like temp files or API keys)
├── README.md              # Documentation and instructions for the project
├── requirements.txt       # List of Python libraries needed to run the app
│
├── app.py                 # Main backend application file (handles web pages and routing)
├── db.py                  # Database layer (handles local file paths and mock data setup)
├── ai_engine.py           # Core AI pipeline (handles embedding, clustering, and Gemini integration)
│
├── mock_data/             # Local data directory
│   ├── tickets.csv        # The target support tickets data file being analyzed
│   └── existing_kb/       # Folder where your Markdown (.md) articles live and are written
│       └── password_reset.md
│
└── templates/             # Frontend design directory
    └── index.html         # The HTML dashboard interface for the browser

## Setup Instructions

### 1. Install Python and Libraries
Make sure you have Python installed on your computer. Open your terminal inside your project folder and install the required dependencies:

```bash
pip install -r requirements.txt

### Run Instructions

1. **Start the App:** Open your terminal inside your project folder and start the local server by typing:
   ```bash
   python app.py

#### Assumptions and Limitations
Make sure your uploaded CSV file should consists of title and description so the project knows where to read the input.
The project stores the data in local computer's memory while calculating matches.

## Sample Input and Output

### **Sample Input**
The system processes two types of input data from your local folders:

1. **Support Tickets CSV (`mock_data/tickets.csv`):** A flat dataset containing historical user complaints.
```csv
title,description
Bluetooth connection drops,My wireless headphones keep disconnecting every 5 minutes from my laptop.
Cannot pair bluetooth mouse,The office wireless mouse won't enter pairing mode and isn't showing up in settings.
Xerox printer is offline,The main printer on floor 2 is showing an offline status error code.
Paper jam in tray 2,Every time I try to print double-sided pages the paper jams up in tray 2.

# Fixes for Bluetooth Pairing and Connection Drops/**Ouput**

## Problem Description
Users are reporting recurring drops with wireless headphones disconnecting frequently from laptops, alongside office mice failing to enter pairing mode or show up in the OS connection utility.

## Recommended Resolution Steps
1. **Power Cycle:** Turn the Bluetooth device off and back on again.
2. **Clear Cache:** Open system Bluetooth settings, find the glitched device profile, click "Forget Device", and re-initiate the pairing workflow.
3. **Driver Updates:** Ensure your machine operating system and wireless card network drivers are updated to the latest vendor version.

## Future Enhancements

* **Dynamic Clustering (DBSCAN/HDBSCAN):** Replace the fixed 3-group K-Means algorithm with a smarter density-based algorithm. This will allow the system to automatically discover the exact number of issue categories without needing a hardcoded number.
* **Vector Database Integration:** Migrate from in-memory array matching to a formal vector database (like ChromaDB, Qdrant, or FAISS). This will allow the application to instantly scale and search through thousands of existing Knowledge Base documents without running out of RAM.
* **Human-in-the-Loop Approval:** Add an interactive review screen where a team lead can read the AI-drafted Markdown file, edit it directly in the web UI, and hit an "Approve & Publish" button before it saves permanently.
* **Support for Multiple Formats:** Expand the input pipeline to read tickets directly from support desks (like Jira, Zendesk, or HubSpot APIs) instead of relying only on manual CSV spreadsheet uploads.
* **Analytics Dashboard:** Build visual charts on the frontend dashboard to track metrics over time, such as the total percentage of support tickets successfully covered by existing documentation versus newly discovered gaps.
