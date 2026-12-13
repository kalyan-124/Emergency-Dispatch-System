# Emergency Dispatch System

## Overview

The Emergency Dispatch System is a full-stack application
designed to streamline emergency medical response through
ambulance allocation, incident tracking, and coordination
between dispatchers, ambulance drivers, and hospitals.

The system recommends suitable ambulances based on
availability, medical capabilities, and geographical
distance while providing real-time incident updates.

## Objectives

- Streamline emergency response operations.
- Automate ambulance recommendation and allocation.
- Enable real-time emergency incident tracking.
- Improve communication between emergency response teams.
- Maintain secure and organized emergency records.

## Key Features

- Emergency incident registration and management
- Intelligent ambulance recommendation
- GPS-based distance calculation
- Real-time ambulance and incident tracking
- Hospital selection and patient handover
- JWT-based authentication
- Role-Based Access Control (RBAC)
- WebSocket-based real-time notifications
- Incident status history and audit tracking
- RESTful API integration

## Technologies Used

| Component | Technology |
|---|---|
| Backend | Java, Spring Boot |
| Database | PostgreSQL |
| Authentication | JWT, Spring Security |
| ORM | JPA, Hibernate |
| Communication | REST APIs, JSON |
| Real-Time Updates | WebSocket, STOMP, SockJS |
| Algorithm | Haversine Distance Algorithm |
| Version Control | Git, GitHub |

## System Architecture

```mermaid
flowchart TD
    A[Dispatcher] --> D[Frontend Application]
    B[Ambulance Driver] --> D
    C[Hospital Staff] --> D
    D --> E[REST API]
    E --> F[Spring Boot Backend]
    F --> G[Authentication and Authorization]
    F --> H[Ambulance Recommendation Engine]
    F --> I[Incident Management]
    F --> J[PostgreSQL Database]
    F --> K[WebSocket Notifications]
    K --> D
```

## User Roles

### Dispatcher

- Register emergency incidents.
- View available ambulances.
- Obtain ambulance recommendations.
- Assign ambulances and select hospitals.
- Monitor emergency response progress.

### Ambulance Driver

- View assigned emergency incidents.
- Accept or reject dispatch assignments.
- Update ambulance and patient transport status.
- Complete patient transportation.

### Hospital Staff

- Receive incoming patient notifications.
- View assigned emergency incidents.
- Accept incoming patients.
- Confirm patient handover.

## Ambulance Recommendation Algorithm

The system uses the Haversine algorithm to calculate
geographical distances between ambulances and emergency
incident locations.

The recommendation process includes:

1. Identify available ambulances.
2. Filter ambulances based on medical requirements.
3. Calculate distance using GPS coordinates.
4. Rank eligible ambulances by distance.
5. Recommend the nearest suitable ambulance.

## Emergency Workflow

```mermaid
flowchart TD
    A[Emergency Reported] --> B[Ambulance Recommended]
    B --> C[Ambulance Assigned]
    C --> D[Driver Accepts Assignment]
    D --> E[Ambulance Reaches Location]
    E --> F[Patient Picked Up]
    F --> G[Transport to Hospital]
    G --> H[Patient Handover]
    H --> I[Incident Completed]
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/login | User authentication |
| POST | /api/incidents | Register emergency |
| GET | /api/incidents/{id}/recommendation | Recommend ambulance |
| POST | /api/incidents/{id}/assign | Assign ambulance |
| PATCH | /api/incidents/{id}/hospital | Select hospital |
| POST | /api/driver/assignments/{id}/accept | Accept assignment |
| PATCH | /api/driver/assignments/{id}/incident-status | Update status |
| POST | /api/hospital-staff/incidents/{id}/handover | Confirm handover |

## Project Structure

```text
Emergency-Dispatch-System/
|
|-- backend/
|-- frontend/
|-- .vscode/
|-- INTERVIEW.md
|-- README.md
```

## Getting Started

### Prerequisites

- Java Development Kit (JDK)
- PostgreSQL
- Git
- Suitable Java and frontend development tools

### Clone the Repository

```bash
git clone https://github.com/kalyan-124/Emergency-Dispatch-System.git
cd Emergency-Dispatch-System
```

### Configuration

1. Configure the PostgreSQL database.
2. Update the backend database connection settings.
3. Configure the JWT authentication settings.
4. Install the required backend and frontend dependencies.
5. Start the backend and frontend applications.

Refer to the respective project configuration files
for dependency versions and startup commands.

## Security

The application uses JWT authentication and role-based
authorization to restrict access to authorized users.

Incident status transitions are validated to maintain
consistent emergency response workflows.

## Future Enhancements

- Live GPS hardware integration
- Traffic-aware ambulance routing
- Estimated arrival time prediction
- AI-based emergency prioritization
- Integration with hospital management systems
- Mobile application support
- Cloud deployment and CI/CD automation

## Learning Outcomes

- Full-stack application development
- Java and Spring Boot development
- REST API design and integration
- Relational database management
- Authentication and authorization
- Real-time communication
- Algorithm implementation
- Software architecture and workflow management

## Project Credits

Original repository:
https://github.com/Rithvik-TechX/Emergency-Dispatch-System

Maintained repository:
https://github.com/kalyan-124/Emergency-Dispatch-System

## Disclaimer

This project is an educational prototype and is not
intended for operational emergency medical services
without further testing, validation, and security review.
