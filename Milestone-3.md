Progress Over the Term

Phase 1: Planning & Setup

At the beginning of the project, we defined the scope of the ticketing system and identified the core features required for Milestone 3. These included user authentication, ticket management, commenting functionality, and database integration.

During this phase:
- We selected a full-stack architecture using HTML/CSS/JavaScript (frontend), Node.js with Express (backend), and MySQL (database).
- The database schema was designed, including tables for users, tickets, comments, and status history.
- Initial project structure and repository were set up.

Phase 2: Backend & Database Development

In this phase, we focused on building the backend API and integrating it with the database.

Key work included:
* Creating REST API endpoints for tickets and authentication
* Implementing JWT-based authentication
* Establishing database connection using mysql2
* Designing and executing SQL schema
* Inserting seed data for testing

By the end of this phase, the backend was capable of handling CRUD operations and secure API access.

Phase 3: Frontend Development

The frontend interface was developed to interact with the backend APIs.

Key features implemented:
* Login page connected to backend authentication
* Dashboard displaying tickets dynamically
* Create ticket form with validation
* Ticket details page
* Comment submission functionality

The frontend was connected to the backend using the Fetch API and JSON responses.

Phase 4: Integration & Testing

This phase focused on connecting all components and validating system behavior.

Activities included:
* Connecting frontend actions to backend API endpoints
* Testing authentication and protected routes
* Verifying data persistence in MySQL
* Debugging integration issues (e.g., authentication headers, API responses)
* Performing full end-to-end workflow testing

The system was verified to work across all layers: frontend, backend, and database.

Major Decisions

Several decisions were made during development:
* Use of Node.js and Express: Chosen for simplicity and compatibility with REST API development.
* JWT Authentication: Implemented to secure API endpoints and manage user sessions.
* MySQL Database: Selected for structured relational data storage and ease of integration.
* Separation of Concerns: Frontend, backend, and database responsibilities were clearly separated to improve maintainability.
* Manual Testing Approach: Due to time constraints, testing was conducted manually using browser interaction and Thunder Client instead of automated tools.

Team Contributions

Sara Aljaafari
* Set up frontend structure and pages
* Implemented frontend logic and UI interactions
* Connected frontend to backend APIs
* Designed and executed test cases
* Performed integration debugging

Amelie Chu Moy Sang
* Designed and implemented database schema
* Wrote SQL scripts for table creation and data seeding
* Contributed to project documentation (README, reports)

Efatobore Salubi
* Developed backend API using Node.js and Express
* Integrated backend with MySQL database
* Implemented authentication and business logic
* Assisted with deployment setup

Contribution Evidence

Evidence of contributions can be observed through:
* GitHub commit history showing individual changes
* Code contributions across frontend, backend, and database files
* Documentation updates and reports
* Successful integration of all system components

Each team member contributed to key parts of the system, resulting in a fully functional full-stack application.

Final Outcome

By the end of the term, the team successfully developed a complete ticketing system with:
* Authentication (JWT)
* Ticket management (CRUD)
* Comment functionality
* Full frontend-backend-database integration

The system meets all core requirements and demonstrates a working end-to-end workflow.