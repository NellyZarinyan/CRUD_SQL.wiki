This project is a basic CRUD (Create, Read, Update, Delete) application for managing tasks in a to-do list, built with Node.js, Express, and MySQL using Sequelize ORM.

### Table of Contents
* [Technologies Used](https://github.com/NellyZarinyan/CRUD_SQL/wiki/_new#technologies-used)
* [Project Structure](https://github.com/NellyZarinyan/CRUD_SQL/wiki/_new#project-structure)
* [Setup Instructions](https://github.com/NellyZarinyan/CRUD_SQL/wiki/_new#setup-instructions)
* [Environment Variables](https://github.com/NellyZarinyan/CRUD_SQL/wiki/_new#environment-variables)
* [API Endpoints](https://github.com/NellyZarinyan/CRUD_SQL/wiki/_new#api-endpoints)
* [File Descriptions](https://github.com/NellyZarinyan/CRUD_SQL/wiki/_new#file-descriptions)

***

### Technologies Used
* **Node.js**: JavaScript runtime for server-side scripting and building scalable applications.
* **Express**: Web framework for creating RESTful APIs.
* **MySQL**: Relational database for storing task data.
* **Sequelize**: ORM (Object Relational Mapping) for working with MySQL in a more intuitive way.
* **HTML, CSS, JavaScript**: Frontend technologies for creating the user interface.
* **MVC (Model-View-Controller) Architecture**: Organizes code into Models (data), Views (UI), and Controllers (logic) to promote a clean separation of concerns.

### Project Structure

```plaintext
crud_sql/
│
├── config/
│   └── db.js               # Database configuration using Sequelize
│
├── controllers/
│   └── taskController.js   # Task controller with CRUD functions
│
├── models/
│   └── taskModel.js        # Sequelize model for tasks
│
├── routes/
│   └── taskRoutes.js       # Route definitions for task CRUD operations
│
├── views/
│   └── index.html          # Frontend HTML interface for managing tasks
│
├── .env                    # Environment variables file
├── app.js                  # Main application entry point
└── package.json            # Project dependencies and scripts
```

In this structure:

* **Model**: Defines the task schema and interactions with the database.
* **View**: The HTML interface where users interact with the to-do list.
* **Controller**: Contains the logic for handling requests and sending responses for each task operation.

### Setup Instructions

1. **Clone the Repository:**

``` bash
git clone <repository-url>
cd crud_sql
```
2. **Install Dependencies:**

``` bash
npm install
```
3. **Environment Configuration:** Create a .env file at the root of the project with your database credentials (see [Environment Variables](https://github.com/NellyZarinyan/CRUD_SQL/wiki/_new#environment-variables)).

4. Run the Application:

``` bash
node app.js
```
The server will start on `http://localhost:3000.`

### Environment Variables
The project requires a `.env` file to connect to the MySQL database. Set the following variables in your `.env` file:

```planttext
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_HOST=your_database_host
PORT=3000
```
**API Endpoints**

| HTTP Method | Endpoint      | Description                |
|-------------|---------------|----------------------------|
| GET         | /tasks        | Retrieve all tasks         |
| GET         | /task/:id     | Retrieve a task by ID      |
| POST        | /tasks        | Create a new task          |
| PUT         | /tasks/:id    | Update an existing task    |
| DELETE      | /tasks/:id    | Delete a task by ID        |


**File Descriptions**

`config/db.js`
This file configures Sequelize to connect to a MySQL database using credentials provided in `.env`. It includes an authentication check to ensure the database connection is successful.

`controllers/taskController.js`

This file contains the controller functions for managing tasks:

* `getTasks`: Fetches all tasks from the database.
* `getTaskById`: Fetches a single task by its ID.
* `createTask`: Creates a new task with properties provided in the request body.
* `updateTask`: Updates an existing task by ID.
* `deleteTask`: Deletes a task by ID.

`models/taskModel.js`
Defines a Sequelize model Tasks representing a task with fields:

* `title` (string): The task's title.
* `completed` (boolean): Task completion status, defaults to false.
* Timestamps are enabled to automatically add `createdAt` and `updatedAt` fields.

`routes/taskRoutes.js`
Defines the routes for each CRUD operation, linking each route to its respective controller function.

* `GET /tasks`: Retrieves all tasks.
* `GET /task/:id`: Retrieves a task by ID.
* `POST /tasks`: Creates a new task.
* `PUT /tasks/:id`: Updates a task by ID.
* `DELETE /tasks/:id`: Deletes a task by ID

`views/index.html`
The HTML interface for the to-do list application, allowing users to:

* Add new tasks
* View the task list
* Update task titles
* Delete tasks

The page uses JavaScript to interact with the backend API for task management.

`app.js`
The main entry point of the application:

* Initializes an Express server and connects to the MySQL database via Sequelize.
* Serves static files from the `views` directory, including `index.html`.
* Loads and applies task routes for managing tasks via the API.
* Starts the server on the specified `PORT`.

### Dependencies
* **express**: Web framework for Node.js.
* **mysql2**: MySQL client for Node.js, required by Sequelize.
* **sequelize**: ORM for MySQL database interaction.
* **dotenv**: Loads environment variables from a .env file.

### Usage
Once the application is running, you can manage tasks using either the HTML interface (`views/index.html`) or by directly interacting with the API endpoints listed above.

***

**UML Diagram**

![Screenshot 2024-11-01 at 11 44 38](https://github.com/user-attachments/assets/ded3e5fd-3701-455e-8744-31d2ec287377)


