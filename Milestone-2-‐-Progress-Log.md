Entry 1 – Front-End Implementation

Work Completed: Implemented core UI screens:
* Login page
* Dashboard page
* Create Ticket page
* Ticket Details page
* Built consistent layout and navigation between screens.
* Implemented primary workflow:
* User logs in → navigates to dashboard.
* User creates a ticket → ticket appears on dashboard.
* Ticket details page loads dynamically based on selected ticket.
* Used localStorage to simulate ticket persistence (mock data).

Decisions Made:
* Chose plain HTML, CSS, and JavaScript for front-end (no framework) to align with course expectations.
* Used localStorage for temporary ticket storage to demonstrate functionality without backend integration.

Blockers / Issues:
* Initially, newly created tickets did not appear in dashboard.
* Resolved by implementing dynamic rendering from localStorage and removing hardcoded <tbody> rows.