# AI Career Advisor

AI Career Advisor is a full-stack web application that helps users discover ideal career paths based on their skills, interests, and goals. It uses a machine learning model to analyze user input and recommend the most suitable careers from a curated dataset.

## Features

- **AI-Powered Recommendations:** Get personalized career suggestions using natural language input.
- **Rich Dataset:** Recommendations are based on a diverse set of modern careers, including required skills and future trends.
- **Modern UI:** Responsive and user-friendly frontend built with React.
- **FastAPI Backend:** Efficient API for processing and serving recommendations.

## Project Structure

```
Career-Advisor-App/
│
├── Backend/
│   ├── careers_dataset.csv      # Career data used for recommendations
│   ├── main.py                 # FastAPI backend server
│   └── requirements.txt        # Python dependencies
│
├── Frontend/
│   ├── package.json            # Frontend dependencies and scripts
│   ├── public/
│   │   └── index.html          # HTML entry point
│   └── src/
│       ├── App.jsx             # Main React component
│       ├── App.css             # Styling
│       └── index.jsx           # React entry point
│
├── package.json                # Fullstack scripts and dev dependencies
└── .vscode/
    └── settings.json           # VSCode settings
```

## Getting Started

### Prerequisites

- **Python 3.8+**
- **Node.js 16+ and npm**

### 1. Clone the Repository

```sh
git clone https://github.com/yourusername/Career-Advisor-App.git
cd Career-Advisor-App
```

### 2. Install Dependencies

You can install both backend and frontend dependencies with one command:

```sh
npm run install-deps
```

Or manually:

#### Backend

```sh
cd Backend
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
pip install -r requirements.txt
```

#### Frontend

```sh
cd ../Frontend
npm install
```

### 3. Run the Application

From the root directory, start both backend and frontend with:

```sh
npm run dev
```

- The backend will run on [http://localhost:8000](http://localhost:8000)
- The frontend will run on [http://localhost:3000](http://localhost:3000)

### 4. Usage

- Open [http://localhost:3000](http://localhost:3000) in your browser.
- Enter your skills, interests, or career goals in the text area.
- Click "Get Recommendations" to see personalized career suggestions.

## API

- **POST `/recommend`**  
  Request career recommendations.  
  **Body:**  
  ```json
  {
    "text": "I enjoy coding and solving problems",
    "top_n": 5
  }
  ```
  **Response:**  
  List of recommended careers with scores, descriptions, required skills, and future trends.

- **GET `/health`**  
  Health check endpoint.

## Technologies Used

- **Frontend:** React, Axios, CSS
- **Backend:** FastAPI, Pandas, Sentence Transformers, NLTK, NumPy
- **ML Model:** [all-MiniLM-L6-v2](https://www.sbert.net/docs/pretrained_models.html)
- **Dev Tools:** concurrently, VSCode

## Notes

- The backend loads NLTK data and the sentence transformer model on startup.
- The frontend uses a proxy to forward API requests to the backend.
- Make sure `careers_dataset.csv` is present in the `Backend` directory.


---

**AI Career Advisor** - Find your perfect career path!
