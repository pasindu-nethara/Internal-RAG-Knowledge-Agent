# Internal RAG Knowledge Agent
 
An n8n-based RAG chatbot for internal company knowledge. Team members ask questions on Telegram. The bot answers using only internal documents stored in Supabase.
 
## What it does
 
- Answers questions from internal SOPs, client trackers, and project briefs
- Runs on Telegram
- Uses Google Drive as the document source
- Auto-updates the knowledge base when files are added or changed
## How it works
 
### 1. Chat Bot
- Telegram message triggers the AI Agent
- Agent uses Google Gemini as the LLM
- Agent searches Supabase Vector Store for context before answering
- No hallucination: if no answer is found, it says so
- Chat memory is stored in Postgres
- Replies are sent back to Telegram in HTML format
### 2. Add Documents to Supabase
- Manual trigger pulls all files from a Google Drive folder
- Each file is sent to the "Update database" sub-workflow
### 3. When New Document Created
- Google Drive trigger detects new files (checks hourly)
- Sends the new file to the "Update database" sub-workflow
### 4. When File Updated
- Google Drive trigger detects updated files (checks hourly)
- Old records for that file are deleted from Supabase
- Updated file is sent to the "Update database" sub-workflow
### 5. Update Database (sub-workflow)
- Downloads the file from Google Drive
- Converts XLSX files to CSV
- Splits and embeds the content using Google Gemini embeddings
- Stores the vectors in Supabase
## Tech stack
 
- n8n (workflow automation)
- Google Gemini (LLM + embeddings)
- Supabase (vector store)
- Postgres (chat memory)
- Google Drive (document source)
- Telegram (chat interface)
## Files
 
- `Internal_RAG_Knowledge_Agent.json` — main workflow (Telegram bot + Drive triggers)
- `Update_database.json` — sub-workflow that embeds and stores documents
## Setup
 
1. Import both JSON files into n8n
2. Add credentials: Google Drive, Google Gemini (PaLM), Supabase, Postgres, Telegram
3. Set your Google Drive folder ID in both Drive Trigger nodes
4. Create a `documents` table in Supabase for vector storage
5. Activate the workflows
