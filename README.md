# NewsSenseAI: Contextual News Data Retrieval System

NewsSenseAI is an intelligent backend-driven news retrieval platform developed using **Spring Boot, PostgreSQL, Spring AI, and REST APIs**.

The system leverages Large Language Models (LLMs) to understand user queries, retrieve relevant news articles from a database, rank them using multiple retrieval strategies, and return enriched JSON responses. It simulates real-world news API functionalities such as semantic search, category filtering, source-based retrieval, proximity search, score-based filtering, and location-aware trending news recommendations.

---

# 👨‍💻 Developed By

**Shubham Kumar**

B.Tech Computer Science Engineering
Graphic Era University, Dehradun

### Connect With Me

* GitHub: https://github.com/kumar-shubham1
* Email: [shubham824045@gmail.com](mailto:shubham824045@gmail.com)

---

# 🚀 Overview

This project demonstrates an intelligent news-fetching backend with the ability to:

* Understand natural language user queries.
* Extract entities, concepts, and intent using LLMs.
* Dynamically select retrieval strategies.
* Load large news datasets into PostgreSQL.
* Fetch, filter, rank, and enrich articles.
* Generate AI-powered summaries.
* Provide a unified JSON response structure.
* Deliver location-aware trending news recommendations.

---

# ✨ Key Features

* LLM-powered query understanding
* Semantic and keyword-based news retrieval
* Category-based filtering
* Source-based filtering
* Text search functionality
* Geospatial proximity search
* Location-aware trending news
* AI-generated article summaries
* RESTful API architecture
* PostgreSQL-based storage
* Spring Boot backend
* Caching support for trending recommendations

---

# 🏗 Architecture Overview

The system follows a multi-stage retrieval pipeline:

```text
User Query
     │
     ▼
LLM Query Understanding
     │
     ▼
Intent Detection
     │
     ▼
Retrieval Strategy Selection
     │
     ▼
Database Search
     │
     ▼
Ranking & Filtering
     │
     ▼
LLM Summary Generation
     │
     ▼
JSON Response
```

---

# 🛠 Tech Stack

## Backend

* Java 8
* Spring Boot 2.7
* Spring Data JPA
* Spring Validation
* Spring Cache
* REST APIs

## Database

* PostgreSQL

## AI Integration

* Spring AI
* OpenAI API
* Local LLM Support (Ollama)

## Build Tools

* Maven
* Maven Wrapper

## Data Processing

* JSON
* Ranking Algorithms
* Geospatial Search

---

# 🧠 LLM Query Processing

The system uses a publicly available LLM API (OpenAI, Ollama, etc.) to:

* Identify entities such as people, organizations, locations, and events.
* Understand the user’s intent to determine the appropriate retrieval method:

  * category
  * score
  * search
  * source
  * nearby

### Example Query

```text
Latest developments in the Elon Musk Twitter acquisition near Palo Alto
```

### LLM Output

#### Entities

```text
Elon Musk
Twitter
Palo Alto
```

#### Intent

```text
nearby
```

---

# 🗄️ Data Source and Storage

News articles are provided in JSON files.

These files are loaded into PostgreSQL using the data ingestion API.

Each article includes fields such as:

```json
{
  "id": "b1793e11-85f1-47f4-b836-ddc21dd8991e",
  "title": "Paris police chase over running of red light ends in pileup | DW News",
  "description": "Paris police chase over running of red light ends in pileup | DW News...",
  "url": "https://www.youtube.com/@dwnews",
  "publication_date": "2025-03-24T11:08:11",
  "source_name": "DW",
  "category": ["General"],
  "relevance_score": 0.51,
  "latitude": 21.754075,
  "longitude": 80.560129
}
```

---

# 🏃 Getting Started

## Prerequisites

Before running the project, ensure you have:

* Java 8 or higher
* Maven 3.9+
* PostgreSQL
* OpenAI API Key (optional)
* Ollama (optional for local LLM inference)

---

## Clone Repository

```bash
git clone https://github.com/shubham0407/NewsSenseAI.git
cd NewsSenseAI
```

---

## Configure PostgreSQL

Create a PostgreSQL database:

```sql
CREATE DATABASE newssenseai;
```

Update the datasource configuration in:

```text
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/newssenseai
spring.datasource.username=postgres
spring.datasource.password=your_password
spring.datasource.driver-class-name=org.postgresql.Driver
```

---

## Configure LLM

### Option 1: OpenAI

Add your API key:

```properties
spring.ai.openai.api-key=YOUR_OPENAI_API_KEY
```

