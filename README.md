# Service Booking and Order Management System

MVP 01 is runnable locally. See [setup instructions](docs/mvp/setup.md) and the [database schema](docs/mvp/schema.md). The original assessment follows below.

---

FOURTEEN ZONES TECHNOLOGY PL
FULL-STACK DEVELOPER – TECHNICAL ASSESSMENT
Position: Full-Stack Developer (Python + React/Next.js)
Experience Level: 2–4 Years
Assessment Type: Individual Technical Assignment
Recommended Submission Window: 48 Hours
Expected Development Effort: 6–8 Hours

1. PROJECT OVERVIEW
Project: Service Booking & Order Management System
Objective:
Develop a mini Service Booking and Order Management System where customers can browse available services, create bookings, and manage their orders. Administrators should be able to manage services and oversee all customer bookings.
The objective of this assessment is to evaluate the candidate's practical skills in backend development, frontend development, database design, API development, authentication, authorization, and overall software engineering practices.
Candidates are expected to demonstrate clean architecture, maintainable code, proper business logic, and effective frontend-backend integration.
2. TECHNOLOGY REQUIREMENTS
The following technologies are expected:
Backend
Python 3.11+
FastAPI
SQLAlchemy
Alembic
Pydantic
Frontend
React or Next.js
TypeScript
Tailwind CSS or equivalent styling framework
Database
PostgreSQL
Authentication & Authorization
JWT Authentication
Role-Based Access Control (RBAC)
Additional Technologies
Redis (optional)
Docker / Docker Compose
Git and GitHub
Candidates may use additional libraries where necessary but should be able to explain their technical choices.
3. FUNCTIONAL REQUIREMENTS
A. Authentication & Authorization
Implement a secure authentication system with the following features:
User registration and login.
Secure password hashing.
JWT-based authentication.
Role-based access for Customer and Admin.
Protected API endpoints.
Proper token validation and expiration handling.
Authorization checks for restricted operations.
B. Service Management
Admin Functionalities:
Create new services.
Update service details.
Delete or deactivate services.
Manage service pricing and availability.

Customer Functionalities:
Browse available services.
View individual service details.
Search and filter available services.
C. Booking & Order Management
Customer Functionalities:
Create a booking for a selected service.
Select booking date and time.
Provide booking details.
View personal booking history.
Cancel eligible bookings.
Admin Functionalities:
View all customer bookings.
Filter bookings by status and date.
View individual booking details.
Update booking status.
Required Booking Statuses:
PENDING
CONFIRMED
IN_PROGRESS
COMPLETED
CANCELLED
Implement appropriate business rules to prevent invalid booking status transitions.
For example:
A pending booking can be confirmed or cancelled.
A confirmed booking can move to in-progress or cancelled.
An in-progress booking can be marked as completed.
A completed or cancelled booking cannot be reopened without an explicitly defined administrative process.
4. BACKEND DEVELOPMENT REQUIREMENTS
Candidates must design and implement RESTful APIs for the following modules:
Module
Required Operations
Authentication
Register, Login, Get Profile
Services
Create, Read, Update, Delete
Bookings
Create, List, Get Details, Cancel
Admin
List All Bookings, Update Booking Status
Users
List Users (Admin Only)

Additional Backend Requirements:
Proper request and response validation using Pydantic.
Pagination, filtering, and sorting.
Appropriate HTTP status codes.
Centralized exception handling.
Proper database transactions where necessary.
Appropriate database relationships and constraints.
Avoid unnecessary database queries.
Maintain a clean and modular project structure.
Use environment variables for application configuration.
5. FRONTEND DEVELOPMENT REQUIREMENTS
Develop a responsive frontend application with the following pages:
Login Page
Registration Page
Customer Dashboard
Service Listing Page
Service Details Page
Booking Creation Page
My Bookings Page
Admin Dashboard
Admin Service Management
Admin Booking Management
Frontend Requirements:
Integrate the frontend with actual backend APIs.
Implement protected routes based on user roles.
Handle loading, error, and empty states.
Implement proper form validation.
Use reusable components.
Maintain a consistent UI design.
Ensure responsive layouts.
Handle API errors appropriately.
Candidates are encouraged to focus on usability and maintainability rather than unnecessary visual complexity.

