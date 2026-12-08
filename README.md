# CRUD-Book-Management-System
# Exercise: Django MVT – CRUD Operations

**Title:** Book Management System

**Aim:** To develop a simple Book Management System using Django MVT architecture and perform CRUD operations using Django ORM.

**Problem Statement:**

Create a Django web application to manage book details. The application should allow users to add, view, update, and delete book records.

**Model Details:**

Create a `Book` model with the following fields:

1. `title` – CharField
2. `author` – CharField
3. `price` – IntegerField

**Tasks to Perform:**

1. Create a Django project and an application.
2. Define the `Book` model and perform database migrations.
3. Implement the Create operation to add new book details.
4. Implement the Read operation to display all books.
5. Implement the Update operation to modify a book's price.
6. Implement the Delete operation to remove a book record.
7. Configure URL routing and create the required HTML templates.
8. Test all CRUD operations in the browser.
program:
```<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Book Management System</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f1f5f9;
            padding: 30px;
        }

        .container {
            max-width: 1100px;
            margin: auto;
        }

        h1 {
            text-align: center;
            color: #1e293b;
            margin-bottom: 25px;
        }

        .form-box, .table-box {
            background: white;
            padding: 25px;
            border-radius: 10px;
            margin-bottom: 25px;
            box-shadow: 0 3px 10px #00000015;
        }

        h2 {
            margin-bottom: 20px;
            color: #334155;
        }

        input {
            width: 100%;
            padding: 12px;
            margin-bottom: 15px;
            border: 1px solid #cbd5e1;
            border-radius: 5px;
        }

        button {
            background: #2563eb;
            color: white;
            padding: 12px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #1d4ed8;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th, td {
            padding: 14px;
            text-align: center;
            border-bottom: 1px solid #ddd;
        }

        th {
            background: #2563eb;
            color: white;
        }

        .edit {
            background: #16a34a;
        }

        .delete {
            background: #dc2626;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>📚 Book Management System</h1>

    <div class="form-box">
        <h2>Add New Book</h2>

        <form>
            <input type="text" placeholder="Book Name" required>

            <input type="text" placeholder="Author Name" required>

            <input type="text" placeholder="Book ID" required>

            <input type="number" placeholder="Price" required>

            <input type="text" placeholder="Category" required>

            <button type="submit">Add Book</button>
        </form>
    </div>

    <div class="table-box">
        <h2>Book Details</h2>

        <table>
            <thead>
                <tr>
                    <th>Book ID</th>
                    <th>Book Name</th>
                    <th>Author</th>
                    <th>Price</th>
                    <th>Category</th>
                    <th>Actions</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>101</td>
                    <td>Python Programming</td>
                    <td>John</td>
                    <td>₹450</td>
                    <td>Programming</td>
                    <td>
                        <button class="edit">Edit</button>
                        <button class="delete">Delete</button>
                    </td>
                </tr>

                <tr>
                    <td>102</td>
                    <td>Java Basics</td>
                    <td>David</td>
                    <td>₹350</td>
                    <td>Programming</td>
                    <td>
                        <button class="edit">Edit</button>
                        <button class="delete">Delete</button>
                    </td>
                </tr>

            </tbody>
        </table>
    </div>

</div>

</body>
</html>
```

**Expected Result:**
<img width="757" height="508" alt="Screenshot 2026-12-08 212510" src="https://github.com/user-attachments/assets/31cee81f-580c-4a40-94e6-fef5ca27d8e4" />


A working Django MVT application that performs Create, Read, Update, and Delete operations on book records using Django ORM.
