# RecipeHub — Healthy Recipe Sharing Platform

RecipeHub is a Java EE-based web application for discovering, sharing, and managing healthy recipes. It provides a user-facing recipe platform and an administrative dashboard for managing content and users.

**Academic project:** M.Sc. ICT – Semester 1, J.P. Dawer Department of ICT, VNSGU, Surat.

[View Repository](https://github.com/prakashkhant/RecipeHub) · [Project Documentation](project_documation_sem1.docx)

## Application Preview

![RecipeHub home page](home.png)

## Key Features

### User Features

- User registration, login, logout, and session management.
- Browse recipes by category.
- Create, view, update, and delete recipes.
- Upload recipe images.
- View and add comments on recipes.

### Administrative Features

- Manage users and recipe categories.
- Manage recipe content through the admin dashboard.
- Review application activity logs, including pagination.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Application platform | Java EE / Jakarta EE |
| Presentation | JSF, HTML, CSS |
| Business logic | EJB, CDI |
| Persistence | JPA |
| Database | MySQL |
| Build tool | Maven |
| Application server | Payara |
| Development environment | NetBeans IDE |

## Architecture

RecipeHub follows a layered MVC-oriented architecture:

```text
JSF Pages
    ↓
CDI / Managed Beans
    ↓
EJB Business Services
    ↓
JPA Entities
    ↓
MySQL Database
```

This design separates the user interface, application workflow, business logic, and database persistence.

## Repository Structure

```text
RecipeHub/
├── HealthyRecipes/                 # Application source
├── Pages Design/                   # Interface design assets
├── pom.xml                         # Maven project configuration
├── nb-configuration.xml             # NetBeans project configuration
├── recipehub.sql                   # Database export
├── recipehub_dump.sql              # Additional database export
├── project_documation_sem1.docx     # Academic documentation
├── home.png                        # Home page screenshot
└── README.md
```

## Getting Started

### Prerequisites

- JDK compatible with the project's Maven and Payara configuration
- Maven
- NetBeans IDE
- Payara Server configured in NetBeans
- MySQL Server and a compatible MySQL Connector/J driver

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/prakashkhant/RecipeHub.git
   cd RecipeHub
   ```

2. Create a MySQL database named `recipehub`.
3. Review the provided database exports and import the appropriate SQL file, rather than importing both exports into the same database.
4. Open the Maven application in NetBeans and configure the JPA persistence unit or JDBC data source with your local MySQL settings.
5. Configure the recipe image upload directory if your local environment requires it.
6. Restore Maven dependencies, clean and build the project, and deploy it to Payara using NetBeans.
7. Open the application using the context URL displayed by Payara. The original project uses the `HealthyRecipes` application context.

Keep database credentials and real user information out of public commits.

## Academic Background

RecipeHub was developed to gain practical experience in enterprise Java web development, layered application architecture, relational database integration, authentication, and content management.

## Developer

**Prakashkumar Khant**  
M.Sc. ICT Student, VNSGU, Surat

[GitHub](https://github.com/prakashkhant) · [LinkedIn](https://www.linkedin.com/in/prakashkumar-khant-b6012a2a0)
