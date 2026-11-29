# TaskFlow

Author: Anele Olwethu Jingela



Programme: Progree Software Development Internship
Overview
TaskFlow is a local full-stack productivity application for creating, organising and tracking tasks. It combines a responsive multi-page frontend with an Express REST API and persistent MySQL storage.
Features
- Dashboard with task totals, progress chart, upcoming deadlines and recent tasks.
- Create, read, update and delete tasks; search and filter tasks.
- Task title, description, priority, status and optional due date.
- Calendar, task board, analytics and settings pages.
- Status categories: Pending, In Progress and Completed.
- Responsive sidebar navigation and server-side validation.
Technology stack
HTML5, CSS3, vanilla JavaScript, Node.js, Express, MySQL, mysql2, dotenv and Helmet.
Structure
server.js
package.json
.env.example
database/setup.sql
public/
  index.html
  tasks.html
  calendar.html
  board.html
  analytics.html
  settings.html
  app.js
  style.css
Database
The taskflow database contains a tasks table. The API persists task changes through parameterised SQL. Email reminders and user authentication are not implemented in this version.
Setup and operational notes
Setup on Windows
1. Extract the ZIP. Open TaskFlow in VS Code (File > Open Folder).
2. Open MySQL Workbench and connect to your local MySQL server as root. Enter your MySQL installation password.
3. File > Open SQL Script, select database/setup.sql. Click the lightning bolt to execute all statements (no text selected). Refresh Schemas; expand taskflow > Tables > tasks.
4. In VS Code Terminal (PowerShell), run Copy-Item .env.example .env. Set DB_PASSWORD to the password configured for taskflow_app in setup.sql; change the sample password before sharing or deployment. For a different password, change the MySQL account password using ALTER USER and update .env. Never commit .env.
5. Run npm install then npm start. Open http://localhost:3000 in your browser. Keep the terminal open.
6. Create a task, refresh the page, edit its status, search, filter and delete it. In Workbench execute USE taskflow; SELECT * FROM tasks; to inspect stored rows.
API
GET /api/tasks — list tasks
POST /api/tasks — create task (201)
PUT /api/tasks/:id — update task
DELETE /api/tasks/:id — delete task

Example JSON for POST/PUT:
{"title":"Study JavaScript","description":"Practice fetch","priority":"High","status":"Pending","due_date":"2026-12-10"}
Use Postman with http://localhost:3000/api/tasks and Body > raw > JSON. Use the returned ID for PUT and DELETE. A missing due date must be null.
Troubleshooting
- Access denied: verify the user/password in .env. If the account already existed, CREATE USER IF NOT EXISTS does not reset its password. As root run ALTER USER 'taskflow_app'@'localhost' IDENTIFIED BY 'YOUR_LOCAL_PASSWORD'; or use your own matching password.
- ECONNREFUSED: start your MySQL Windows service in Services; verify port 3306.
- Unknown database/table: execute setup.sql again.
- EADDRINUSE: change PORT in .env and restart.
- PowerShell blocks npm.ps1: use npm.cmd install and npm.cmd start.
Design and security
Vanilla JS uses async/await fetch; Express implements CRUD; mysql2 uses parameterised SQL. Helmet sets security headers, server validates input, and the database account has limited privileges. The server binds to loopback only. This is a single-user local demonstration, not an authenticated public deployment. Add authentication, authorization, HTTPS and deployment-specific controls before exposing it publicly. No login is required by Task 3.
Verification
Run the manual CRUD checks above. Live MySQL integration must be tested on your computer; this package does not include a running database or installed npm dependencies.
Verification status
Documentation reviewed against the supplied source archive. Live browser, database and external payment tests were not performed during this review.
