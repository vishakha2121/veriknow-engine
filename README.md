# VeriKnow Engine – Natural Language Knowledge Validation Engine

<p align="center">

  **AI-Powered Fact Verification, Evidence Analysis & Unsupported Interpretation Detection**

  A Generative AI-powered knowledge validation platform that evaluates natural language claims against source evidence using Google Gemini, semantic reasoning, and explainable AI.

</p>

---

## 1. Project Overview

**VeriKnow Engine** is an intelligent Natural Language Processing (NLP) application designed to validate claims, statements, and interpretations against trusted evidence.

In today's information-driven world, misleading interpretations, unsupported statements, and inaccurate conclusions are common problems. Traditional keyword-based verification systems often fail to understand context, semantic relationships, and the actual meaning of statements.

VeriKnow Engine addresses this challenge by combining Large Language Models (LLMs), atomic fact extraction, semantic reasoning, and evidence-based validation.

The application accepts:
- A natural language claim that needs verification.
- One or more evidence documents containing relevant information.

The system extracts factual statements from the evidence, decomposes the claim into smaller atomic sub-claims, compares each sub-claim against the available facts, and generates a structured validation report.

Each result includes:
- Validation status.
- Confidence score.
- Detailed reasoning and explanation.
- Supporting evidence quotations.
- Detection of unsupported interpretations.

### Core Objective

To develop an explainable AI-based knowledge validation system that distinguishes between facts supported by evidence, statements contradicted by evidence, unsupported interpretations, and claims for which sufficient information is unavailable.

---

## 2. Problem Statement

Traditional information verification systems frequently depend on keyword matching, predefined rules, or simple text similarity.

These approaches have several limitations:

1. They cannot reliably understand the semantic meaning of complex statements.
2. They may incorrectly identify related text as supporting evidence.
3. They struggle to distinguish partially correct claims from completely incorrect claims.
4. They cannot consistently identify unsupported assumptions.
5. They often provide limited explanations for their decisions.

For example:

**Evidence:**

"The Eiffel Tower is 330 meters tall and was completed in 1889."

**Claim:**

"The Eiffel Tower is the tallest building in the world and was built in 1889."

A simple keyword-matching system might identify the year 1889 and incorrectly consider the entire statement correct.

VeriKnow Engine breaks the claim into smaller statements:

| Sub-claim | Validation |
|---|---|
| The Eiffel Tower is the tallest building in the world. | UNSUPPORTED |
| The Eiffel Tower was built in 1889. | SUPPORTED |

**Expected Result:** PARTIALLY SUPPORTED

The system identifies which part of the claim is supported and which part represents an unsupported interpretation.

---

## 3. Key Features

### 3.1 AI-Powered Fact Extraction

- Extracts atomic facts from unstructured evidence.
- Uses Google Gemini API for natural language understanding.
- Converts long documents into structured factual statements.
- Stores extracted facts for future reuse.
- Reduces unnecessary API calls through fact caching.

### 3.2 Intelligent Claim Decomposition

- Analyzes complex natural language claims.
- Breaks claims into smaller atomic sub-claims.
- Identifies individual assertions within a sentence.
- Supports granular claim validation.

### 3.3 Evidence-Based Validation

Every extracted sub-claim is evaluated against the available evidence.

The engine supports four validation classifications:

**SUPPORTED**

The available evidence directly supports the claim.

**CONTRADICTED**

The available evidence provides information that conflicts with the claim.

**UNSUPPORTED**

The claim introduces an assertion or interpretation that is not established by the available evidence.

**INSUFFICIENT_EVIDENCE**

The available information is insufficient to determine whether the claim is correct or incorrect.

### 3.4 Unsupported Interpretation Detection

One of the most important capabilities of VeriKnow Engine is identifying statements that go beyond the available evidence.

For example:

Evidence:
"The company reported revenue growth during the financial year."

Claim:
"The company reported revenue growth because of its successful international expansion."

The evidence establishes revenue growth but does not establish the reason behind it.

The system should identify the causal explanation as unsupported unless additional evidence establishes that relationship.

