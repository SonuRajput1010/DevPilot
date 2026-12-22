# DevPilot 🚀

**An AI-powered codebase assistant that helps developers understand and explore GitHub repositories using Retrieval-Augmented Generation (RAG).**

DevPilot allows developers to connect their GitHub repositories, index their source code, and ask questions about their codebase in natural language. Instead of manually navigating through multiple files, developers can get contextual answers grounded in their own repository.

---

## ✨ Features

- **GitHub Integration:** Connect your GitHub account and access your repositories using OAuth2.
- **Repository Indexing:** Fetch and process repository files automatically.
- **AI-Powered Code Understanding:** Ask natural-language questions about your codebase.
- **Retrieval-Augmented Generation (RAG):** Retrieve relevant code chunks using vector similarity search before generating answers.
- **Vector Search:** Store and search code embeddings using PostgreSQL with pgvector.
- **Contextual Chat:** Maintain chat sessions and explore repository-specific conversations.
- **Indexing Progress:** Track repository indexing status, processed files, and embedded chunks.
- **Indexing Error Handling:** Handle failed indexing operations and allow retries.
- **Secure Authentication:** Protect GitHub access tokens and application resources.

---

## 🏗️ Architecture

DevPilot follows a full-stack architecture with a Next.js frontend and a Spring Boot backend.

```mermaid
flowchart TD
    A[Developer] --> B[Next.js Frontend]
    B --> C[Spring Boot Backend]
    C --> D[GitHub OAuth2 / API]
    C --> E[Repository Processing]
    E --> F[Code Filtering & Chunking]
    F --> G[Gemini Embeddings]
    G --> H[(PostgreSQL + pgvector)]
    B --> I[Chat API]
    I --> C
    C --> J[Vector Similarity Search]
    J --> H
    J --> K[Relevant Code Context]
    K --> L[Gemini Chat Model]
    L --> B
```

### RAG Workflow

1. The user authenticates with GitHub and selects a repository.
2. DevPilot retrieves the repository's file structure and source files.
3. Unnecessary and unsupported files are filtered out.
4. Source code is split into smaller, overlapping chunks.
5. Gemini generates vector embeddings for the code chunks.
6. Embeddings and associated metadata are stored in PostgreSQL using pgvector.
7. When a user asks a question, DevPilot converts the query into an embedding.
8. Relevant code chunks are retrieved through vector similarity search.
9. The retrieved context is provided to the AI model to generate a repository-grounded response.

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS, shadcn/ui |
| Backend | Java 21, Spring Boot |
| AI Integration | Spring AI, Google Gemini |
| Embeddings | Gemini Embedding |
| Database | PostgreSQL |
| Vector Database | pgvector |
| Authentication | GitHub OAuth2 |
| Build Tools | Maven, npm |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
DEVPILOT/
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── devpilot/backend/
│   │       └── resources/
│   │           └── application.properties
│   ├── .env
│   └── pom.xml
│
├── frontend/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   ├── public/
│   ├── .env.local
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## ⚙️ Getting Started

Follow these instructions to run DevPilot locally.

### Prerequisites

Make sure you have installed:

- Java 21
- Node.js and npm
- PostgreSQL 16
- PostgreSQL pgvector extension
- Maven (or use the included Maven Wrapper)
- Git
- A GitHub OAuth application
- A Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/DevPilot.git
cd DevPilot
```

### 2. Configure PostgreSQL

Create a PostgreSQL database for the application:

```sql
CREATE DATABASE devpilot;
```

Ensure that pgvector is available in your PostgreSQL installation. DevPilot uses Spring AI's pgvector integration to initialize its vector store.

### 3. Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a `.env` file using the required environment variables:

```properties
DB_URL=jdbc:postgresql://localhost:5432/devpilot
DB_USERNAME=your_db_username
DB_PASSWORD=your_db_password

GOOGLE_API_KEY=your_google_api_key

GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret

FRONTEND_URL=http://localhost:3000
CORS_ALLOWED_ORIGINS=http://localhost:3000

TOKEN_ENCRYPTOR_PASSWORD=your_encryption_password
TOKEN_ENCRYPTOR_SALT=your_encryption_salt
```

Use the actual variable names and configuration from the backend's `application.properties`.

**GitHub OAuth Configuration**

Create a GitHub OAuth application and configure its callback URL to match the backend's OAuth2 callback configuration.

Never commit your `.env` file or expose API keys, OAuth credentials, database passwords, or encryption secrets.

### 4. Start the Backend

From the `backend/` directory:

```bash
./mvnw spring-boot:run
```

The backend runs on:

```text
http://localhost:8080
```

### 5. Configure the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env.local` file and configure the frontend environment variables required by the application.

Use the frontend's environment configuration or `.env.example` as the reference. Do not commit real credentials.

### 6. Start the Frontend

```bash
npm run dev
```

Open the application:

```text
http://localhost:3000
```

---

## 🔐 Security

DevPilot uses several security measures:

- GitHub OAuth2 for user authentication.
- Secure handling of GitHub access tokens.
- Token encryption using application-level encryption configuration.
- Environment variables for sensitive configuration.
- Backend-controlled access to repository resources.

**Important:** Never publish real credentials or secret environment files to version control.

---

## 🧠 Key Engineering Concepts

DevPilot demonstrates practical implementation of:

- Retrieval-Augmented Generation (RAG).
- Vector embeddings and semantic search.
- Code parsing, filtering, and chunking.
- REST API development using Spring Boot.
- OAuth2 authentication and authorization.
- PostgreSQL data modeling and pgvector.
- Asynchronous repository indexing.
- Error handling and retry mechanisms.
- Frontend and backend integration.

---

## 🗺️ Future Improvements

- [ ] Support more programming languages and file formats.
- [ ] Improve code-aware chunking and retrieval accuracy.
- [ ] Add streaming responses for AI-generated answers.
- [ ] Improve indexing cancellation and recovery.
- [ ] Add repository-level analytics.
- [ ] Add more advanced code navigation and dependency understanding.
- [ ] Deploy the application to a cloud environment.

---

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request.

---

## 📄 License

This project is currently under development. A license can be added before public distribution.

---

**Built with Java, Spring Boot, Next.js, PostgreSQL, and AI.**