### Mindbody Project Wiki Overview

#### Project Name
Mindbody

#### Purpose
The Mindbody project is designed to enable trainers and trainees to register and manage training sessions effectively.

#### Architecture Overview
- **Eureka Discovery Service**: Manages microservices discovery.
- **Spring Cloud Gateway**: Acts as the system's entry point, routing requests.
- **TrainingMindbodyService**: Manages training-related functionalities.
- **MindbodyMain Microservice**: Handles user registration, authentication, and system integration.

#### Key Features
1. User Registration and Authentication
2. Session Booking and Scheduling
3. Real-time Availability Checks
4. Eureka Integration for Service Discovery
5. API Gateway for Secure Routing

#### Technologies Used
- Spring Boot
- Spring Cloud
- Eureka Discovery Service
- Spring Cloud Gateway

#### Getting Started
- Setup instructions.
- Steps to clone and run services.

#### Contribution Guidelines
- How to contribute.
- Code standards and review process.

#### Support and Contact
- Development team contact information.
- Issue reporting and help.

### Architecture Overview

#### Microservices Architecture Diagram
![Architecture Diagram](https://raw.githubusercontent.com/lenamargariann/MindBody/813be1c7bf03f6f00e79e7cd4594f94b6e208ef1/docs/images/MindBodyDiagram.svg)

#### Description of Architecture
The Mindbody project is structured using a microservices architecture, comprising several independent services that interact through well-defined APIs. Each service is designed to perform a specific function and operates autonomously, enhancing the system's scalability, maintainability, and resilience.

#### Individual Services and Their Roles

1. **Eureka Discovery Service**
   - **Function**: Manages the discovery and registration of microservices.
   - **Role**: Acts as a service registry to facilitate the interaction between different services in the system.

2. **Spring Cloud Gateway**
   - **Function**: Acts as a gateway for all incoming requests to the microservices.
   - **Role**: Provides a single entry point for the system, ensuring secure and efficient routing of requests to the appropriate microservices.

3. **TrainingMindbodyService**
   - **Function**: Handles all functionalities related to training sessions.
   - **Role**: Manages session booking, scheduling, and real-time availability checks for trainers and trainees.

4. **MindbodyMain Microservice**
   - **Function**: Handles user registration and authentication.
   - **Role**: Ensures that user credentials are securely managed and provides integration with other services for a seamless user experience.

Each service in this architecture is loosely coupled, enabling independent deployment and scalability. The use of Spring Cloud and Eureka ensures a robust, fault-tolerant system that can handle varying loads efficiently.

_This wiki guides developers and stakeholders in understanding and engaging with the Mindbody project._