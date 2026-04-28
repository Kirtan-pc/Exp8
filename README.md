# MongoDB and Node.js Practical Guide

This guide provides a step-by-step walkthrough of setting up a local MongoDB database, connecting it to a Node.js application, designing a schema, and performing basic data operations.

## Key Terminologies (Simplified)

*   **Database:** A digital filing cabinet where you can store, organize, and retrieve data. 
*   **MongoDB:** A popular NoSQL database. Instead of storing data in rigid tables like Excel (which is what SQL databases do), it stores data in flexible, folder-like documents (similar to JSON format).
*   **Node.js:** A tool that allows you to run JavaScript code on your computer or a server, rather than just inside a web browser. It acts as the backend/engine of your application.
*   **Express.js:** A popular, lightweight framework for Node.js that makes it much easier to build web servers and APIs (the routes like `/addStudent` and `/students`).
*   **Mongoose:** A helper library that connects Node.js to MongoDB. It lets you write easy-to-read JavaScript code to interact with your database, and it enforces rules (schemas) on your data.
*   **Schema:** A blueprint or set of rules for your data. For example, a schema ensures that every "Student" added to the database *must* have a name (text) and an age (number).
*   **API (Application Programming Interface):** A set of rules that allows different software applications to communicate. In our case, the API provides URLs (`/addStudent`, `/students`) that let Postman (or a web browser) talk to our Node.js server.
*   **CRUD:** Stands for Create, Read, Update, Delete. These are the four basic operations you can perform on data in a database.
*   **JSON (JavaScript Object Notation):** A common, easy-to-read text format used for sending data between a server and a web application (or Postman).

---

## What You Need to Setup Externally

Before running the code, you need to install a few tools on your computer:

1.  **Node.js**: Download and install from [https://nodejs.org/](https://nodejs.org/). This gives you the `node` and `npm` commands in your terminal.
2.  **MongoDB Community Server**: Download and install from [https://www.mongodb.com/try/download/community](https://www.mongodb.com/try/download/community). This is the actual database software running on your machine. **Ensure it is running** (usually it starts automatically as a background service after installation).
3.  **Visual Studio Code**: A great code editor. Download from [https://code.visualstudio.com/](https://code.visualstudio.com/).
4.  **Postman**: An application used to test our API. Download from [https://www.postman.com/downloads/](https://www.postman.com/downloads/).

---

## Step-by-Step Execution Guide

Here is exactly what was done to create this project and how you can run it.

### Step 1: Verify MongoDB is Running
Open your terminal or command prompt and type:
```bash
mongo
```
*(Note: In newer MongoDB versions, the shell command is `mongosh`)*. If it connects, your database is ready!

### Step 2: Initialize the Project
The project folder was created and initialized using the following commands:
```bash
mkdir mongodb-practical
cd mongodb-practical
npm init -y
```
This created the `package.json` file which keeps track of our project details.

### Step 3: Install Required Packages
We installed Express (for the server) and Mongoose (for the database connection):
```bash
npm install express mongoose
```

### Step 4: Create the Server File
We created a file named `server.js` and wrote the application code. This code:
1.  Sets up an Express server.
2.  Connects to the local MongoDB database (`studentDB`).
3.  Defines a `Student` schema (name, age, course, email).
4.  Creates two API endpoints:
    *   `POST /addStudent`: To add a new student to the database.
    *   `GET /students`: To retrieve all students from the database.
5.  Starts the server on port 3000.

### Step 5: Run the Server
To start the application, open your terminal inside the `mongodb-practical` folder and run:
```bash
node server.js
```
You should see:
> `Server running on port 3000`
> `MongoDB Connected`

---

## Testing the Application

### 1. Add Data (Using Postman)
1. Open Postman.
2. Create a new request and set the Method to **POST**.
3. Set the URL to: `http://localhost:3000/addStudent`
4. Go to the **Body** tab.
5. Select **raw** and choose **JSON** from the dropdown menu.
6. Paste the following data:
    ```json
    {
      "name": "Kirtan",
      "age": 19,
      "course": "Information Technology",
      "email": "2024.kirtan.devadiga@ves.ac.in"
    }
    ```
7. Click **Send**. You should get a response saying "Student added successfully".

### 2. View Data (Using Browser or Postman)
1. Open your web browser or create a new **GET** request in Postman.
2. Go to the URL: `http://localhost:3000/students`
3. You will see a list (in JSON format) of all the students you have added to the database!
