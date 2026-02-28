Entry 2 - Backend Implementation
* Server Setup
* Created server.js as the main entry point.
* Configured Express app with:
* JSON parsing
* Basic CORS handling
* 404 route handling
* Error-handling middleware
* Server runs locally on port 3000.

API StructureRoutes are organized using Express Router:
* /api/tickets
* /api/tickets/:ticketId/comments
* /api/users
* /api/health
This structure keeps the backend modular and organized.

Ticket Functionality - Implemented endpoints to:
* Get all tickets (with optional filtering)
* Get a single ticket
* Create a ticket
* Update a ticket
* Delete a ticket

Basic validation is included for: Title length, Description length, Priority and category values

Comments Functionality - Implemented endpoints to: Get comments for a ticket, Add a new comment

Data Storage: For this milestone, data is stored in an in-memory store (utils.js) instead of a database. This allows the API to function while preparing for database integration in the next milestone.

Current Status
* Backend server runs successfully.
* Core routes are functional.
* Validation and error handling are implemented.
* Ready for future database integration.