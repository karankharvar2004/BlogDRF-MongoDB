# 🚀 Blog API (Django REST + MongoDB)

A RESTful Blog API built using Django REST Framework with MongoDB as the database.
This project allows users to create, read, update, and delete blog posts.

---

## 📌 Features

* 📝 Create, Read, Update, Delete (CRUD) Blogs
* 🔗 RESTful API using Django REST Framework
* 🗄️ MongoDB Integration
* 📦 Clean project structure
* ⚡ Fast and scalable backend

---

## 🛠️ Tech Stack

* **Backend:** Django, Django REST Framework
* **Database:** MongoDB
* **Language:** Python
* **Version Control:** Git & GitHub

---

## 📁 Project Structure

```
BlogDRF-MongoDB/
│
├── blog_project/        # Main Django project
├── myblog/              # Blog app
├── manage.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/karankharvar2004/BlogDRF-MongoDB.git
cd BlogDRF-MongoDB
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv env
env\Scripts\activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Run Server

```bash
python manage.py runserver
```

---

## 🔗 API Endpoints

| Method | Endpoint         | Description     |
| ------ | ---------------- | --------------- |
| GET    | /api/blogs/      | Get all blogs   |
| POST   | /api/blogs/      | Create new blog |
| GET    | /api/blogs/{id}/ | Get single blog |
| PUT    | /api/blogs/{id}/ | Update blog     |
| DELETE | /api/blogs/{id}/ | Delete blog     |

---

## 🧪 Testing

You can test APIs using:

* Postman
---

## 👨‍💻 Author

**Karan Kharvar**

* GitHub: https://github.com/karankharvar2004

---

## 📄 License

This project is open-source and available for learning purposes.
