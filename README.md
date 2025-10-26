# 🧠 DailyFocus — FastAPI Daily Task Tracker

DailyFocus is a minimal and clean **FastAPI** web application for managing your daily tasks and habits.
It lets you **add, update, list, and delete** tasks using a RESTful API — perfect for building your own productivity tools.

---

## 🚀 Features
- Add daily tasks with title and description
- Mark tasks as completed
- Retrieve all tasks
- Update and delete tasks
- Built with FastAPI + SQLite (fully local and lightweight)

---

## 🧩 Tech Stack
- **Python 3.10+**
- **FastAPI**
- **SQLite + SQLAlchemy**
- **Pydantic**

---

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/dailyfocus.git
cd dailyfocus

# Install dependencies
pip install -r requirements.txt

# Run the app
uvicorn app.main:app --reload