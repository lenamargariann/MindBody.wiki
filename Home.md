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
![Architecture Diagram](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1#R7VpJc%2BI4FP41HJMyFhbOMUB6q6SnO6RqeuYmbAGqNhYjiwT6149ky4tkOXYCeOiqyYFYz1qs9763SgMw3ew%2FMrRdP9AQRwPXCfcDMBu4ru874lcSDhlh5LgZYcVImJGGJWFOfmFFVONWOxLiROvIKY042erEgMYxDrhGQ4zRF73bkkb6qlu0wjXCPEBRnfonCflabcsdl%2FRPmKzW%2BcpDeJO92aC8s9pJskYhfamQwN0ATBmlPHva7Kc4krzL%2BZKN%2B9DwtvgwhmPeZYC%2FicLg9uvc%2F%2Frl0f3yHd39vfh8BbxsmmcU7dSO1dfyQ86CNd9E4mk4AJOXNeF4vkWBfPUiBC5ogvMckRgz1YfhYMcS8owfcZKJ00l7RRHaJmQR5ZSQiJ6c0Fi0E7qT3JrU96S2%2BYwZx%2FsKSe3xI6YbzNlBdMnfOmpLOeBU86WUHshp64rkQI44pBCzKqYumSoeFF%2FfwmPYzmPOCIpXsjVpYfeSRNGURpSlA8HSD3AQCHrCGf2JK28WvjfyHCtTX4dCZ1bnyD7ozQqnc5LG6LPxeVzj892O4Z9o4EK0kbyLF8k2ZQiMxMdMFkwTAvxnJ3VxshSAvsqgeys6DEfbfTZIvRdPK%2Fl%2FjpngVV2UeM91MeqiiWmMDTkqEorISmpDIAQl1WkiRUGELbpVLzYkDFOM2IDB6C4Ocai0S25irj7KVe0KOLypI%2F4U%2FQPakEgK8ZEuKKf5aLpj6fxrzoWxdT3JDU9ISP7IDsn1ilKBWbQlyXVAN%2BmLIEm7flhmc4rHctY1ZeSXtBY5Y9JlMhsxHJ0TqV4rUmGfSHUtBiGD5NrN0ZVTJI9S%2F5bLroQhcKELPVwlOcsMEyVNcb%2BGXmP%2BVjUAsEENplV10uceZEA5%2BZL3%2FS%2F5uf8l7%2Fpf8mv%2FSz61LNBMruqKYYNLW9jkRivm2fCoeBh6eGzzqDdwDBA8Mkw56BapYoJ8qwk6lw3qEPjhOLyVIbR0SRFKEhLojNM9Dg5F4KwGU8bXdEVjFN2V1Ga2yaGvMo3hCHERUurhvYUlaug3SlJY7nXOKt4Pb270GZLU1alB1RDamKfISpom4oitMK9NlAqo2M77ZVYPcJSTrklOMPQeLUQqJuNxoYWojLsrAswDjggvuSXcEI6DC7fe2S8rSKlUTC1ZJkDd3fWVknBnsR%2BlCX6Nq0%2BpGI%2FlKsvU%2BHLY2itXRUDXamBEovhcWOnLsTYVm%2BxZbHJOO9IoAdOY%2BIap72qVADQmMuPWBqskuI0OlW5b2SF55YPNdXzn9e8yNwi0%2FuIh%2B4KTmshhXZsf6Y6TePWqOlvUtz0LM22AYqCY3JsMvFl3DS90xVTlJq1vVHHn2oU609%2Bq9IYs8y50uUzwWZzasEMk8r%2BhqGav7okMhTvux1DUKpNtGxz3YCgK9%2FlbGYqmysebDcWVsBS%2BxvUreBK0GtVXffgZrUhzTUWlqB0qI%2FYqi%2BOAhUzDKv3eXzSs1yIdkzTfshSFzvSe7kLx%2FyPi%2BEVqYENGbMA1WaOtfEw4ltNtMSOCu2l9XpK%2Ble32zHiP8zMZS6Ys8mQ%2FHNkyZd9dAAgHehnScmLx5uq%2B4Kzu3mA9jx7aqs5mcHW6ONdW3X9bbaQRLE8MkTjFglmVeSBxOKHhwfYmYDTB7JnIvLAbYsQ2yTZpKiw3l0rGEDo%2BGtSqy8v0zwaMEXBn3njQb905RMm6iB6qiHROgMiiQmM61f8OkfUywckQ%2BSAAefFofB11Npz2icZIRhITFPxcpYGqcQbUK1YtRch%2BoVpsoRGqTR55JM%2FZTXR%2BowlfMTz%2FbjkgmDVXlBv8Z3CIBK4xA%2B1IXGQpx%2F2iIBTy%2FWPHxTS5B1Un4iKOq3tThP2l9SQXBj5e9A1T%2FQDxeOyNYP0g3lbxNnOS02HtvRXvRKRF%2FKQZp%2BAiO%2FyQ3a%2FhyM0Jf%2BXjZWO211qHaqsSwc3sB%2FxKOkmOijb9yxK%2FDj7lQlLikXH1ABgzvDcj9rolxKdKWkDd%2FH2ZyQNVZ8aI7W7B5WSi7ikz0aGT36c6EhfGgPOlm25rjGV1XBAA10gl33Jgr6WJn9y6k7NS2vJNO%2Blz%2FIA3lFliundPOUMCFCjBTfdxujpmIlEuTOqcU5Ze32t1zw3e2LxLtVy69rtUIVxA79iTX9MR5rbLEoXd9OkY8%2BOCS3CMe8J%2F5L3Fc%2BoSrz3VKn2ibGguMXOmYwA0Z3p9AwtCTw513NWhwst2qCba3utRgWd8y7ldKvhtXWqhh6dwqQBCvbzrHoeTY1yqaJbXnLPu5V1xcPcv)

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