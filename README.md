# AI Knowledge

AI Knowledge is a document-based question-answering application that uses Retrieval-Augmented Generation (RAG) to help users retrieve information from their PDF documents.
Users can organize documents into workspaces, ask questions about their content, and receive answers generated using relevant document sections.
The application uses semantic search to retrieve relevant information and provides the sources used to generate each response.

## Tech Stack

### Frontend
- React
- TypeScript
- Tailwind CSS

### Backend
- Node.js
- Express
- TypeScript
- Prisma ORM

### Database
- PostgreSQL
- pgvector

### AI / RAG
- Ollama
- Qwen 2.5
- nomic-embed-text

### Infrastructure
- Docker
- Docker Compose

## Frontend

The frontend provides the user interface for interacting with the AI Knowledge application.

[AI Knowledge - Frontend Repository](https://github.com/LucasHerreraDigital/AI_Knowledge_Frontend)

## Installation and Setup

## Installation and Setup

### Prerequisites

Make sure you have the following tools installed:

- Git
- Docker
- Docker Compose

### 1. Clone the repository

```bash
git clone https://github.com/LucasHerreraDigital/AI_Knowledge_Backend.git
cd AI_Knowledge_Backend
```

### 2. Configure environment variables

Create a `.env` file in the project root directory using `.env.example` as a reference.

Generate unique values for `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET`.

### 3. Build and start the containers

```bash
docker compose up -d --build
```

This builds and starts the backend, PostgreSQL, and Ollama containers.

### 4. Generate Prisma Client

```bash
docker compose exec backend npx prisma generate
```

### 5. Run database migrations

```bash
docker compose exec backend npx prisma migrate deploy
```

### 6. Download Ollama models

```bash
docker compose exec ollama ollama pull qwen2.5
docker compose exec ollama ollama pull nomic-embed-text
```

### 7. Access the API

The backend API is available at:

```text
http://localhost:3001
```

## Screenshots

### Workspace and Document Management

![AI Knowledge workspace showing uploaded PDF documents](docs/screenshots/workspace-documents.png)

### Chat with Document Sources

![AI Knowledge chat showing an answer and its retrieved PDF sources](docs/screenshots/chat-with-sources.png)

## Architecture

### Document Processing

The frontend sends a PDF file to the backend. The backend stores the file and processes it by extracting its text and splitting it into smaller chunks. Each chunk is saved in the database, and an embedding is generated for it using `nomic-embed-text`. These embeddings are stored in PostgreSQL and used for future searches.

### Retrieval and Response Generation

When a user sends a question, the backend receives and stores it in the database. It then uses `nomic-embed-text` to convert the question into a vector based on its semantic content.

The backend sends this vector to the repository, which runs a SQL query using `pgvector` to compare it with the stored embeddings. The query returns the most similar chunks based on cosine distance.

The backend uses these chunks as context and sends them to the Qwen 2.5 language model, together with the chat history and system instructions. Qwen then generates a response based on the retrieved information.

### Source Tracking

For each response, the system stores the sources used through the `MessageSource` model. Each source contains a copy of the original chunk and its metadata.

This allows the application to show which document content was used to generate a response. The source information can also be preserved if the original chunk is deleted.




## Features

### User Authentication

In the app, users can register with their credentials (username, email, and password) and log in using those credentials.
When a user logs in, the backend generates an Access Token and a Refresh Token. The Access Token is used to authenticate requests, while the Refresh Token is stored in an HTTP-only cookie and allows authentication to be renewed.
Additionally, a session is created in the database with an expiration date of seven days. This allows the session to be maintained between visits and revoked when the user logs out.

### Workspace Management

Users can create, list, edit, and delete workspaces. Each workspace acts as a separate space for organizing documents.
Each document belongs to a workspace, and access is controlled based on that relationship. This ensures that users can only access documents within the corresponding workspace.

### PDF Management

Users can upload, list, view, and delete PDF documents within their workspaces.
For each document, the application stores its name, file path, processing status, chunks, and metadata. The extracted text is split into smaller chunks, which are stored in the database and used for semantic search.

### Chat Management

Users can create, list, view, and delete chats within a workspace. Each chat belongs to a workspace and stores its conversation history.
The application stores user messages, assistant responses, and the sources used to generate each response through the MessageSource model. This allows users to access previous conversations and review the document content used to generate the answers.

## Database Structure

The following diagram shows the main entities of the application and their relationships.

```mermaid
erDiagram
    User ||--o{ Workspace : owns
    User ||--o{ Session : has

    Workspace ||--o{ Document : contains
    Workspace ||--o{ Chat : contains

    Document ||--o{ DocumentChunk : contains

    DocumentChunk ||--o| DocumentChunkEmbedding : has

    Chat ||--o{ Message : contains

    Message ||--o{ MessageSource : references
    DocumentChunk o|--o{ MessageSource : referenced_by

    User {
        String id PK
        String name
        String email UK
        String password
        DateTime createdAt
        DateTime updatedAt
    }

    Workspace {
        String id PK
        String name
        String description
        String userId FK
    }

    Session {
        String id PK
        String userId FK
        DateTime expiresAt
        DateTime revokedAt
    }

    Document {
        String id PK
        String name
        String mimeType
        String extension
        String filePath
        Int size
        String extractedText
        ProcessingStatus processingStatus
        String workspaceId FK
    }

    DocumentChunk {
        String id PK
        String content
        Int chunkIndex
        Int pageNumber
        String documentId FK
    }

    DocumentChunkEmbedding {
        String id PK
        String documentChunkId FK, UK
        String model
        Vector embedding
    }

    Chat {
        String id PK
        String title
        String workspaceId FK
    }

    Message {
        String id PK
        String chatId FK
        MessageRole role
        String content
        Int tokens
        String model
    }

    MessageSource {
        String id PK
        String messageId FK
        String documentChunkId FK
        String documentId
        String content
        String documentName
        Int pageNumber
        Int chunkIndex
        Float distance
    }
```

## API Endpoints

All API routes are prefixed with `/api`, except for the health check endpoint.

### Authentication

Base path: `/api/auth`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register a new user |
| POST | `/login` | Log in |
| POST | `/refresh` | Refresh authentication tokens |
| POST | `/logout` | Log out |
| GET | `/me` | Get the authenticated user |

### Users

Base path: `/api/users`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Get all users |
| GET | `/email/:email` | Get a user by email |
| GET | `/:id` | Get a user by ID |
| PATCH | `/:id` | Update a user |

### Workspaces

Base path: `/api/workspaces`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Get all workspaces |
| GET | `/:id` | Get a workspace by ID |
| POST | `/` | Create a workspace |
| PATCH | `/:id` | Update a workspace |
| DELETE | `/:id` | Delete a workspace |

### Documents

Base path: `/api/documents`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/:workspaceId` | Get documents by workspace |
| GET | `/:id/file` | Retrieve a document file |
| POST | `/:workspaceId/upload` | Upload a PDF document |
| DELETE | `/:id` | Delete a document |

### Chats

Base path: `/api/chats`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/workspace/:workspaceId` | Create a chat in a workspace |
| GET | `/search` | Search chats |
| GET | `/workspace/:workspaceId` | Get chats by workspace |
| GET | `/:id` | Get a chat by ID |
| PATCH | `/:id` | Update a chat |
| DELETE | `/:id` | Delete a chat |
| POST | `/:id/messages` | Send a message to a chat |
| GET | `/:id/messages` | Get messages from a chat |

### Health Check

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health/` | Check API health status |

