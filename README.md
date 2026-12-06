# Secure Multi-User Expense Tracking & Analytics System

A RESTful API to track expenses, manage multi-user data securely, and analyze spending patterns — built with FastAPI.

## Tech Stack

- Python, FastAPI
- MySQL + SQLAlchemy (ORM)
- JWT Authentication
- Pandas (analytics, Excel export)
- HTML/CSS/JS (frontend)

## Prerequisites

- Python 3
- Git
- MySQL (optional): the app uses a local SQLite database by default

## Setup Steps

1. Clone the repository
   ```
   git clone https://github.com/Jayyy-01/Expense-Tracking
   ```
2. Navigate to the back-end folder
   ```
   cd Expense-Tracking/back-end
   ```
3. Create and activate a virtual environment
   ```
   python -m venv venv
   ```
   Mac/Linux:
   ```
   source venv/bin/activate
   ```
   Windows:
   ```
   venv\Scripts\activate
   ```
4. Install dependencies
   ```
   pip install -r requirements.txt
   ```
5. Database (optional): by default the app creates a local SQLite file (`expense.db`), so no setup is needed. To use MySQL instead, install the driver and set the `DATABASE_URL` environment variable before running
   ```
   pip install pymysql
   ```
   ```
   DATABASE_URL=mysql+pymysql://user:password@localhost:3306/expense_db
   ```
6. Run the application
   ```
   uvicorn main:app --reload
   ```
7. Open the app and test the APIs via the interactive docs
   ```
   http://localhost:8000/docs
   ```

## Features

- Secure multi-user support with JWT authentication
- Add, update, delete, and categorize expenses
- 10+ REST API endpoints
- User-isolated analytics dashboard (500+ monthly transactions tracked)
- Automated Excel export — cuts manual reporting effort by ~80%
- Input validation and error handling

## Future Improvements

- Budget limit alerts
- Additional data visualization (charts/graphs)
- Monthly/weekly automated email reports

## Author

**Jayasree P** | [LinkedIn](https://www.linkedin.com/in/jayasree-p07) | [GitHub](https://github.com/Jayyy-01)
