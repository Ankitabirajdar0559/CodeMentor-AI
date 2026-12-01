# 🤖 CodeMentor AI – AI-Powered Personalized Learning Platform

An AI-powered learning platform built using **Java 21, Spring Boot 3.4.5, MySQL 8, and modern AI technologies**. CodeMentor AI helps students learn more effectively through AI-assisted tutoring, document-based learning, automated study materials, and personalized learning support.

The platform combines backend development, REST API integration, database management, document processing, and Retrieval-Augmented Generation (RAG) to provide an interactive learning experience.

🔗 **GitHub Repository:** https://github.com/Ankitabirajdar0559/CodeMentor-AI

---

## 📖 Project Overview

CodeMentor AI is a full-stack learning platform developed to explore how Artificial Intelligence can improve the way students study and understand technical subjects.

The application allows users to upload PDF learning materials, extract and process document content, generate learning summaries, and interact with an AI-powered tutor to understand concepts.

The backend is developed using Java and Spring Boot, with MySQL for persistent data storage. Document processing and retrieval functionality help the AI tutor use relevant information from uploaded learning materials when answering questions.

The project focuses on combining traditional backend engineering with practical AI integration to create a more personalized learning experience.

## ✨ Key Features

### 1. 🤖 AI-Powered Learning Assistant
- Ask questions about technical subjects.
- Get AI-assisted explanations and learning support.
- Retrieve relevant information from learning documents.
- Support contextual question answering using document content.

### 2. 📄 PDF-Based Learning
- Upload PDF learning materials.
- Extract text from uploaded documents.
- Store and manage document information.
- Access uploaded documents through backend APIs.
- Generate learning content from extracted document text.

### 3. 🧠 Retrieval-Augmented Generation (RAG)
- Split extracted document content into smaller text chunks.
- Generate and store document embeddings when embedding support is configured.
- Retrieve relevant content based on user queries.
- Use retrieved information as context for AI-generated responses.
- Provide keyword-based fallback retrieval when embedding search is unavailable.

### 4. 📝 AI-Assisted Study Materials
- Generate summaries from learning documents.
- Support document-based question answering.
- Provide structured learning assistance using extracted content.
- Help students revise technical topics more efficiently.

### 5. 🔐 Backend Application Architecture
- RESTful API development using Spring Boot.
- Database integration using Spring Data JPA and Hibernate.
- Document upload and retrieval endpoints.
- Database schema management using Flyway.
- Backend validation and exception handling.

### 6. 🗄️ Database Management
- MySQL database integration.
- Persistent storage of application data.
- Document and learning-content management.
- Version-controlled database migrations.

---

## 🧠 RAG-Based Document Processing Workflow

One of the important technical components of CodeMentor AI is its document-based retrieval workflow.

The system processes uploaded PDF files and makes their content available for contextual question answering.

**Processing workflow:**

1. User uploads a PDF document.
2. Spring Boot receives the uploaded file through a REST API.
3. PDFBox extracts the document text.
4. Extracted text is divided into manageable chunks.
5. Document chunks and associated information are stored in MySQL.
6. Embeddings are generated and stored when embedding support is configured.
7. When a user asks a question, the RAG service retrieves relevant document content.
8. The retrieved information is supplied as context to the AI learning service.
9. The application generates a contextual response.

**Document chunking configuration:**
- Chunk size: 800 characters.
- Chunk overlap: 100 characters.
- Document processing: Apache PDFBox.
- Storage: MySQL.
- Retrieval: Embedding-based retrieval with keyword fallback.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 21 |
| Backend Framework | Spring Boot 3.4.5 |
| Backend Architecture | REST APIs |
| ORM | Hibernate, Spring Data JPA |
| Database | MySQL 8 |
| Database Migration | Flyway |
| Document Processing | Apache PDFBox |
| AI Integration | AI-assisted question answering and RAG |
| Document Retrieval | Embeddings and keyword-based fallback |
| Build Tool | Maven |
| Version Control | Git, GitHub |
| API Testing | Postman |
| Development Environment | Spring Tool Suite / VS Code |
| Runtime | Embedded Apache Tomcat |

---

## 🏗️ Project Architecture

