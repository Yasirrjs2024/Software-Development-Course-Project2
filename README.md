# Software Development Course Project 2 – Equipment Booking System

This repository documents a full-stack Equipment Booking System developed
in 2023 for the Software Development Project Course (HI1039) at
KTH Royal Institute of Technology.

The application is designed to manage equipment loans to students,
allowing users to browse and reserve equipment while administrators
manage inventory, user accounts and bookings.

## Key Features

### User Functions

- User registration, login and logout
- Browse and search available equipment
- View equipment details, categories and availability
- Reserve equipment for a specified period
- Booking date validation and prevention of booking already reserved equipment

### Administrator Functions

- Search, edit and remove user accounts
- Manage user roles and access permissions
- Create equipment categories and manage equipment inventory
- Assign equipment to users and release existing bookings
- Search bookings by user or date range

## System Architecture

The system follows a client-server architecture with a layered backend.

| Layer | Technology / Components |
| --- | --- |
| Frontend | React, JavaScript, CSS, React Router and Axios |
| Backend | Java and Spring Boot |
| Business Logic | Controllers, Services and DTOs |
| Data Access | JPA, Entities and Repositories |
| Database | MySQL |
| Security | Spring Security and role-based access control |
| Communication | RESTful APIs and HTTP methods |

## Database Design

The relational database contains four main tables:

- `users` – User accounts and roles
- `categories` – Equipment categories
- `equipment` – Equipment details and availability status
- `bookings` – Equipment reservations and booking periods

## Development Methodology and Testing

- Agile project management and iterative development
- Requirements analysis and user stories
- REST API development and endpoint testing using Postman
- Functional testing of user and administrator features
- Frontend and backend integration testing
- Database verification and documented test results

## Tools and Technologies

- Java, Spring Boot, Spring Security and JPA
- React, JavaScript, JSX, CSS, Node.js and Axios
- MySQL and MySQL Workbench
- IntelliJ IDEA and Postman

## Project Report

The 36-page report includes requirements, user stories, system architecture,
ER diagrams, REST API endpoints, implementation details, screenshots,
functional testing, conclusions and future improvements.

[View Project Report (PDF)](./yasir_riyadh_course_project2.pdf)

## Future Improvements

- Automated booking reminders and notifications
- Advanced reporting and equipment usage analytics
- Database and application performance optimization
- Continuous monitoring, maintenance and security updates

## Author

**Yasir Riyadh Jabbar**  
KTH Royal Institute of Technology, Sweden  
2023
