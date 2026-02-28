# HRMS Application

This repository contains a simple HR management system with a FastAPI backend and a React frontend.

## Backend (FastAPI)

- Located under `fastapi/` directory.
- Uses MongoDB for data storage (`employees` and `attendance` collections).
- Install dependencies with `pip install -r requirements.txt` (create if needed) or manually install `fastapi`, `uvicorn`, `pymongo`, `pydantic`.
- Run server with:
  ```bash
  cd fastapi
  uvicorn main:app --reload
  ```
- Endpoints:
  - `GET /` : list employees
  - `POST /` : create employee
  - `PUT /{employee_id}` : update employee
  - `DELETE /{employee_id}` : delete employee
  - `POST /attendance/mark` : mark or update attendance
- `GET /attendance/{emp_id}` : get all attendance for employee (optional `start_date` and `end_date` query parameters to filter by date range)
- `GET /attendance/{emp_id}/{date}` : attendance on specific date
- `GET /attendance/{emp_id}/summary` : present/absent count summary for employee

## Frontend (React)

- Located under `react/` directory.
- Simple UI with navigation, forms, tables, and state feedback.
- To start:
  ```bash
  cd react
  npm install
  npm start
  ```
- Communicates with backend at `http://localhost:8000` by default.

## Development Guidelines

- Single admin user, no authentication.
- Focus is on employee and attendance management only.
- UI is designed for clarity: clean layout, consistent typography, spacing, and states.
- Code is modular and readable with reusable components.

> This project is meant to be realistically usable rather than just a demo. Feel free to extend with additional HR features as needed.