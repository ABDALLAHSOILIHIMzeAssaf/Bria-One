# Bria’One

**A unified platform to interact with multiple AI models through a single interface.**

Bria’One is a multi-AI platform designed to centralize interactions with different artificial intelligence models. It provides a unified conversational experience, allowing users to manage their discussions while administrators control the platform.

## Features

- **Multi-AI conversations:** Interact with different AI models from one interface.
- **Conversation history:** Keep track of previous discussions.
- **Archiving:** Organize and preserve conversations.
- **Model management:** Manage available AI models and providers.
- **Administration panel:** Dedicated administration space.
- **Authentication & authorization:** Role-based access control.
- **Markdown rendering:** Display formatted AI responses.
- **Security:** HTML sanitization to help prevent XSS vulnerabilities.

## Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Main programming language |
| Spring Boot | Backend framework |
| Spring MVC | Application architecture |
| Spring Security | Authentication and authorization |
| Spring Data JPA | Data persistence |
| Thymeleaf | Server-side rendering |
| MariaDB | Relational database |
| Gradle Kotlin DSL | Build and dependency management |

## Architecture

Bria’One follows an MVC architecture:

- **Model:** Application data and persistence.
- **View:** Thymeleaf templates and user interface.
- **Controller:** Handles HTTP requests and application logic.

The architecture is designed to support interchangeable AI providers and centralized conversation management.

## Getting Started

### Prerequisites

- Java 25
- Gradle (or the included Gradle Wrapper)
- MariaDB

### Installation

Clone the repository:

```bash
git clone https://github.com/ABDALLAHSOILIHIMzeAssaf/Bria-One.git
cd Bria-One
```

Configure your MariaDB connection in the application's configuration file.

Build the project:

```bash
./gradlew build
```

Run the application:

```bash
./gradlew bootRun
```

On Windows:

```bash
gradlew.bat bootRun
```

## Project Goals

Bria’One aims to simplify access to artificial intelligence by bringing multiple AI models together in one application.

The project also explores backend architecture, authentication, secure web development and integration with AI services.

## Author

**Mzé ABDALLAH SOILIHI**

- GitHub: [@ABDALLAHSOILIHIMzeAssaf](https://github.com/ABDALLAHSOILIHIMzeAssaf)

---

*Built with Kotlin, Spring Boot and a passion for software development and artificial intelligence.*
