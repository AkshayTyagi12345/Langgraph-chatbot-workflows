LangGraph AI Chatbot

A production-style AI chatbot built using LangGraph for backend workflow orchestration
and Streamlit for the frontend UI. This project demonstrates graph-based chatbot
design along with multiple conversation memory strategies.

--------------------------------------------------

FEATURES

- Interactive chatbot UI built using Streamlit
- Backend conversation workflow implemented with LangGraph
- Graph-based and stateful chatbot architecture
- Frontend and backend clearly separated
- Multiple memory implementations tested using Python notebooks

--------------------------------------------------

FRONTEND

- Developed using Streamlit
- Provides a simple chat interface
- Sends user messages to the LangGraph backend
- Displays chatbot responses in real time

--------------------------------------------------

BACKEND

- Implemented using LangGraph
- Uses graph-based nodes to manage conversation flow
- Handles message routing, state management, and memory
- Designed in a modular and scalable manner

--------------------------------------------------

MEMORY IMPLEMENTATIONS

This project explores different memory options available in LangGraph:

1. In-Memory Storage
   - Conversation data is stored temporarily in memory
   - Useful for testing and development
   - Data is lost when the application restarts

2. SQLite-Based Persistent Memory
   - Uses SQLite for storing conversation history
   - Enables persistence across sessions
   - Suitable for production-like chatbot behavior

--------------------------------------------------

NOTEBOOKS

The repository contains multiple Python notebooks demonstrating:
- Different LangGraph chatbot configurations
- In-memory vs SQLite memory usage
- Stateful and conditional chatbot workflows

These notebooks are mainly used for experimentation and learning.

--------------------------------------------------

TECH STACK

- Python
- LangGraph
- Streamlit
- SQLite
- LLM APIs

--------------------------------------------------

USE CASES

- Conversational AI chatbots
- Stateful LLM applications
- LangGraph learning and experimentation
- Interview-ready GenAI project

--------------------------------------------------

FUTURE ENHANCEMENTS

- Retrieval-Augmented Generation (RAG)
- Tool calling support
- Cloud-based persistent storage
- Authentication and user sessions
- Deployment on cloud platforms

--------------------------------------------------

LICENSE

This project is created for learning and demonstration purposes.
