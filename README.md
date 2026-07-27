Monday.com Business Intelligence Agent

Features
Connects to Monday.com API
Reads Deals board
Reads Work Orders board
Cleans missing data
Generates business analytics
AI-powered Q&A using Gemini
Leadership summaries
FastAPI web interface
Tech Stack
Python
FastAPI
Monday GraphQL API
Gemini API
HTML/CSS

Installation
pip install -r requirements.txt
uvicorn app:app --reload
Example Questions
Give me the leadership summary.
Summarize work orders.
Compare deals and work orders.
Architecture
Monday API
      ↓
Cleaner
      ↓
Analytics
      ↓
Gemini
      ↓
FastAPI
      ↓
Browser