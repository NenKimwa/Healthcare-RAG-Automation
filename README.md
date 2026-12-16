

# Healthcare RAG & Workflow Automation

### Retrieval-Augmented Generation | n8n | OpenAI | Supabase | PostgreSQL | pgvector

A healthcare technology portfolio project exploring how Retrieval-Augmented Generation (RAG), meaning-based search and workflow automation can support access to structured healthcare information.

**Project status:** Portfolio documentation and independent demonstration development.

## 1. Project Overview

Healthcare organisations manage large volumes of information relating to services, appointments, administrative procedures, policies and frequently asked questions.

Retrieving relevant information consistently can be challenging when knowledge is distributed across multiple documents and information sources.

This project explores a RAG based approach that combines meaning-based information retrieval with AI generated responses to support more consistent information delivery.

The proposed architecture connects workflow automation, vector search and language models to retrieve relevant context before generating a response.

## 2. Technology Stack

| Component           | Technology  | Purpose                           |
| ------------------- | ----------- | --------------------------------- |
| Workflow automation | n8n         | Workflow orchestration            |
| Embeddings          | OpenAI API  | Text-to-vector conversion         |
| Language model      | GPT-4o-mini | Context-aware response generation |
| Database platform   | Supabase    | Database hosting and API access   |
| Database            | PostgreSQL  | Structured knowledge storage      |
| Vector search       | pgvector    | Semantic similarity retrieval     |
| Integration         | REST APIs   | Service communication             |
| Workflow logic      | JavaScript  | Data processing and automation    |

## 3. Proposed System Architecture

```text
Incoming User Query
        |
        v
   n8n Workflow
        |
        v
  Query Embedding
    OpenAI API
        |
        v
  Vector Search
 PostgreSQL + pgvector
        |
        v
 Relevant Knowledge
      Retrieval
        |
        v
  Dynamic Prompt
   Construction
        |
        v
   Language Model
        |
        v
  Response Processing
        |
        v
 Response or Human Review
```

The architecture separates knowledge retrieval from response generation, allowing the language model to use relevant information as context.

## 4. Knowledge Base Design

A structured knowledge base can organise information into smaller, searchable content units.

A proposed generic schema includes:

| Field        | Purpose                   |
| ------------ | ------------------------- |
| `id`         | Unique record identifier  |
| `chunk_name` | Knowledge unit identifier |
| `category`   | Content classification    |
| `keywords`   | Search-related terms      |
| `content`    | Knowledge text            |
| `embedding`  | Vector representation     |
| `created_at` | Record creation timestamp |

Possible knowledge categories include:

- General healthcare information
- Services and procedures
- Administrative procedures
- Frequently asked questions
- Policies and guidelines
- Escalation guidance

The schema is illustrative and is not a copy of any employer's internal database.

## 5. Embedding Generation

Text embeddings represent textual information as numerical vectors.

The OpenAI Embeddings API can convert incoming queries into vector representations that can be compared with stored knowledge embeddings.

**Example model:** `text-embedding-3-small`

The retrieval process uses semantic similarity to identify potentially relevant content rather than relying exclusively on exact keyword matches.

## 6. Semantic Search with PostgreSQL and pgvector

PostgreSQL with pgvector supports similarity based retrieval of stored embeddings.

An illustrative cosine distance query is:

```sql
SELECT
    id,
    chunk_name,
    category,
    content,
    1 - (embedding <=> query_embedding) AS similarity
FROM healthcare_knowledge_base
ORDER BY embedding <=> query_embedding
LIMIT 5;
```

This example demonstrates how a query embedding can be compared with stored vectors.

In a complete implementation, retrieval thresholds, metadata filters, access controls and result limits should be configured and evaluated against the knowledge base.

## 7. Prompt Construction and Response Generation

After retrieving relevant knowledge, a prompt can combine the user's question with the retrieved context.

The language model can then generate a response informed by the available information.

Important prompt-design considerations include:

- Grounding responses in retrieved information.
- Avoiding unsupported claims.
- Communicating clearly when information is unavailable.
- Maintaining consistent response formatting.
- Providing appropriate escalation instructions.
- Avoiding unsupported medical advice.

## 8. Workflow Automation

n8n can orchestrate the different stages of a RAG workflow.

A typical workflow may include:

1. Receive an incoming query.
2. Validate and process the message.
3. Generate a query embedding.
4. Retrieve relevant knowledge.
5. Construct the language model prompt.
6. Generate a response.
7. Process the response.
8. Return the response or route the case for human review.

## 9. Healthcare Safety Considerations

Healthcare information systems require appropriate safeguards.

A responsible design should consider:

- Avoiding AI generated diagnoses.
- Avoiding unsupported prescribing recommendations.
- Avoiding independent interpretation of medical results.
- Escalating emergency related enquiries.
- Routing clinically sensitive questions to qualified professionals.
- Communicating uncertainty when relevant information is unavailable.
- Protecting personal and sensitive information.

These are design considerations, not claims of clinical validation or regulatory certification.

## 10. Key Technical Concepts

This project explores the following engineering concepts:

- Retrieval Augmented Generation (RAG)
- Text embedding generation
- Vector databases
- Semantic search
- PostgreSQL database operations
- REST API integration
- Workflow orchestration
- Dynamic prompt engineering
- AI response processing
- Human in the loop workflows

## 11. Future Development

Planned areas for independent demonstration and evaluation include:

- Building a synthetic healthcare knowledge dataset.
- Implementing a standalone n8n workflow.
- Connecting a demonstration database.
- Evaluating semantic retrieval quality.
- Testing response grounding.
- Evaluating healthcare safety scenarios.
- Adding retrieval monitoring and logging.
- Documenting performance and limitations.

These are proposed development activities and should not be interpreted as completed features.

## 12. Privacy and Responsible Development

This repository is intended for public technical learning and portfolio demonstration.

It must not contain:

- Patient records or identifiable health information.
- Real patient conversations.
- Confidential business information.
- Internal workplace workflow exports.
- Private staff or organisational contact details.
- Bank details or payment instructions.
- API keys, access tokens or credentials.
- Private database connection strings or webhook URLs.

All demonstration datasets, configurations, screenshots and examples should be independently created or appropriately authorised before publication.

---

## Author

**Nenkimwa Gokop**

Healthcare AI Automation Engineer | Digital Health | Healthcare Analytics

- [GitHub](https://github.com/NenKimwa)
- [LinkedIn](https://www.linkedin.com/in/nenkimwagokop)
- [YouTube](https://www.youtube.com/@NenkimwaAIAutomation)

*Bridging healthcare operations and intelligent technology, one solution at a time.*