### 3.5 Confidence Scoring

- Generates confidence scores for individual sub-claims.
- Provides an overall confidence score.
- Displays confidence information through visual progress indicators.
- Helps users understand the strength of the validation result.

Confidence represents the model's assessment of the evidence-based classification, not a statistically calibrated probability of truth.

### 3.6 Explainable AI

Every validation result is designed to include:

- The original sub-claim.
- Classification status.
- Confidence score.
- Reasoning.
- Supporting evidence quotation, when available.

### 3.7 Evidence Management

- Add evidence documents.
- Store document titles and source information.
- Save extracted facts.
- Retrieve previously submitted evidence.
- Delete evidence records.

### 3.8 Validation History

- Store previous validation requests.
- Retrieve historical validation reports.
- Review individual claim results.
- Track validation activity.

### 3.9 Interactive Dashboard

The dashboard provides an overview of the knowledge validation process.

Suggested dashboard metrics:

- Total Evidence Documents.
- Total Validations.
- Average Confidence.
- Unsupported Interpretations Detected.

### 3.10 Modern User Interface

The frontend is designed using a modern dark interface with:

- Glassmorphism-inspired cards.
- Indigo and violet gradient accents.
- Animated confidence indicators.
- Interactive validation badges.
- Responsive layouts.
- Loading and error states.
- Toast notifications.

---

## 4. System Architecture

VeriKnow Engine follows a modular full-stack architecture.

### High-Level Architecture

```text
                   USER
                    |
                    v
          REACT FRONTEND (VITE)
                    |
                    v
             FASTAPI BACKEND
                    |
          +---------+---------+
          |                   |
          v                   v
    EVIDENCE SERVICE    VALIDATION SERVICE
          |                   |
          v                   v
    FACT EXTRACTION     CLAIM DECOMPOSITION
          |                   |
          v                   v
       GEMINI API <---- VALIDATION ENGINE
          |                   |
          +---------+---------+
                    |
                    v
             SQLITE DATABASE
                    |
                    v
          STRUCTURED VALIDATION
                 REPORT
                    |
                    v
             REACT FRONTEND
```

### Architecture Components

**Frontend Layer**

Responsible for user interaction, evidence submission, claim validation, dashboard statistics, and validation history.

**API Layer**

FastAPI handles incoming HTTP requests and routes them to appropriate services.

**Service Layer**

Manages evidence processing, fact extraction, and validation workflows.

**AI Integration Layer**

Google Gemini processes natural language, extracts facts, decomposes claims, and evaluates evidence relationships.

**Database Layer**

SQLite stores evidence records, extracted facts, validation results, and historical information.

---

## 5. Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python 3.10+ |
| Frontend | React 18 |
| Frontend Build Tool | Vite |
| Styling | Tailwind CSS |
| Backend Framework | FastAPI |
| API Server | Uvicorn |
| AI Model Integration | Google Gemini API |
| Database | SQLite |
| ORM | SQLAlchemy |
| Data Validation | Pydantic |
| API Communication | Axios |
| Animations | Framer Motion |
| Icons | Lucide React |
| Configuration | Python dotenv |
| Testing | Pytest |
| API Testing | Postman |

### Why These Technologies?

**Python:** Provides a strong ecosystem for NLP, AI, and backend development.

**FastAPI:** Offers asynchronous API support, automatic API documentation, and structured request validation.

**React:** Enables reusable components and an interactive user experience.

**Google Gemini:** Provides language understanding and reasoning capabilities without requiring local GPU resources.

**SQLite:** Offers lightweight persistent storage without requiring a separate database server.

**Tailwind CSS:** Enables consistent, responsive interface development.

---

## 6. Project Structure

