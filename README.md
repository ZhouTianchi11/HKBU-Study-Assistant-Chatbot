# HKBU Study Assistant

A RAG-powered AI chatbot for Hong Kong Baptist University students, designed to answer course-related questions and generate personalized study plans.

## ✨ Key Features
- **RAG**: Retrieves relevant documents. Two optional methods: lexical search and neural search
- **Query Rewriting**: Resolves pronouns in multi-turn chats to improve retrieval relevance
- **Dynamic Prompting**: Automatically classifies queries as *info* or *study plan* and applies tailored Chain-of-Thought reasoning
- **Interactive GUI**: Real-time streaming responses with visual CoT breakdown and token analytics
- **Token Analytics**: Visualizes token usage and retrieval relevance
- **COT**: Uses Chain-of-Thought reasoning to generate more accurate responses

## 🛠️ Tech Stack
- **Models**: `gemma3:4b` (generation), `embeddinggemma` (retrieval)
- **Libraries**: LlamaIndex, Ollama, NLTK, CustomTkinter
- **Evaluation**: RAG vs. No-RAG, lexical vs. neural, and query rewriting impact，COT vs. no COT

## 🚀 Quick Start
- Pull models: `ollama pull gemma3:4b embeddinggemma`
- Place PDFs in `./data/`
- Run `all_in_one.ipynb` section by section, do not skip any step.