# 🎓 Student Management System (Full-Stack)

A lightweight, professional **CRUD** (Create, Read, Update, Delete) web application built for college project management. This system allows administrators to manage student records efficiently using a Python-based backend.

---

## 🚀 Features
* **Add Students:** Quickly register new students with name and course details.
* **View Records:** Clean, tabular display of all registered students.
* **Delete Records:** One-click removal of student entries from the database.
* **Responsive UI:** Styled with **Bootstrap 5** for a professional look on mobile and desktop.
* **Lightweight Backend:** Powered by **Flask** and **SQLite**.

---

## 🛠️ Tech Stack
| Component | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, Bootstrap 5 |
| **Backend** | Python (Flask Framework) |
| **Database** | SQLite3 |
| **Deployment** | Render / PythonAnywhere |

---

## 📦 Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/student-management-system.git](https://github.com/YOUR_USERNAME/student-management-system.git)
    cd student-management-system
    ```

2.  **Install dependencies:**
    ```bash
    pip install flask
    ```

3.  **Run the application:**
    ```bash
    python app.py
    ```

4.  **Access the app:**
    Open `http://127.0.0.1:5000` in your browser.

---

## 📂 Project Structure
```text
student_system/
├── app.py              # Main Flask server & database logic
├── students.db         # Local SQLite database file
├── requirements.txt    # List of Python dependencies
├── README.md           # Project documentation
└── templates/          # Frontend UI files
    └── index.html      # Main dashboard page