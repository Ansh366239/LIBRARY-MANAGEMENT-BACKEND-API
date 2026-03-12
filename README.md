# 📚 Library Management Backend API

A RESTful Backend API for a **Library Management System** built using **Node.js, Express.js, and MongoDB**.
This API allows library administrators to manage books, including adding, viewing, updating, deleting, and searching for books.

The project is deployed on **Render** and the source code is hosted on **GitHub**.

---

## 🚀 Features

* Add new books to the library
* View all book records
* Get book details by ID
* Update book information
* Delete book records
* Search books by title
* MongoDB database integration
* RESTful API structure
* Error handling with proper HTTP status codes

---

## 🛠️ Tech Stack

* **Backend:** Node.js, Express.js
* **Database:** MongoDB Atlas
* **Deployment:** Render
* **API Testing:** Thunder Client / Postman
* **Version Control:** Git & GitHub

---

## 📂 Project Structure

```
LIBRARY-MANAGEMENT-BACKEND-API
│
├── config
│   └── db.js
│
├── controllers
│   └── bookController.js
│
├── middleware
│   └── errorMiddleware.js
│
├── models
│   └── Book.js
│
├── routes
│   └── bookRoutes.js
│
├── server.js
├── package.json
└── package-lock.json
```

---

## ⚙️ Installation and Setup

1. Clone the repository

```
git clone https://github.com/YOUR_USERNAME/LIBRARY-MANAGEMENT-BACKEND-API.git
```

2. Navigate to the project folder

```
cd LIBRARY-MANAGEMENT-BACKEND-API
```

3. Install dependencies

```
npm install
```

4. Create a `.env` file and add:

```
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

5. Start the server

```
node server.js
```

Server will start at:

```
http://localhost:5000
```

---

## 📡 API Endpoints

### 1️⃣ Add New Book

**POST**

```
/books
```

Example Request Body:

```
{
"title":"Java Programming",
"author":"James Gosling",
"isbn":"123456789",
"genre":"Programming",
"publisher":"Oracle",
"publicationYear":2020,
"totalCopies":10,
"availableCopies":10,
"shelfLocation":"A12",
"bookType":"Circulating"
}
```

---

### 2️⃣ Get All Books

**GET**

```
/books
```

---

### 3️⃣ Get Book by ID

**GET**

```
/books/:id
```

---

### 4️⃣ Update Book

**PUT**

```
/books/:id
```

---

### 5️⃣ Delete Book

**DELETE**

```
/books/:id
```

---

### 6️⃣ Search Book by Title

**GET**

```
/books/search?title=java
```

---

## 🌐 Deployment

The project is deployed on **Render**.

Example Base URL:

```
https://library-backend.onrender.com
```

Example API Route:

```
https://library-backend.onrender.com/books
```

---

## 🗄️ Database

All book data is stored in **MongoDB Atlas** in a collection named:

```
books
```

Each document contains fields such as:

* Title
* Author
* ISBN
* Genre
* Publisher
* Publication Year
* Total Copies
* Available Copies
* Shelf Location
* Book Type
* Status

---

## 🧪 API Testing

The API can be tested using:

* Thunder Client (VS Code Extension)
* Postman

---

## 👨‍💻 Author

**Ansh Tandon**

B.Tech CSE
Library Management Backend API Project
