# LangGraph Chatbot

A conversational AI chatbot built using **LangGraph, LangChain, OpenAI, and Streamlit**.

The project demonstrates how to build a stateful conversational application using LangGraph, with support for multiple conversation threads and real-time AI response streaming.

## Features

- Conversational AI powered by OpenAI GPT-4o-mini
- LangGraph StateGraph-based chatbot workflow
- Conversation state management using LangGraph checkpointers
- Multiple conversation threads
- Create and switch between conversations
- Real-time token streaming
- Streamlit-based interactive chat interface

## Tech Stack

- Python
- LangGraph
- LangChain
- OpenAI API
- Streamlit

## Project Structure

```text
LangGraph-Chatbot/
├── app.py
├── langgraph_tool_backend.py
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup and Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/LangGraph-Chatbot.git
   cd LangGraph-Chatbot
   ```

2. Create a virtual environment:

   ```bash
   python3 -m venv venv
   ```

3. Activate the environment:

   **macOS/Linux:**
   ```bash
   source venv/bin/activate
   ```

   **Windows:**
   ```bash
   venv\Scripts\activate
   ```

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Create a `.env` file and add your OpenAI API key:

   ```env
   OPENAI_API_KEY=your_openai_api_key
   ```

6. Run the application:

   ```bash
   streamlit run app.py
   ```

## How It Works

The application uses LangGraph's StateGraph to define a simple conversational workflow.

- `ChatState` maintains the conversation messages.
- `add_messages` manages message updates in the graph state.
- `chat_node` invokes the OpenAI language model.
- `InMemorySaver` checkpoints conversation state using thread IDs.
- Streamlit manages the frontend and displays streamed AI responses.

## Future Improvements

- Persistent conversation storage
- Database integration
- Conversation deletion and management
- Improved error handling
- Additional LangGraph nodes and tools

## Author

**Aneesh Pal**

[GitHub](https://github.com/AneeshPal) | [LinkedIn](https://linkedin.com/in/aneesh-pal-b84014312)