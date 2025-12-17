## Task Manager (MERN)

Basic Task Manager web app built with the MERN stack (MongoDB, Express, React, Node).

### Features

- **Add task**: Input field and button to add a task with a title.
- **List tasks**: View all tasks with creation time.
- **Delete task**: Delete button for each task.

---

## 1. Project Structure

- **backend**: Node + Express + Mongoose REST API.
- **frontend**: React (Vite) single-page app.

---

## 2. Backend (Node + Express + MongoDB)

Located in the `backend` folder.

### Tech

- **Node.js + Express**
- **MongoDB Atlas** with **Mongoose**
- **dotenv** for environment variables
- **cors** enabled for frontend access

### Install & Run (Local)

From the `backend` folder:

```bash
cd backend
npm install
```

Then start the server:

```bash
npm run dev   # uses nodemon
# or
npm start
```

The API will run at `http://localhost:5000`.

### Task Schema

- **title**: `String`, required, trimmed.
- **createdAt**: `Date`, defaults to `Date.now`.

### API Endpoints

- **GET** `/`  
  - **Description**: Health check.  
  - **Response**: `{ message: "Task Manager API is running" }`

- **POST** `/tasks`  
  - **Description**: Add a new task.  
  - **Body**:
    ```json
    {
      "title": "My task title"
    }
    ```  
  - **Responses**:
    - `201 Created`: Returns created task object.
    - `400 Bad Request`: If title is missing/invalid.

- **GET** `/tasks`  
  - **Description**: Get all tasks (sorted by `createdAt` desc).  
  - **Response**: `200 OK` with array of task objects.

- **DELETE** `/tasks/:id`  
  - **Description**: Delete a task by MongoDB `_id`.  
  - **Responses**:
    - `200 OK`: `{ message: "Task deleted", id: "<id>" }`
    - `404 Not Found`: If task does not exist.

---

## 3. Frontend (React)

Located in the `frontend` folder. Built with **Vite + React** and functional components with hooks.

### Tech

- **React 18 (functional components + hooks)**
- **Vite** bundler
- **CSS** for basic but modern styling

### Install & Run (Local)

From the `frontend` folder:

```bash
cd frontend
npm install
npm run dev
```

### UI Behavior

- **Add a task**:  
  - Input is validated (non-empty, trimmed).  
  - Shows **error message** if invalid or API fails.  
  - Shows **"Adding..."** on the button while request is in progress.

- **Load tasks**:  
  - On initial load, shows **Loading...** text in header.  
  - On success, tasks appear in a scrollable list.  
  - On failure, an error banner appears.

- **Delete task**:  
  - Each task has a **Delete** button.  
  - On success, item is removed from the list without full reload.  
  - On failure, an error message is shown.

---