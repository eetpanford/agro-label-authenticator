🌱 AgroVerify-GH (MVP)

A minimal, Python-based web application for verifying agrochemical labels and batch details in Ghana using OpenCV, EasyOCR, Pandas, RapidFuzz, and Streamlit.

📂 MVP Structure

agro-verifier-mvp/
├── requirements.txt             # Python dependencies
├── agrochemicals_registry.csv   # Reference registry of real Ghanaian agrochemicals
├── verifier.py                  # OpenCV image preprocessing, EasyOCR & RapidFuzz matching
├── app.py                       # Streamlit browser interface
└── README.md                    # Setup and usage instructions


🛠️ Tech Stack

Backend & Data: Python, Pandas, NumPy

Image & OCR: OpenCV (opencv-python-headless), EasyOCR

Matching & Validation: RapidFuzz, re, datetime

Frontend: Streamlit

🚀 Quick Start

1. Clone the Repository

git clone https://github.com/<your-username>/agroverify-gh.git
cd agroverify-gh


2. Create & Activate a Virtual Environment

Windows:

python -m venv venv
venv\Scripts\activate


macOS / Linux:

python3 -m venv venv
source venv/bin/activate


3. Install Dependencies

pip install -r requirements.txt


4. Run the MVP

streamlit run app.py


✨ What the MVP Does

Quick Code / Label Check: Enter a product's Brand Name, EPA Registration Number, Batch/Lot Code, and Expiry Date to check against agrochemicals_registry.csv.

Photo Label Scan (OCR): Upload a container label image (JPG/PNG) to preprocess with OpenCV, extract text with EasyOCR, and match against the registry.

Approved Registry Viewer: Browse the reference table of real Ghanaian agrochemicals directly inside the app.

⚠️ Scope Note

This MVP is a front-line metadata and label screening tool. It does not perform chemical testing or replace official EPA laboratory verification.
