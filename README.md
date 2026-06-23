# To-Do Application

A full-stack To-Do application built with .NET Core and Angular, demonstrating a 4-layer architecture, CRUD operations, and user authentication.

## Features
- **User Authentication:** Login and Logout functionality with JWT tokens.
- **Task Management:** Full CRUD operations for tasks (Create, Read, Update, Delete).
- **Categories:** Ability to create and manage custom categories for tasks.
- **Advanced UI:** Pagination, searching, and filtering tasks by category.
- **Responsive Design:** Clean interface using Bootstrap 5.

## Technologies Used
- **Backend:** .NET Core REST API, Entity Framework Core, MS SQL Server.
- **Frontend:** Angular (standalone components), Bootstrap 5.
- **Architecture:** 4-layer architecture (Controllers, Services, Interfaces, Data Access).

## How to Run the Project

### 1. Backend Setup
1. Extract the `to_do_app.zip` archive.
2. Open the solution file in Visual Studio.
3. Update the `appsettings.json` file with your MS SQL Server connection string.
4. Run the API project.

### 2. Frontend Setup
1. Extract the `todo-frontend.zip` archive.
2. Open a terminal in the project folder.
3. Install dependencies:
```bash
   npm install

ng serve -o
Open http://localhost:4200 in your browser.