```text
knowledge-validation-engine/
│
├── README.md
├── .gitignore
├── .env.example
│
├── backend/
│   ├── requirements.txt
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   ├── gemini_client.py
│   ├── validation_engine.py
│   ├── prompts.py
│   ├── utils.py
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── evidence.py
│   │   ├── validation.py
│   │   └── history.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── evidence_service.py
│   │   ├── validation_service.py
│   │   └── fact_extraction_service.py
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── init_db.py
│   │   ├── seed_data.py
│   │   └── knowledge_validation.db
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_validation_engine.py
│       ├── test_api.py
│       └── sample_data.json
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   └── client.js
│       │
│       ├── components/
│       │   ├── Navbar.jsx
│       │   ├── Sidebar.jsx
│       │   ├── StatCard.jsx
│       │   ├── EvidenceCard.jsx
│       │   ├── ClaimResultCard.jsx
│       │   ├── ConfidenceBar.jsx
│       │   ├── StatusBadge.jsx
│       │   ├── Loader.jsx
│       │   ├── Toast.jsx
│       │   └── EmptyState.jsx
│       │
│       ├── pages/
│       │   ├── Dashboard.jsx
│       │   ├── EvidencePage.jsx
│       │   ├── ValidatePage.jsx
│       │   └── HistoryPage.jsx
│       │
│       ├── hooks/
│       │   ├── useEvidence.js
│       │   └── useValidation.js
│       │
│       └── utils/
│           ├── constants.js
│           └── formatters.js
│
└── docs/
    ├── API_DOCS.md
    ├── ARCHITECTURE.md
    └── DEMO_SCRIPT.md
```

---

## 7. Core Validation Workflow

The validation engine is the central component of the application.

It follows a multi-stage evidence evaluation pipeline.

### Step 1: Evidence Submission

The user submits evidence through the frontend.

Example:

```text
Title: Eiffel Tower Information

Content:
The Eiffel Tower is 330 meters tall
and was completed in 1889.

Source: Historical Reference Document
```

The backend receives and stores the evidence.

### Step 2: Atomic Fact Extraction

The evidence service sends the source text to Gemini.

The model identifies individual factual statements.

Example output:

```json
{
  "facts": [
    "The Eiffel Tower is 330 meters tall.",
    "The Eiffel Tower was completed in 1889."
  ]
}
```

The extracted facts are stored in the database for reuse.

### Step 3: Claim Submission

The user submits a claim and selects the relevant evidence documents.

Example:

```text
The Eiffel Tower is the tallest building
in the world and was built in 1889.
```

### Step 4: Claim Decomposition

Gemini decomposes the original claim into atomic sub-claims.

Example:

```json
{
  "sub_claims": [
    "The Eiffel Tower is the tallest building in the world.",
    "The Eiffel Tower was built in 1889."
  ]
}
```

### Step 5: Evidence Comparison

Each sub-claim is evaluated against the extracted facts.

The validation engine determines:

- Whether evidence supports the statement.
- Whether evidence contradicts the statement.
- Whether the interpretation is unsupported.
- Whether additional information is required.

### Step 6: Validation Classification

Each sub-claim receives:

```json
{
  "status": "SUPPORTED",
  "confidence": 0.95,
  "explanation": "The evidence explicitly states that the Eiffel Tower was completed in 1889.",
  "supporting_evidence": "The Eiffel Tower was completed in 1889."
}
```

The example above illustrates the intended response format.

### Step 7: Overall Result Aggregation

The individual results are combined into an overall validation report.

Aggregation rules:

- All sub-claims supported → SUPPORTED.
- Supported and unsupported sub-claims → PARTIAL.
- A contradicted sub-claim → CONTRADICTED.
- No matching supporting facts → UNSUPPORTED.
- Insufficient information → INSUFFICIENT_EVIDENCE where appropriate.

The overall result should preserve the distinction between contradiction and lack of evidence.

### Step 8: Database Storage

The completed validation report is stored in SQLite.

The frontend receives the structured result and displays it to the user.

---

## 8. Database Design

VeriKnow Engine uses SQLite for persistent data storage.

### 8.1 Evidence Table

Stores source documents and extracted facts.

| Column | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| title | Text | Evidence document title |
| content | Text | Original evidence content |
| source | Text | Optional source reference |
| created_at | DateTime | Creation timestamp |
| extracted_facts | JSON/Text | Cached extracted facts |

### 8.2 Validations Table

Stores overall claim validation information.

