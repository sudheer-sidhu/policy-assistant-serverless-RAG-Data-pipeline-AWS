# Policy Assistant- Serverless RAG Data pipeline on AWS

Production-style serverless Retrieval-Augmented Generation (RAG) pipeline built on AWS for semantic document search and grounded question answering over enterprise policy PDFs.

The platform automates document ingestion, embedding generation, vector indexing, semantic retrieval, and citation-aware response generation using Amazon Bedrock and OpenSearch Serverless.

---

# Architecture

![Architecture](Architecture.png)

---

# Project Overview

This project implements a fully serverless AI-powered document intelligence system designed for enterprise policy and operations workflows.

Users can upload PDF documents such as employee handbooks, procurement policies, onboarding guides, and compliance documents. The system automatically extracts and chunks text, generates vector embeddings, stores them in a vector index, and enables natural language querying with grounded answers and citations.

The architecture is event-driven, scalable, and optimized for low operational overhead using AWS managed services.

---

# Key Features

- End-to-end serverless RAG architecture
- Automated PDF ingestion pipeline
- Semantic vector retrieval using embeddings
- Citation-aware answer generation
- Event-driven ingestion using S3 triggers
- OpenSearch Serverless vector database
- REST API integration using API Gateway
- Static frontend hosted on Amazon S3
- Bedrock-powered embedding + LLM inference
- Production-style modular Lambda architecture

---

# Business Use Cases

This system can be adapted for:

- Enterprise knowledge assistants
- HR policy assistants
- Legal and compliance search
- Internal documentation retrieval
- Procurement and finance policy Q&A
- Insurance and healthcare document search
- Regulatory and governance systems

---

# Example Query

```text
What approvals are required for purchases above USD 5000?

Example Response:

{
  "answer": "Purchases above USD 5,000 require manager, budget owner, and Finance approval [1].",
  "citations": [
    {
      "citation_id": 1,
      "document_name": "procurement-policy.pdf",
      "page_number": 1
    }
  ]
}


Technical Architecture
1. Document Ingestion Pipeline

PDF Upload
    ->
Amazon S3 Source Bucket
    ->
S3 ObjectCreated Event
    ->
AWS Lambda Ingestion Function
    ->
PDF Text Extraction
    ->
Text Chunking
    ->
Amazon Titan Embeddings
    ->
OpenSearch Serverless Vector Index


Ingestion Workflow:

Admin uploads PDFs into Amazon S3
S3 event triggers ingestion Lambda
Lambda extracts text from PDFs
Text is chunked into semantic sections
Amazon Bedrock Titan generates embeddings
Embeddings indexed into OpenSearch Serverless

2. Question Answering Pipeline:

Frontend UI
    ->
API Gateway
    ->
Query Lambda
    ->
Titan Query Embedding
    ->
OpenSearch Vector Retrieval
    ->
Amazon Nova Lite
    ->
Grounded Response with Citations

Query Workflow:

User submits natural language question
API Gateway invokes query Lambda
Query embedding generated using Titan
OpenSearch retrieves top-k semantic matches
Retrieved context passed into Nova Lite
Final answer generated with citations

| Metric                   | Value                           |
| ------------------------ | ------------------------------- |
| Embedding Model          | Amazon Titan Text Embeddings V2 |
| LLM                      | Amazon Nova Lite                |
| Vector Database          | OpenSearch Serverless           |
| Vector Dimension         | 1024                            |
| Similarity Metric        | Cosine Similarity               |
| Search Engine            | FAISS                           |
| Default Top-K Retrieval  | 5                               |
| Chunk Size               | 1200 characters                 |
| Chunk Overlap            | 180 characters                  |
| Query Lambda Memory      | 1024 MB                         |
| Ingestion Lambda Memory  | 2048 MB                         |
| Query Lambda Timeout     | 60 seconds                      |
| Ingestion Lambda Timeout | 900 seconds                     |
| Architecture Style       | Fully Serverless                |
| API Type                 | HTTP API Gateway                |
| Frontend Hosting         | Amazon S3 Static Website        |
| Runtime                  | Python 3.12                     |


Engineering Decisions:

Why Serverless?

The system uses a fully serverless architecture to:

reduce infrastructure management
support automatic scaling
minimize idle compute costs
simplify deployment and operations

AWS Lambda and managed services remove the need for container orchestration or VM management.

Why OpenSearch Serverless?

OpenSearch Serverless was selected because it provides:

managed vector indexing
semantic similarity search
FAISS vector engine support
automatic scaling
low operational overhead

This avoids maintaining self-hosted vector databases.

Why Retrieval-Augmented Generation (RAG)?

RAG was implemented to:

reduce hallucinations
ground answers in enterprise documents
provide citation-aware responses
support dynamic document updates without model retraining
Why Chunking?

Chunking improves retrieval quality by:

increasing semantic relevance
reducing embedding noise
improving context precision
optimizing token usage during generation
Technology Stack
Cloud & Infrastructure
AWS Lambda
Amazon S3
Amazon API Gateway
Amazon OpenSearch Serverless
AWS IAM
Amazon CloudWatch
AI & NLP
Amazon Bedrock
Titan Text Embeddings V2
Amazon Nova Lite
Vector Search
Semantic Retrieval
Retrieval-Augmented Generation (RAG)
Backend
Python 3.12
Boto3
Frontend
HTML
CSS
JavaScript
Repository Structure
frontend/                 Static S3 website files
lambdas/query_handler/    Lambda handler for RAG queries
lambdas/ingest_handler/   Lambda handler for PDF ingestion
lambdas/shared/           Shared S3, Bedrock, OpenSearch, PDF, RAG code
scripts/                  Build, upload, index, and test helper scripts
data/generated_pdfs/      Generated workshop PDF files
config/settings.yaml      Reference configuration
iam/                      IAM and OpenSearch policy templates
examples/                 Sample questions
Scalability Characteristics

The architecture supports horizontal scalability through:

serverless compute auto scaling
managed vector indexing
event-driven ingestion
decoupled ingestion and retrieval pipelines
stateless Lambda execution
managed API Gateway routing

The platform is optimized for:

low operational overhead
elastic scaling
pay-per-use cost efficiency
Security Considerations
IAM-based least privilege access
OpenSearch data access policies
API Gateway integration controls
Isolated ingestion and query Lambda roles
S3 event-triggered ingestion pipeline

Production recommendations:

CloudFront + Origin Access Control
Private API Gateway endpoints
Cognito authentication
VPC-enabled OpenSearch access
Secrets Manager integration


--------------------------End of the Explanation-------------------------