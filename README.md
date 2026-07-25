# Student Marks AI Assistant & Data Pipeline

## Overview

The **Student Marks AI Assistant & Data Pipeline** is an automated data ingestion and AI-powered querying system designed for educational institutions. It enables teachers to upload student marks through a simple web interface, automatically processes and stores the data in a relational database, and provides parents with an intelligent chatbot that can answer questions about their child's academic performance using natural language.

Unlike traditional Retrieval-Augmented Generation (RAG) systems, this project uses a **Text-to-SQL AI Agent** built with **n8n**. The agent dynamically generates SQL queries to retrieve data directly from a PostgreSQL database, ensuring **100% mathematical accuracy** when calculating marks, percentages, and grades.

---

# System Architecture

The solution consists of three major components:

## 1. Teacher Upload Portal (Frontend)

A lightweight HTML/JavaScript web application where teachers can:

- Select:
  - Subject
  - Grade
  - Division
  - Exam/Test Type
- Upload a CSV or Excel file containing:
  - Student IDs
  - Student Marks

The frontend sends both the uploaded file and metadata to an **n8n Webhook** using a `multipart/form-data` request.

---

## 2. Data Ingestion Pipeline (n8n)

The ingestion workflow automatically processes teacher uploads and stores them in the database.

### Workflow Steps

1. Receives the `multipart/form-data` request.
2. Extracts records from the uploaded CSV/Excel file.
3. Uses a JavaScript Code node to:
   - Parse each row.
   - Attach metadata received from the webhook:
     - Subject
     - Grade
     - Division
     - Exam Type
     - Date
4. Produces clean, structured student records.
5. Inserts all records into a **Supabase PostgreSQL** database.

---

## 3. Parent AI Assistant (Text-to-SQL)

The Parent AI Assistant is built using **n8n Advanced AI Nodes**.

Instead of using embeddings or vector search, the assistant leverages an LLM (e.g., GPT-4o) with direct access to a PostgreSQL database tool.

### Workflow

1. Parent asks a question in natural language.

   **Example:**

   > "How did my child perform in Math last week?"

2. The AI Agent:

   - Understands the question.
   - Generates an SQL query.
   - Executes the query against the Supabase PostgreSQL database.
   - Retrieves raw marks.

3. The agent:

   - Calculates percentages.
   - Applies the grading rules.
   - Returns a conversational response.

Because calculations are performed directly on structured database records rather than retrieved text chunks, the system provides mathematically accurate results.

---

# Grading Scale

The AI Agent is provided with the following grading context:

| Assessment Type | Maximum Marks |
|-----------------|--------------:|
| Weekly Test     | 10            |
| Master          | 50            |
| Grand           | 80            |
| Surprise        | 15            |

This grading scale enables the agent to correctly calculate percentages regardless of the assessment type.

---

# Data Portability & Extensibility

All student records are stored in a **Supabase PostgreSQL** database rather than an internal AI memory or vector database.

This architecture makes the data portable and reusable across multiple applications.

Possible integrations include:

- Custom RAG applications
- LangChain
- LlamaIndex
- Web dashboards
- BI tools
- Analytics platforms
- Mobile applications
- Custom backend services

Any third-party application can connect directly to the **Supabase Connection Pooling URL** to read student records and build additional analytics or reporting solutions.

---

# Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend | HTML, JavaScript |
| Automation | n8n |
| Database | Supabase PostgreSQL |
| AI | OpenAI GPT-4o (or compatible LLM) |
| Query Engine | Text-to-SQL |
| Data Format | CSV / Excel |

---

# Database Schema

Create the following table inside your Supabase PostgreSQL project.

| Column | Type | Description |
|--------|------|-------------|
| `id` | UUID (Primary Key) | Unique record identifier |
| `student_id` | TEXT | Student identifier |
| `subject` | TEXT | Subject name |
| `grade` | TEXT | Grade/Class |
| `division` | TEXT | Division/Section |
| `test_type` | TEXT | Assessment type |
| `date` | DATE | Test date |
| `marks` | NUMERIC | Marks obtained |

---

# Setup Instructions

## Prerequisites

Before setting up the project, ensure you have:

- An active **n8n** instance
- A **Supabase** project
- A `student_marks` table
- An **OpenAI API Key** (or another compatible LLM provider)

---

## Step 1: Configure the Database

Create the `student_marks` table in your Supabase PostgreSQL database using the schema shown above.

---

## Step 2: Configure the Data Ingestion Workflow

1. Import the **Data Ingestion Pipeline** workflow into n8n.
2. Configure the **Webhook** node to accept binary uploads.
3. Update the **Code** node to map the incoming frontend payload.
4. Connect the **Supabase** node using your project credentials.
5. Test the workflow by uploading a sample CSV/Excel file.

---

## Step 3: Configure the AI Agent

Import the **Parent AI Assistant** workflow.

Configure the PostgreSQL tool to connect using your **Supabase Connection Pooling URL** (Port **6543**).

Provide the AI Agent with a system prompt containing:

- Database schema
- Grading scale
- Privacy policies
- SQL generation instructions
- Response formatting rules

---

## Step 4: Enable Streaming

For the best conversational experience, enable **Streaming** in the AI Agent node.

---

# Privacy & Security

The AI Agent should strictly follow these security rules:

- Only retrieve data for the requested student.
- Never expose records belonging to other students.
- Prevent unauthorized access to sensitive information.
- Validate generated SQL before execution.
- Restrict database permissions to only the required tables.

---

# Key Features

- CSV & Excel upload support
- Automated data ingestion using n8n
- Structured PostgreSQL storage with Supabase
- AI-powered natural language querying
- Accurate percentage calculations using Text-to-SQL
- Easily extensible for dashboards, analytics, and custom RAG applications
- Compatible with LangChain, LlamaIndex, and other AI frameworks

---

# Example Workflow

```text
Teacher
   │
   ▼
Upload CSV/Excel
   │
   ▼
Teacher Portal (HTML/JS)
   │
   ▼
n8n Webhook
   │
   ▼
Extract & Transform Data
   │
   ▼
Supabase PostgreSQL
   │
   ▼
Parent asks a question
   │
   ▼
Text-to-SQL AI Agent
   │
   ▼
Generate SQL
   │
   ▼
Execute Query
   │
   ▼
Calculate Percentage
   │
   ▼
Natural Language Response
```

---

# Future Enhancements

Potential improvements include:

- Student performance analytics dashboard
- Attendance integration
- PDF report generation
- Parent notification system
- Role-based authentication
- Multi-school support
- Historical performance trends
- AI-generated academic insights and recommendations
- Data visualization and BI integrations
