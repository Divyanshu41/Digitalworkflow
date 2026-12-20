# Digital Approval Workflow System

A web-based approval management application built with **Java, Spring Boot, Spring Security, and MySQL**. It replaces a manual request-and-approval process with a role-based digital workflow.

## Live Application

- **Application:** https://approval.divyanshuray.in
- **Source code:** https://github.com/Divyanshu41/Digitalworkflow
- **Docker image:** https://hub.docker.com/r/divyanshu41/digital-approval-workflow

> The live URL is the deployed application. Access to features depends on the account's role.

## 1. What problem does this project solve?

In a manual approval process, requests may be sent through messages, emails, or paper forms. It can be difficult to know:

- Who submitted a request?
- Is the request still pending?
- Who approved or rejected it?
- What remarks were recorded?
- What is the overall request status?

This project provides one place to submit, review, approve, reject, and track requests.

## 2. How the application works

The application has three roles:

| Role | Main responsibility |
|---|---|
| USER | Registers, logs in, creates requests, and views their own requests. |
| APPROVER | Reviews pending requests and approves or rejects them with remarks. |
| ADMIN | Views all requests and system-wide analytics. |

The main request lifecycle is:

`PENDING → APPROVED` or `PENDING → REJECTED`

1. A user registers and logs in.
2. The user submits a request with a title and description.
3. The backend saves the request with the `PENDING` status.
4. An approver opens the pending requests.
5. The approver approves or rejects the request and can add remarks.
6. The system saves the decision, remarks, decision time, and approver.
7. Users and administrators can view the updated request status according to their permissions.

A request that is already approved or rejected cannot be decided again through the service logic; only pending requests can be approved or rejected.

## 3. Main features

- User registration and login.
- Role-based access for USER, APPROVER, and ADMIN.
- Request creation with title and description.
- Pending request list for approvers.
- Approve and reject actions with remarks.
- Request status and decision tracking.
- Request search and status filtering in the dashboard.
- Date-range filtering and latest/oldest sorting.
- Dashboard summary and monthly analytics APIs.
- Pagination in the dashboard.
- Password hashing using BCrypt.
- Automated build, test, Docker image publishing, and EC2 deployment through GitHub Actions.

## 4. Technology stack

| Area | Technology |
|---|---|
| Language | Java 25 |
| Backend framework | Spring Boot 3.5.11 |
| REST APIs | Spring Web |
| Authentication and authorization | Spring Security, HTTP Basic |
| Password hashing | BCryptPasswordEncoder |
| Database | MySQL 8 |
| ORM / persistence | Spring Data JPA, Hibernate |
| Input validation | Jakarta Validation |
| Frontend | HTML, CSS, JavaScript |
| Build tool | Maven |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Container registry | Docker Hub |
| Deployment | AWS EC2 (Ubuntu), SSH |
| Reverse proxy / domain | Nginx and configured application domain |

## 5. High-level architecture

The browser serves the static frontend files from the Spring Boot application. JavaScript calls the backend REST APIs. Spring Security authenticates the request and checks the user's role. Controllers pass business operations to services, and repositories use Spring Data JPA/Hibernate to read and write MySQL data.

```mermaid
flowchart TD
    A[User Browser] --> B[HTML CSS JavaScript]
    B -->|HTTP requests + Basic Auth| C[Spring Security]
    C --> D[Controllers]
    D --> E[Services]
    E --> F[Spring Data JPA Repositories]
    F --> G[(MySQL Database)]
    C --> H[CustomUserDetailsService]
    H --> F
```

### Backend request flow

- **Controller:** receives HTTP requests, validates input, and returns HTTP responses.
- **Service:** contains the business rules, such as creating a pending request and allowing decisions only for pending requests.
- **Repository:** performs database operations through Spring Data JPA.
- **Entity:** represents database data such as users, roles, and requests.
- **DTO:** defines the data accepted by or returned from API endpoints.

## 6. Project structure

