# FSWD_Project3
Study Flow – Smart Study Planner (Full-Stack Simulation)
Study Flow is a comprehensive task management web application designed for students. This project demonstrates a robust Full-Stack architecture, implementing a simulated client-server environment, network latency, and persistent storage.

🚀 Key Features
Complete CRUD Operations: Create, Read, Update, and Delete study tasks.

Advanced Filtering & Search: Filter tasks by priority (High/Medium/Low) or search by title and subject.

Dynamic Dashboard: Real-time statistics (Total/Pending/Completed) and an urgent tasks panel.

Interactive Calendar View: Visual representation of deadlines with task indicators.

User Authentication: Fully implemented Login and Registration system.

Session Persistence: Uses cookies to maintain user sessions across page refreshes.

🛠️ Technical Architecture
This project is unique because it doesn't just use a frontend; it simulates an entire enterprise-level ecosystem:

Frontend (UI Layer): Built with pure JavaScript (ES6+), HTML5, and CSS3. It uses a template-based navigation system to simulate a Single Page Application (SPA).

Network Layer (FAJAX): A custom-built FXMLHttpRequest class that simulates real-world network conditions, including:

Simulated Latency: Random delays (1-3s) for every request.

Packet Loss: Configurable drop rates to test system resilience and error handling.

Backend (Server Layer): * AuthServer: Handles registration, login, and secure cookie generation.

TasksServer: Manages business logic, data validation, and routing.

Database Layer: A simulated relational database using LocalStorage, with separate modules for UsersDB and TasksDB.

💻 Technologies Used
Language: JavaScript (ES6+)

Styles: CSS3 (Custom properties, Flexbox, Grid)

Storage: LocalStorage API & Cookie Management

Design Pattern: MVC-inspired architecture with clear separation of concerns.

📸 How to Run
Clone the repository.

Open index2.html in any modern web browser.

Optional: Open index.html to access the Backend Test Suite, where you can configure network drop rates and monitor raw API responses.