| Column | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| claim | Text | Original submitted claim |
| evidence_ids | JSON/Text | Selected evidence IDs |
| overall_status | Text | Overall validation result |
| confidence | Real | Overall confidence score |
| summary | Text | Validation summary |
| created_at | DateTime | Validation timestamp |

### 8.3 Claim Results Table

Stores individual sub-claim results.

| Column | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| validation_id | Integer | Foreign key |
| claim_text | Text | Individual sub-claim |
| status | Text | Classification |
| confidence | Real | Confidence score |
| explanation | Text | Reasoning |
| supporting_evidence | Text | Relevant evidence quotation |

### Database Relationships

```text
EVIDENCE
   |
   | Selected through evidence_ids
   |
   v
VALIDATIONS
   |
   | One-to-Many
   |
   v
CLAIM_RESULTS
```

---

## 9. Backend API Documentation

The backend exposes RESTful endpoints through FastAPI.

### Health Check

**GET** `/api/health`

Checks whether the backend application is running.

### Evidence Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/evidence` | Add evidence |
| GET | `/api/evidence` | List evidence |
| GET | `/api/evidence/{id}` | Retrieve evidence |
| DELETE | `/api/evidence/{id}` | Delete evidence |

### Claim Validation

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/validate` | Validate a claim |

### Validation History

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/validations` | List past validations |
| GET | `/api/validations/{id}` | Retrieve validation details |

### Dashboard Statistics

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/stats` | Retrieve dashboard statistics |

### Interactive API Documentation

FastAPI provides automatic API documentation.

Once the backend is running:

```text
http://localhost:8000/docs
```

Alternative documentation:

```text
http://localhost:8000/redoc
```

---

## 10. Frontend Application

The frontend provides an interactive interface for managing evidence and validating claims.

### Dashboard

Displays:

- Total evidence documents.
- Total validations.
- Average confidence.
- Unsupported interpretations.
- Recent validation activity.

### Evidence Management Page

Allows users to:

- Add evidence titles.
- Paste evidence content.
- Provide source information.
- Submit documents for fact extraction.
- Review extracted facts.

### Claim Validation Page

Allows users to:

1. Enter a natural language claim.
2. Select one or more evidence documents.
3. Submit the validation request.
4. View individual sub-claim classifications.
5. Review explanations and supporting quotations.

### Validation Results

Each result displays:

- Overall validation status.
- Confidence score.
- Individual sub-claims.
- Evidence-based explanations.
- Supporting quotations.

### History Page

Provides access to previous validation requests and their results.

---

## 11. Installation and Setup

### Prerequisites

Install the following software:

- Python 3.10 or higher.
- Node.js 18 or higher.
- npm.
- Git.
- Visual Studio Code.
- Google Gemini API key.

### Step 1: Clone Repository

```bash
git clone https://github.com/vishakha2121/veriknow-engine.git

cd veriknow-engine
```

### Step 2: Backend Setup

Navigate to the backend folder:

```bash
cd backend
```

Create a virtual environment:

**Windows:**

```powershell
python -m venv venv
```

Activate it:

```powershell
venv\Scripts\activate
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key_here

DATABASE_URL=sqlite:///./db/knowledge_validation.db
```

Replace the placeholder with your own Gemini API key.

Never commit your actual API key to GitHub.

### Step 4: Initialize Database

Run the database initialization script if provided:

```powershell
python -m db.init_db
```

### Step 5: Start Backend Server

```powershell
uvicorn main:app --reload
```

Backend URL:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

### Step 6: Frontend Setup

Open another terminal.

Navigate to the frontend directory:

```powershell
cd frontend
```

Install dependencies:

```powershell
npm install
```

Create a frontend `.env` file if the application uses environment-based API configuration:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the development server:

```powershell
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

### Step 7: Run the Complete Application

Ensure that both servers are running:

| Component | URL |
|---|---|
| React Frontend | http://localhost:5173 |
| FastAPI Backend | http://localhost:8000 |
| Swagger API Docs | http://localhost:8000/docs |

---

## 12. Environment Configuration

