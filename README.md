# Acne Detection and Product Recommendation

A Streamlit web application that detects acne type from an uploaded face image and recommends skincare products from a local dataset.

> **Important:** This project is a learning project and does not provide medical advice. Consult a qualified dermatologist for diagnosis or treatment.

## What the app does

1. Lets a user upload a JPG or PNG face image.
2. Uses a YOLO model to identify an acne type.
3. Matches the detected type to recommended ingredients.
4. Shows matching products from `result.csv`.

The currently supported acne types are blackheads, whiteheads, cysts, papules, and pustules.

## Project structure

```text
.
├── app.py                              # Main Streamlit application
├── home.py                             # Earlier/simple Streamlit screen
├── mp_skin_care_recommender_system.py  # Product recommendation logic
├── result.csv                          # Product dataset used by the app
├── export_skincare.csv                 # Additional skincare dataset
├── makeup_final.csv                    # Additional dataset
├── imagepic.jpg                        # Image displayed in skincare tips
├── skincare.mp4                        # Video displayed on the home page
├── acnedet.ipynb / rec.ipynb           # Experiment notebooks
├── requirements.txt                    # Python dependencies
└── .gitignore                          # Files Git should not upload
```

## Before you run the project

`app.py` expects a trained YOLO model named `best.pt` in the project’s top-level folder:

```text
Acne-Detection-and-Product-recommendation/
└── best.pt
```

That file is **not currently included** in this repository. Obtain it from your team/project source and place it there. Without it, acne detection will not work.

## Setup and run (beginner friendly)

### 1. Open the project folder in Terminal

```bash
cd "/Users/soorajsuresh/Downloads/Acne-Detection-and-Product-recommendation"
```

### 2. Create a virtual environment

This keeps this project’s Python packages separate from other projects.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

When activated, your Terminal prompt usually starts with `(.venv)`.

### 3. Install the required packages

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Add the model file

Place `best.pt` in this project folder, as described above.

### 5. Start the application

```bash
streamlit run app.py
```

Streamlit will print a local URL (usually `http://localhost:8501`). Open it in your browser.

To stop the app, return to Terminal and press `Control + C`.
