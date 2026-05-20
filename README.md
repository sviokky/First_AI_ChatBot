# AI Chatbot

## Description
This project is a local AI chatbot built with LangChain, Ollama, and Gradio. It supports tool usage (date + web search) and persistent memory using SQLite with LangGraph checkpointing.

## Features
- Local LLM via Ollama (qwen2.5:3b)
- Web search using Tavily API
- Date tool for current date
- Persistent conversation memory (SQLite)
- Simple web UI with Gradio

## Setup
Install dependencies:
pip install -r requirements.txt

Pull Ollama model:
ollama pull qwen2.5:3b

Create .env file:
TAVILY_API_KEY=your_api_key

## Run
python main.py

## Notes
- Best performance with small models like qwen2.5:3b
- Requires Ollama running locally
- Chat history is stored in chatbot_memory.db
- Web search requires Tavily API key