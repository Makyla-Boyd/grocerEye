GrocerEye – Grocery Price Tracker & Forecaster

GrocerEye is a data science and DevOps project that tracks grocery prices over time, detects dynamic pricing changes, and forecasts future trends using machine learning. Think of it as a “stock tracker for groceries” – helping consumers, businesses, and analysts understand how grocery costs evolve.

This project showcases end-to-end data science skills: scraping, cleaning, feature engineering, machine learning, visualization, and deployment. It also demonstrates DevOps practices such as automation, CI/CD, and containerization.

Features

Automated grocery price scraping (Walmart, Kroger, and others)

Historical price tracking stored in a structured database

Machine learning forecasts (Prophet, XGBoost) for future price movements

Visual dashboards for comparing item/category price trends

Alerts for significant price spikes or drops

Deployable as a Streamlit dashboard or API service

Tech Stack

Data Collection & Storage: requests, beautifulsoup4, selenium, sqlite3, sqlalchemy
Analysis & ML: pandas, numpy, scikit-learn, xgboost, prophet
Visualization: matplotlib, seaborn, plotly, streamlit
DevOps & Automation: schedule, pytest, python-dotenv, logging, docker

Project Structure

groceye/
│── data/                # Raw and processed datasets
│── notebooks/           # Jupyter experiments
│── src/                 # Core scraping, cleaning, ML code
│   ├── scraper.py
│   ├── database.py
│   ├── forecast.py
│   └── dashboard.py
│── tests/               # Unit tests
│── requirements.txt     # Dependencies
│── README.md            # Project documentation
│── .env.example         # Example secrets

Setup Instructions

git clone https://github.com/your-username/grocereye.git
cd grocereye

python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows

pip install -r requirements.txt

cp .env.example .env

python src/scraper.py

streamlit run src/dashboard.py

Author

Developed by Makyla Boyd – aspiring Data Scientist / DevOps Engineer

Connect with me on LinkedIn www.linkedin.com/in/makyla-boyd
# grocerEye
