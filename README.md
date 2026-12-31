# Student Management System


<img width="1311" height="793" alt="WhatsApp Image 2026-12-31 at 1 37 13 PM" src="https://github.com/user-attachments/assets/c520e604-4e11-4820-b341-e025431cd5e6" />


<img width="1600" height="755" alt="WhatsApp Image 2026-12-31 at 1 36 52 PM" src="https://github.com/user-attachments/assets/673e63c4-fd37-4247-a379-8b63bd6db695" />


A web-based **Student Management System** built using Python, Django, and MySQL to simplify student record management. The application provides an easy-to-use interface to register, view, update, delete, and search student information.

## 🚀 Features

- **Student Registration:** Add new student records with personal details.
- **View Students:** Display all registered students in a structured table.
- **Update Student:** Edit existing student information.
- **Delete Student:** Remove student records.
- **Student Details:** View individual student information.
- **Search Functionality:** Search student records.
- **Dashboard:** Navigate to the student management dashboard.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web application framework |
| MySQL | Database management |
| HTML | Web page structure |
| CSS | Web page styling |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
student-management-system/
│
├── manage.py
├── requirements.txt
├── .gitignore
├── README.md
│
├── student_portal/
│   ├── settings.py
│   ├── urls.py
│   └── ...
│
└── students/
    ├── models.py
    ├── views.py
    ├── urls.py
    └── ...
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mundruvaishnavi8/student-management-system.git
cd student-management-system
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate
```

### 4. Install Required Packages

```bash
pip install -r requirements.txt
```

### 5. Configure MySQL Database

Create a MySQL database:

```sql
CREATE DATABASE student_management;
```

Create a `.env` file in the same directory as `manage.py`:

```env
DB_NAME=student_management
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_HOST=localhost
DB_PORT=3306
```

Replace `your_mysql_password` with your local MySQL password.

### 6. Apply Database Migrations

```bash
python manage.py migrate
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

Open the application in your browser:

`http://127.0.0.1:8000/`

## 🗄️ Student Database Fields

The application stores the following student information:

- Student ID
- Name
- Email
- Phone Number
- Age
- Address

## 🔮 Future Enhancements

- User authentication and authorization
- Advanced search and filtering
- Pagination for student records
- Export student data to Excel and CSV
- Improved dashboard analytics
- Responsive UI design


## 📌 Project Purpose

This project was developed to gain practical experience in Django web development, Python programming, MySQL database integration, and implementing CRUD operations in a real-world web application.