### Backend `.env.example`

```env
GEMINI_API_KEY=your_gemini_api_key_here
DATABASE_URL=sqlite:///./db/knowledge_validation.db
```

### Frontend `.env.example`

```env
VITE_API_BASE_URL=http://localhost:8000
```

Keep actual `.env` files private.

---

## 13. Testing Strategy

The project includes a testing structure for evaluating the validation engine and backend APIs.

### Unit Testing

Test individual components:

- Atomic fact extraction.
- Claim decomposition.
- Evidence comparison.
- Status classification.
- Confidence aggregation.
- Validation report generation.

### API Testing

Verify:

- Evidence creation.
- Evidence retrieval.
- Evidence deletion.
- Claim validation.
- Validation history.
- Dashboard statistics.

### Example Test Scenarios

| Test Case | Expected Behavior |
|---|---|
| Fully supported claim | SUPPORTED |
| Partially supported claim | PARTIAL |
| Contradicted claim | CONTRADICTED |
| Unsupported interpretation | UNSUPPORTED |
| Missing relevant evidence | INSUFFICIENT_EVIDENCE |

### Run Tests

```powershell
pytest
```

---

## 14. Example Validation Demonstration

### Input Evidence

```text
The Eiffel Tower is 330 meters tall.
It was completed in 1889.
It is located in Paris, France.
```

### Input Claim

```text
The Eiffel Tower is the tallest building
in the world, was completed in 1889,
and is located in Paris, France.
```

### Expected Validation Analysis

| Sub-claim | Result | Reason |
|---|---|---|
| Eiffel Tower is the tallest building in the world. | UNSUPPORTED | The supplied evidence does not establish this ranking. |
| Eiffel Tower was completed in 1889. | SUPPORTED | The completion year is explicitly mentioned. |
| Eiffel Tower is located in Paris, France. | SUPPORTED | The location is explicitly mentioned. |

### Expected Overall Result

**PARTIAL**

The evidence supports two statements but does not establish the claim about being the tallest building in the world.

This example demonstrates how the system separates supported facts from unsupported interpretations.

---

## 15. Explainable AI and Reliability Considerations

VeriKnow Engine is designed around evidence-grounded reasoning.

Important considerations include:

1. **Evidence Grounding:** Validation decisions should be based on the selected source documents.
2. **Atomic Decomposition:** Complex claims should be evaluated as smaller individual statements.
3. **Traceability:** Every validation result should retain its relationship with the original evidence.
4. **Uncertainty Handling:** Missing information should not automatically be treated as contradictory evidence.
5. **Prompt Design:** Structured prompts should encourage consistent JSON responses.
6. **Caching:** Previously extracted facts should be reused where appropriate.
7. **Error Handling:** Invalid model responses and API failures should be handled safely.
8. **Human Review:** High-impact factual decisions should receive appropriate human verification.

LLM-generated explanations and confidence scores should not be interpreted as guarantees of factual correctness.

---

## 16. Security Considerations

Security is important when working with external AI APIs and user-provided documents.

Recommended practices:

- Store API keys in environment variables.
- Never expose API keys in frontend code.
- Exclude `.env` files from Git.
- Validate incoming API requests.
- Handle unexpected document content safely.
- Configure CORS appropriately.
- Apply reasonable document-size limits.
- Avoid logging sensitive user information.
- Restrict access to database files.
- Treat uploaded evidence as untrusted input.

---

## 17. Performance Optimization

The application incorporates several optimization opportunities:

**Fact Extraction Caching**

Extracted facts are stored in the database to avoid repeatedly processing unchanged evidence.

**Modular Services**

Separating API routes, business logic, and AI integration improves maintainability.

**Lightweight Database**

SQLite minimizes infrastructure overhead for local development.

**CPU-Friendly Architecture**

The application uses external Gemini API inference instead of requiring local GPU-based LLM execution.

**Structured Responses**

JSON-based model responses simplify backend processing and frontend integration.

---

## 18. Limitations

The system has several limitations:

