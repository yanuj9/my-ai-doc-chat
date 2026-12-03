# AI Document Assistant (RAG)

A Retrieval-Augmented Generation (RAG) application built with **Next.js 15**, **Google Gemini 2.5 Flash**, and **PostgreSQL (`pgvector`)**. Upload large PDF documents, index them into a 3,072-dimensional vector store, and query them in real time with context-grounded answers.

---

## Core Capabilities

- **Client-Side PDF Extraction:** Parses multi-hundred-page PDFs directly in the browser using `pdfjs-dist` (Legacy build) with a custom `ReadableStream` async iterator polyfill—preventing server-side memory exhaustion.
- **Semantic Chunking & Throttled Ingestion:** Splits extracted text via LangChain's `RecursiveCharacterTextSplitter` (1,000-char chunks, 200-char overlap) and uploads in throttled 10-chunk batches to respect API rate limits.
- **High-Dimensional Vector Search:** Uses `gemini-embedding-001` (3,072 dimensions) paired with cosine similarity (`<=>`) in Supabase `pgvector` for top-K context retrieval.
- **Strict Data Isolation & Integrity:** Multi-tenant isolation enforced via **Clerk Auth** and PostgreSQL **Row-Level Security (RLS)**, with `ON DELETE CASCADE` constraints ensuring document deletions purge all associated vector chunks atomically.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 15 (App Router), React, Tailwind CSS, Lucide Icons |
| **Authentication** | Clerk |
| **AI & Embeddings** | Google Gemini 2.5 Flash, Gemini Embedding-001 (`3072` dims), LangChain |
| **Database & Vector Store** | Supabase (PostgreSQL + `pgvector`) |
| **Document Parsing** | `pdfjs-dist` (Client-side) |

---

## Local Setup

### 1. Clone & Install

```bash
git clone https://github.com/yanuj9/my-ai-doc-chat.git
cd my-ai-doc-chat
npm install
```

### 2. Configure Environment Variables

Create a `.env.local` file in the root directory:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Google Gemini
GEMINI_API_KEY=your-gemini-api-key
```

### 3. Initialize Supabase Schema

Run the following SQL in your **Supabase SQL Editor** to configure tables, cascading deletes, RLS policies, and the cosine similarity RPC function:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE IF NOT EXISTS chats (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id TEXT NOT NULL,
  document_name TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS document_sections (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  chat_id UUID NOT NULL,
  content TEXT,
  embedding VECTOR(3072),
  CONSTRAINT fk_chat
    FOREIGN KEY(chat_id)
    REFERENCES chats(id)
    ON DELETE CASCADE
);

ALTER TABLE chats ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_sections ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can manage their own chats"
ON chats FOR ALL
USING (auth.uid()::text = user_id);

CREATE POLICY "Sections are managed via parent chat"
ON document_sections FOR ALL
USING (
  EXISTS (
    SELECT 1 FROM chats
    WHERE chats.id = document_sections.chat_id
  )
);

CREATE OR REPLACE FUNCTION match_documents (
  query_embedding VECTOR(3072),
  match_threshold FLOAT,
  match_count INT,
  p_chat_id UUID
)
RETURNS TABLE (id UUID, content TEXT, similarity FLOAT)
LANGUAGE plpgsql AS $$
BEGIN
  RETURN QUERY
  SELECT
    document_sections.id,
    document_sections.content,
    1 - (document_sections.embedding <=> query_embedding) AS similarity
  FROM document_sections
  WHERE document_sections.chat_id = p_chat_id
  AND 1 - (document_sections.embedding <=> query_embedding) > match_threshold
  ORDER BY document_sections.embedding <=> query_embedding
  LIMIT match_count;
END;
$$;
```

### 4. Run Locally

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

---

## Local Demo

## Demo from local

<img width="1512" height="982" alt="Screenshot 2026-04-28 at 3 59 28 PM" src="https://github.com/user-attachments/assets/8c7cf755-464c-4773-aa08-0e52cde19857" />
<img width="1512" height="982" alt="Screenshot 2026-04-28 at 3 57 24 PM" src="https://github.com/user-attachments/assets/8d866cae-af4b-4cf1-a83f-26bf5272f59c" />
<img width="1512" height="982" alt="Screenshot 2026-04-28 at 3 51 24 PM" src="https://github.com/user-attachments/assets/92d98918-60ff-4ae8-9ab4-2fb32368445c" />
<img width="1512" height="982" alt="Screenshot 2026-04-28 at 3 54 32 PM" src="https://github.com/user-attachments/assets/b3ab8658-e07a-4570-b265-d6314a1c6f5d" />
<img width="1512" height="982" alt="Screenshot 2026-04-28 at 3 56 39 PM" src="https://github.com/user-attachments/assets/014d3fa0-68ad-495a-afc9-8144b3699873" />
<img width="1512" height="982" alt="Screenshot 2026-04-28 at 3 55 32 PM" src="https://github.com/user-attachments/assets/52a6026b-2fa6-4f57-a975-9fa36b355656" />

Out of context question - gets a grounded response
<img width="1512" height="982" alt="Screenshot 2026-04-28 at 3 55 48 PM" src="https://github.com/user-attachments/assets/13a57963-f7e7-4e22-a5da-48ba7708eae2" />