```text
Digitalworkflow/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── src/
│   ├── main/
│   │   ├── java/com/example/digitalapproval/
│   │   │   ├── config/
│   │   │   │   ├── RoleDataInitializer.java
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   ├── AnalyticsController.java
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── HomeController.java
│   │   │   │   ├── RequestController.java
│   │   │   │   └── TestController.java
│   │   │   ├── dto/
│   │   │   ├── entity/
│   │   │   ├── repository/
│   │   │   ├── security/
│   │   │   └── service/
│   │   └── resources/
│   │       ├── static/
│   │       │   ├── index.html
│   │       │   ├── dashboard.html
│   │       │   ├── script.js
│   │       │   └── style.css
│   │       └── application.properties
│   └── test/
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

### Important classes

| File / class | Responsibility |
|---|---|
| `SecurityConfig` | Defines authentication and URL/role authorization rules. |
| `RoleDataInitializer` | Creates USER, APPROVER, and ADMIN roles if they do not already exist. |
| `CustomUserDetailsService` | Loads a user by email and provides the user's role to Spring Security. |
| `AuthController` | Handles registration and the currently authenticated user's profile. |
| `RequestController` | Exposes request creation, listing, details, approval, and rejection APIs. |
| `RequestService` | Implements request ownership, filtering, and approval/rejection business rules. |
| `AnalyticsController` | Exposes summary and monthly analytics APIs. |
| `AnalyticsService` | Calculates request counts and approval success rate. |
| `UserRepository`, `RoleRepository`, `RequestRepository` | Access user, role, and request data in MySQL. |

## 7. Database design

The application uses three main entities:

- **Role:** stores a role name and description.
- **User:** stores the user's name, email, password hash, and role.
- **Request:** stores the request title, description, status, remarks, submitter, and decision details.

Relationships:

- One role can be assigned to many users.
- One user can create many requests.
- A request can record the approver who made its decision.

```mermaid
erDiagram
    ROLE ||--o{ USER : assigned_to
    USER ||--o{ REQUEST : submits
    USER o|--o{ REQUEST : decides

    ROLE {
        bigint id PK
        string name
        string description
    }

    USER {
        bigint id PK
        bigint role_id FK
        string first_name
        string last_name
        string email
        string password_hash
    }

    REQUEST {
        bigint id PK
        bigint user_id FK
        string title
        text description
        string status
        string remarks
        datetime submitted_at
        datetime decided_at
        bigint decided_by FK
    }
```

The exact schema is managed by the JPA entities. Hibernate is configured with `spring.jpa.hibernate.ddl-auto=update` in the current application configuration.

## 8. API reference

Protected endpoints use HTTP Basic authentication. Send the registered email and password as the Basic credentials.

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Register a new USER account |
| GET | `/auth/me` | Authenticated | Get the current user's ID, email, and role |
| POST | `/requests` | USER | Create a request |
| GET | `/requests` | USER / APPROVER / ADMIN | Get requests visible to the current role |
| GET | `/requests/{id}` | USER / APPROVER / ADMIN | Get request details, subject to ownership rules |
| GET | `/requests/pending` | APPROVER / ADMIN | Get pending requests |
| PUT | `/requests/{id}/approve` | APPROVER | Approve a pending request |
| PUT | `/requests/{id}/reject` | APPROVER | Reject a pending request |
| GET | `/api/analytics/summary` | USER / APPROVER / ADMIN | Get request counts and success rate |
| GET | `/api/analytics/monthly` | USER / APPROVER / ADMIN | Get monthly request statistics |

### Registration example

`POST /auth/register`

```json
{
  "firstName": "Aman",
  "lastName": "Kumar",
  "email": "aman@example.com",
  "password": "secret123"
}
```

Public registration creates a USER account. The password is encoded with BCrypt before it is saved.

### Create request example

`POST /requests`

```json
{
  "title": "Laptop approval",
  "description": "Requesting a laptop for project work",
  "userId": 1
}
```

The service identifies the request owner from the authenticated user. The client-provided `userId` is part of the request DTO, but ownership is not trusted from that value.

### Approve or reject example

`PUT /requests/12/approve` or `PUT /requests/12/reject`

```json
{
  "remarks": "Reviewed and processed"
}
```

Remarks are optional at the API level. The dashboard asks the approver to enter a reason before rejecting a request.

### Request filtering and sorting

`GET /requests?fromDate=2026-01-01&toDate=2026-12-31&sort=latest`

- `fromDate` and `toDate` are optional ISO dates.
- `sort=latest` sorts newest first.
- `sort=oldest` sorts oldest first.
- If both dates are supplied, the start date must not be after the end date.

## 9. Security design

- Spring Security protects backend endpoints.
- HTTP Basic authentication is used for API requests.
- `CustomUserDetailsService` loads accounts using email.
- Passwords are stored as BCrypt hashes, not plain text.
- Authorization rules restrict request operations by role.
- A USER can access only their own requests.
- APPROVER can make decisions on pending requests.
- ADMIN and APPROVER can view system-wide request data; USER analytics are scoped to that user's requests.

**Current implementation note:** the frontend stores the email and password in browser `sessionStorage` and sends them in an HTTP Basic Authorization header. CSRF is disabled in the current Spring Security configuration. Use HTTPS for any deployment and review the authentication/session design before treating this as a hardened production system.

## 10. Run locally

### Prerequisites

- JDK 25
- Maven
- MySQL 8
- Git

### Step 1: Clone the repository

```bash
git clone https://github.com/Divyanshu41/Digitalworkflow.git
cd Digitalworkflow
```

### Step 2: Create the database

Log in to MySQL and run:

```sql
CREATE DATABASE digital_approval_db;
```

### Step 3: Set database environment variables

The application reads database settings from environment variables. Do not commit real credentials to Git.

**PowerShell:**

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/digital_approval_db"
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "your_mysql_password"
```

**Linux / macOS:**

```bash
export DB_URL="jdbc:mysql://localhost:3306/digital_approval_db"
export DB_USERNAME="root"
export DB_PASSWORD="your_mysql_password"
```

Replace the example password with your local MySQL password.

### Step 4: Build and run

```bash
mvn clean verify
mvn spring-boot:run
```

Open:

`http://localhost:8080/`

The root URL redirects to the login/registration page. Register a USER account to start using the application. APPROVER and ADMIN roles are initialized in the database at application startup; assigning those roles to accounts requires the appropriate database/admin setup.

## 11. Docker

The repository includes a Dockerfile and Docker Compose configuration.

The Compose file starts:

- `mysql`: MySQL 8 database with a persistent named volume.
- `app`: the application image, exposed on port 8080 and configured to connect to the MySQL service.

Create a `.env` file in the project root (this file should remain untracked):

```env
DB_PASSWORD=your_mysql_password
```

Then run:

```bash
docker compose up -d
docker compose ps
docker compose logs -f app
```

The Compose configuration uses the published Docker Hub image `divyanshu41/digital-approval-workflow:latest`. To build an image from local source instead, first run `mvn clean package`, then build it with:

```bash
docker build -t divyanshu41/digital-approval-workflow:local .
```

If you want Compose to run that local image, update the `app.image` value in the Compose file to the local tag before starting the stack.

## 12. CI/CD and deployment

The workflow is defined in `.github/workflows/ci-cd.yml`.

### Pipeline flow

```mermaid
flowchart TD
    A[Push to main] --> B[GitHub Actions]
    B --> C[Start MySQL service]
    C --> D[Set up Java 25]
    D --> E[Run Maven clean verify]
    E --> F[Build Docker image]
    F --> G[Push image to Docker Hub]
    G --> H[Connect to AWS EC2 using SSH]
    H --> I[Pull latest image]
    I --> J[Restart application container]
```

### What each stage does

1. A push to the `main` branch triggers the workflow.
2. GitHub Actions starts a MySQL service for the build/test job.
3. Java 25 is configured and Maven runs `clean verify`.
4. On a push event, Docker Buildx builds the application image.
5. The workflow logs in to Docker Hub and pushes the `latest` and commit-SHA tags.
6. The deployment job connects to the EC2 instance over SSH.
7. It starts/checks the MySQL service, pulls the new application image, and recreates the app container.
8. It checks `http://localhost:8080/index.html` on the EC2 instance.

The deployment job runs only after the build-and-test job succeeds.

### GitHub Actions secrets

Configure these under **Repository → Settings → Secrets and variables → Actions**:

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `EC2_HOST` | EC2 public host/IP |
| `EC2_USER` | SSH user for EC2 |
| `EC2_SSH_KEY` | Private SSH key for deployment |
| `EC2_DEPLOY_PATH` | Directory containing the EC2 Compose file |

Never put secret values in this README, source code, screenshots, or public commits.

## 13. Testing

The GitHub Actions workflow runs:

```bash
mvn -B -ntp clean verify
```

The current test class contains a Spring application context-load test. This confirms that the application context can start in the test environment; it is **not** a complete automated test suite for registration, authorization, request creation, approval/rejection, or analytics. Those functional and security tests are useful future improvements.

## 14. Known implementation details and future improvements

This README describes the current repository implementation. The following are possible next improvements, not features claimed as already completed:

- Add automated tests for role permissions and request lifecycle transitions.
- Replace browser-stored Basic credentials with a more robust authentication approach, such as secure session-based authentication or JWT with appropriate token handling.
- Add database migrations using Flyway or Liquibase instead of relying only on Hibernate schema updates.
- Add stronger operational health checks and monitoring.
- Review production security settings, including HTTPS, CSRF strategy, secrets, and database privileges.
- Add screenshots and a short demo video of the actual application.

## 15. How to explain this project in an interview

### Short explanation

"I built a Digital Approval Workflow System using Java and Spring Boot. The purpose is to digitize a request approval process. A user can register, log in, and submit a request. The request is saved in MySQL with PENDING status. An approver can review pending requests and approve or reject them with remarks. Spring Security controls access using USER, APPROVER, and ADMIN roles. I used Spring Data JPA for database operations and built the frontend using HTML, CSS, and JavaScript. I containerized the application with Docker and Docker Compose, and configured GitHub Actions to build and test the application, push the Docker image to Docker Hub, and deploy it to AWS EC2."

### Questions you should be ready to answer

1. Why did you use Spring Boot for the backend?
2. What is the difference between Controller, Service, and Repository?
3. How does Spring Security authenticate a user?
4. How are USER, APPROVER, and ADMIN permissions different?
5. How do you prevent a user from viewing another user's request?
6. How does a request move from PENDING to APPROVED or REJECTED?
7. What is the role of Spring Data JPA and Hibernate?
8. Why did you use Docker and Docker Compose?
9. What exactly happens in your GitHub Actions pipeline?
10. How does GitHub Actions connect to and deploy on EC2?

---

**Repository owner:** [Divyanshu41](https://github.com/Divyanshu41)  
**Project repository:** [Digitalworkflow](https://github.com/Divyanshu41/Digitalworkflow)