- Validation quality depends on the relevance and reliability of the supplied evidence.
- Gemini may occasionally generate incorrect or inconsistent reasoning.
- Confidence scores require separate calibration before being used as statistical probabilities.
- Conflicting source documents may require additional reconciliation logic.
- Large documents may require chunking and retrieval strategies.
- API availability and usage limits depend on the selected Gemini service configuration.
- The system cannot independently establish universal truth from incomplete evidence.

VeriKnow Engine should therefore be understood as an evidence-based validation assistant, not an infallible fact-checking authority.

---

## 19. Future Enhancements

Potential future development includes:

### Advanced RAG Integration
- Semantic document chunking.
- Vector embeddings.
- FAISS or Pinecone integration.
- Context-aware evidence retrieval.

### Multi-Document Validation
- Compare multiple independent sources.
- Identify conflicting statements.
- Rank evidence relevance.
- Detect inconsistent facts.

### Advanced NLP
- Named Entity Recognition.
- Relationship extraction.
- Temporal reasoning.
- Causal claim detection.
- Semantic entailment analysis.

### Document Processing
- PDF upload and extraction.
- DOCX support.
- Website content ingestion.
- OCR-based document understanding.

### Advanced AI Reliability
- Multi-model validation.
- Cross-model agreement analysis.
- Hallucination detection.
- RAG-based evaluation.
- Human-in-the-loop review.

### Production Deployment
- Docker containerization.
- Cloud deployment.
- PostgreSQL migration.
- Authentication and authorization.
- Monitoring and logging.
- Rate limiting and request tracking.

---

## 20. Learning Outcomes

This project provides practical experience in:

- Generative AI application development.
- Large Language Model integration.
- Natural Language Processing.
- Prompt engineering.
- Semantic claim analysis.
- Atomic fact extraction.
- Evidence-based reasoning.
- Explainable AI.
- REST API development.
- Full-stack application development.
- Database modeling.
- AI response validation.
- End-to-end software engineering.

---

## 21. Interview Discussion Points

The following technical concepts can be discussed during project demonstrations and interviews.

**Q1. What problem does VeriKnow Engine solve?**

It validates natural language claims against supplied evidence and identifies supported, contradicted, and unsupported interpretations.

**Q2. Why did you use Gemini?**

Gemini provides natural language understanding and semantic reasoning capabilities through an external API, avoiding the need for local GPU infrastructure.

**Q3. Why do you decompose claims into atomic sub-claims?**

A complex sentence may contain multiple assertions. Decomposition allows each assertion to be evaluated independently and produces more granular validation results.

**Q4. How do you detect unsupported interpretations?**

The engine compares individual claim components with extracted evidence and identifies assertions that are not established by the available source material.

**Q5. Why did you use SQLite?**

SQLite provides lightweight persistent storage without requiring a separate database server, making it suitable for local development and prototyping.

**Q6. How do you optimize API usage?**

The system caches extracted facts so unchanged evidence does not need to be processed repeatedly.

**Q7. What makes this project explainable?**

Each sub-claim receives a classification, confidence score, reasoning, and relevant evidence quotation, allowing users to inspect the basis of a decision.

---

## 22. Author and Repository

**Developer:** Vishakha Katmore

**GitHub:** [@vishakha2121](https://github.com/vishakha2121)

**Repository:** [VeriKnow Engine](https://github.com/vishakha2121/veriknow-engine)

**Project Category:** Generative AI | NLP | Full-Stack Development | Explainable AI

---

## 23. License

This project is intended for educational, research, and development purposes.

A formal open-source license can be added to the repository by including a `LICENSE` file.

---

## 24. Conclusion

VeriKnow Engine demonstrates how Generative AI and Natural Language Processing can be applied to evidence-based knowledge validation.

By combining atomic fact extraction, claim decomposition, semantic comparison, confidence scoring, and explainable validation reports, the platform provides a structured approach to identifying unsupported interpretations.

The project brings together modern AI engineering and full-stack development to address an important challenge: ensuring that natural language claims remain grounded in available evidence.

**VeriKnow Engine — Validate Claims. Analyze Evidence. Trust Reasoning.**