6. DATABASE DESIGN
Candidates must design their own relational database schema.
The system should include at least the following entities:
Users
Services
Bookings
Expected Database Practices:
Proper primary and foreign keys.
Appropriate entity relationships.
Database constraints.
Created and updated timestamps.
Proper SQLAlchemy model definitions.
Alembic database migrations.
Candidates should also provide an ER diagram or a brief explanation of the database relationships.
7. ADDITIONAL TECHNICAL REQUIREMENTS
The following practices are expected:
Write unit tests for important backend functionality.
Implement proper application logging.
Use environment variables for configurations.
Provide API documentation through FastAPI Swagger.
Dockerize the application using Docker and Docker Compose.
Follow clean coding practices and maintainable project architecture.
Use Git with meaningful commits.
8. BONUS REQUIREMENTS (OPTIONAL)
Candidates who want to demonstrate additional technical capabilities may implement:
Redis caching for service listings.
Background jobs for booking notifications.
WebSocket-based live booking status updates.
Refresh token implementation.
Automated testing using Pytest.
CI/CD pipeline.
Additional security measures and performance optimizations.
These features are optional and are not mandatory for completing the core assignment.
9. DEPLOYMENT REQUIREMENTS (OPTIONAL BUT ENCOURAGED)
Deployment is not mandatory. However, candidates who successfully deploy their applications will receive additional consideration during evaluation.
Deployment Guidelines:
Deploy the frontend and backend to suitable hosting platforms.
Provide working frontend and backend URLs.
Ensure the deployed application is accessible for testing.
Configure environment variables securely.
Ensure the deployed backend can connect to the database.
Provide any necessary demo credentials for testing.
Suggested Deployment Platforms:
Vercel
Render
Railway
AWS
Other equivalent cloud platforms
Candidates who do not deploy their applications must ensure that the project can be executed locally using the provided setup instructions.
10. SUBMISSION REQUIREMENTS
Candidates must submit the following:
GitHub repository containing the complete frontend and backend source code.
README file with setup and execution instructions.
Database schema or ER diagram.
API documentation.
.env.example file containing the required environment variables.
Screenshots of the completed application.
Deployed application URL (if available).
Demo credentials for testing (if applicable).
Brief explanation of the architecture and important technical decisions.
The repository can be public or private, provided reviewer access is granted.


11. TIME ALLOCATION
Recommended Submission Window: 48 Hours
Expected development effort: Approximately 6–8 hours.
Suggested breakdown:
Activity
Estimated Time
Database Design & Architecture
1 Hour
Backend Development
2.5 Hours
Frontend Development
2.5 Hours
Testing & Documentation
1 Hour
Total
7 Hours

Candidates are not expected to spend the entire 48-hour submission window working on the assignment.
12. EVALUATION CRITERIA
The assessment will be evaluated based on the following criteria:
Evaluation Area
Marks
Backend Architecture & Code Quality
15
API Design & Implementation
15
Database Design & ORM Relationships
15
Authentication & Authorization
10
Business Logic & Validation
15
Frontend Implementation
15
Frontend-Backend Integration
5
Testing & Error Handling
5
Documentation & Project Setup
5
Core Assessment Total
100

Additional Deployment Bonus: Up to 5 Points
Successful deployment, proper environment configuration, and a working application accessible for testing can earn additional points.
Suggested Selection Guidelines:
85–100: Strong Candidate
70–84: Good Candidate
55–69: Requires Further Technical Evaluation
Below 55: Not Recommended
Deployment bonus points are additional and do not replace the core assessment requirements.
13. FOLLOW-UP TECHNICAL DISCUSSION
Shortlisted candidates may be invited for a 30–45-minute technical discussion.
Candidates should be prepared to explain:
Database schema and entity relationships.
Authentication and authorization implementation.
How unauthorized booking modifications are prevented.
How concurrent booking requests are handled.
API error-handling strategy.
Potential application performance bottlenecks.
How Redis caching could be implemented.
How the application could be scaled for increased user traffic.
Candidates may also be asked to make a small modification to their submitted project during the discussion to verify their understanding of the implementation.
14. Demo Video Requirements
A short screen-recorded demo of your completed technical task is strongly recommended for all developer positions. Professional editing is not required.
Your demo video should include:
Show the application or project running successfully.
Demonstrate the main features and functionality you implemented.
Walk through the key user flows relevant to the assigned technical task.
Demonstrate how the application handles errors, edge cases, or empty states.
Briefly explain your code structure, architecture, and important technical decisions.
Highlight any challenges you faced and how you solved them.
Demo Video Link: ______________________________________________
Note: These requirements apply to all developer positions. The demo should reflect the specific technical task assigned to you.



FINAL NOTES
Candidates must complete the assignment individually.
Code quality, problem-solving ability, and technical understanding are more important than the number of features implemented.
Candidates should be able to explain the code and architectural decisions they make.
Optional and bonus requirements will not be treated as mandatory conditions for passing.
The assessment is intended to evaluate practical full-stack development capabilities aligned with the requirements of Fourteen Zones Technology PL.
GOOD LUCK!
Fourteen Zones Technology PL
Development Team