The application follows a layered backend architecture.

```text
CodeMentor-AI/
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/
│   │       │       └── learnai/
│   │       │           ├── controller/
│   │       │           ├── service/
│   │       │           ├── repository/
│   │       │           ├── model/
│   │       │           └── config/
│   │       │
│   │       └── resources/
│   │           ├── application.yml
│   │           └── db/
│   │               └── migration/
│   │
│   └── pom.xml
│
├── frontend/
│
├── uploads/
│
├── README.md
└── .gitignore
```

*Note: This is a simplified logical representation. Refer to the repository for the actual source directory structure.*

---

## ⚙️ Prerequisites

Make sure the following tools are installed:

- JDK 21
- Apache Maven 3.9+
- MySQL 8
- Node.js and npm (if running the frontend)
- Git
- Postman (optional, for API testing)
- IDE such as Spring Tool Suite or VS Code

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Ankitabirajdar0559/CodeMentor-AI.git

cd CodeMentor-AI
```

### 2. Configure MySQL

Start your MySQL server and create the application database.

```sql
CREATE DATABASE learnai;
```

Configure your database connection in the backend application configuration.

Example:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/learnai
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

Use your actual database credentials through environment variables or local configuration.

### 3. Run the Backend

Open a terminal inside the backend directory.

```bash
cd backend
```

Build the application:

```bash
mvn clean install
```

Start Spring Boot:

```bash
mvn spring-boot:run
```

The backend API runs at:

```text
http://localhost:8089
```

**Note:** The application uses port 8089 in the current local development configuration.

### 4. Run the Frontend

If the frontend is included in the repository, open another terminal and navigate to its directory.

```bash
cd frontend
npm install
npm start
```

Use the frontend development URL configured in the project.

---

## 🔌 Important Backend Functionality

The document management module provides REST API functionality for uploading and accessing learning documents.

| API | Purpose |
|---|---|
| `/api/documents` | Upload PDF learning materials |
| `/api/documents/{id}/content` | Retrieve extracted document content |
| `/api/documents/{id}/file` | Access the uploaded PDF file |

These endpoints support document storage, content extraction, and document-based learning.

---

## 🔒 Security and Configuration

Security and configuration are important considerations in the application.

- Keep database credentials outside public source code.
- Store AI provider API keys securely.
- Do not commit `.env` files containing sensitive information.
- Configure appropriate file upload restrictions.
- Validate incoming API requests.
- Use secure authentication and authorization configuration where applicable.
- Apply appropriate access controls before deploying the application publicly.

---

## 📚 What I Learned

Developing CodeMentor AI helped me gain practical experience in:

- Java 21 and object-oriented programming.
- Building REST APIs using Spring Boot.
- Backend application architecture and service-layer development.
- Database integration using MySQL, Hibernate, and JPA.
- Managing database migrations using Flyway.
- PDF processing and text extraction using Apache PDFBox.
- Understanding Retrieval-Augmented Generation (RAG).
- Document chunking, embeddings, and contextual retrieval.
- Integrating AI-assisted learning functionality.
- API testing and debugging using Postman.
- Version control and project management using Git and GitHub.

The project also helped me understand how backend technologies and AI components can work together to solve practical problems.

---

## 🚀 Future Enhancements

- Improve semantic search and document retrieval.
- Expand AI-generated quizzes and flashcards.
- Add advanced learning analytics and progress tracking.
- Improve AI response quality through enhanced RAG pipelines.
- Add more programming subjects and learning resources.
- Implement automated testing and CI/CD pipelines.
- Deploy the application using AWS cloud infrastructure.
- Improve application monitoring and scalability.

---

## 👩‍💻 Author

**Ankita Kumar Birajdar**

B.Tech Computer Science and Engineering | 2027

📍 Pune, Maharashtra, India

- **GitHub:** https://github.com/Ankitabirajdar0559
- **LinkedIn:** https://linkedin.com/in/ankita-birajdar-k
- **Email:** ankitabirajdar0559@gmail.com

---

⭐ If you find CodeMentor AI interesting, feel free to explore the repository and share your feedback!

**Built with Java, Spring Boot, MySQL, and AI-assisted learning technologies.**
