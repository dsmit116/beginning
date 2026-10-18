# Patient Care Record (PCR) Logic System

This repository hosts a web-based Patient Care Record system designed to streamline clinical intake and neurological assessment. The application provides a secure interface for healthcare providers to capture patient demographics and automatically calculate the Glasgow Coma Scale (GCS) to categorize injury severity.

---

## Features

- **Provider Dashboard:** A centralized landing page for navigating between patient records and the intake module.
- **Secure Authentication:** Login/Logout functionality to protect sensitive patient data.
- **Dynamic Intake Form:** A structured HTML5/CSS3 interface for collecting personal information and clinical data.
- **GCS Logic Engine:** Automated calculation of GCS scores (3–15) with built-in validation to reject out-of-range inputs.
- **Severity Categorization:** Logic-driven categorization of neurological status (Severe, Moderate, or Mild).
- **Persistent Storage:** SQLite integration for reliable local data management.

---

## Tech Stack

- **Frontend:** HTML5, CSS3
- **Backend:** Python
- **Database:** SQLite
- **CI/CD Pipeline:** YAML (GitHub Actions)
- **Cloud Infrastructure:** AWS (EC2 & S3)

---

## Getting Started

Follow these instructions to set up and run the Patient Care Record System locally for development and testing.

### Prerequisites

Ensure you have the following installed on your local environment:

- **Python** 3.8+
- **pip** (Python package installer)
- **Git**

### Installation & Local Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/dsmit116/patient-care-record.git](https://github.com/dsmit116/patient-care-record.git)
   cd patient-care-record  
Create and activate a virtual environment:
   macOS/Linux:
   ```bash
       python3 -m venv venv
       source venv/bin/activate
   Windows:
     ```DOS
       python -m venv venv
       venv\Scripts\activate
Install required dependencies:
     pip install -r requirements.txt
Initialize the local database:
     python setup_db.py
Run the application:
     python app.py
Access the application:
     [http://127.0.0.1:5000](http://127.0.0.1:5000)