---

### Option 2: Ollama

Start Ollama locally:

```bash
ollama serve
```

Update:

```properties
baseUrl=http://localhost:11434
```

The application currently uses the Phi-3 model for summarization.

---

## Build Project

Linux / Mac:

```bash
./mvnw clean install
```

Windows:

```cmd
mvnw.cmd clean install
```

---

## Run Application

Linux / Mac:

```bash
./mvnw spring-boot:run
```

Windows:

```cmd
mvnw.cmd spring-boot:run
```

Alternative:

```bash
mvn spring-boot:run
```

---

## Application URL

```text
http://localhost:8080
```

---

# 🔌 API Endpoints

Base URL:

```text
/api/v1/news
```

---

## 1. Category-Based Retrieval

Retrieve articles by category.

### Example

```http
GET /api/v1/news/category?category=Technology
```

Ranking:

* Newest publication date first

---

## 2. Score-Based Retrieval

Retrieve articles above a relevance threshold.

### Example

```http
GET /api/v1/news/score?threshold=0.8
```

Ranking:

* Highest relevance score first

---

## 3. Text Search

Search article titles and descriptions.

### Example

```http
GET /api/v1/news/search?query=Artificial Intelligence
```

Ranking:

* Text-match score
* Relevance score

---

## 4. Source-Based Retrieval

Retrieve articles from a specific source.

### Example

```http
GET /api/v1/news/source?source=BBC
```

Ranking:

* Newest publication date first

---

## 5. Proximity-Based Retrieval

Retrieve nearby news using geographic coordinates.

### Example

```http
GET /api/v1/news/nearby?lat=37.42&lon=-122.08&radius=10
```

Ranking:

* Minimum distance (Haversine Formula)

---

## 6. Trending News

Retrieve location-aware trending articles.

### Example

```http
GET /api/v1/news/trending?lat=37.42&lon=-122.08&limit=5
```

---

# 🔥 Bonus: Location-Based Trending News

### Features

* Simulated user events
* View tracking
* Like tracking
* Share tracking
* Trending score calculation
* Recency-based ranking
* Proximity-aware recommendations
* Cached trending results

---

# 📊 Ranking Logic

| Retrieval Mode | Ranking Method               |
| -------------- | ---------------------------- |
| Category       | Newest publication date      |
| Source         | Newest publication date      |
| Score          | Highest relevance score      |
| Search         | Text match + relevance score |
| Nearby         | Minimum distance             |
| Trending       | Trending score               |

---

# 🧩 LLM-Based Enrichment

Each returned article is enriched with an AI-generated summary:

```json
{
  "llm_summary": "This article discusses the latest developments in..."
}
```

The summary is generated using Spring AI and LLM APIs before being stored and served.

---

# 📦 JSON Response Format

The top 5 most relevant articles are returned with a consistent structure:

```json
{
  "articles": [
    {
      "title": "Example Title",
      "description": "Example description...",
      "url": "https://example.com/article1",
      "publication_date": "2024-04-28T10:00:00Z",
      "source_name": "Example News",
      "category": ["Technology"],
      "relevance_score": 0.92,
      "llm_summary": "This article covers...",
      "latitude": 37.4220,
      "longitude": -122.0840
    }
  ]
}
```

---

# ❗ Error Handling

The application includes:

* HTTP status code handling
* Global exception handling
* Validation checks
* Missing parameter validation
* Resource not found handling
* Internal server error handling

Example:

```json
{
  "status": 404,
  "message": "NewsArticle not found",
  "timestamp": "2026-01-01T10:00:00"
}
```

---

# 🎯 Learning Outcomes

Through this project, I gained practical experience with:

* Spring Boot Development
* REST API Design
* PostgreSQL Integration
* Spring Data JPA
* Spring AI
* OpenAI/Ollama Integration
* Geospatial Search
* Haversine Distance Calculation
* Ranking Algorithms
* Caching Strategies
* Exception Handling
* Backend System Design

---

# 🚀 Future Enhancements

* Vector Database Integration
* RAG-based News Search
* Real-Time News Streaming
* Personalized News Recommendations
* Kubernetes Deployment
* Docker Containerization
* Prometheus Monitoring
* Grafana Dashboards
* Advanced Analytics

---

# 📜 License

This project was developed by **Shubham Kumar** for educational, learning, and portfolio purposes.

Feel free to explore the codebase and learn about Spring Boot, PostgreSQL, LLM Integration, Information Retrieval Systems, and Backend Engineering.
