# All-Purpose Chatbot with RAG and Tool Integration

## This repository contains an all-purpose chatbot built using **LangChain**, **Streamlit**, and **FAISS**. The chatbot supports **retrieval-augmented generation (RAG)**, allowing users to upload PDFs, retrieve contextually relevant information, and interact with various tools like a calculator, stock price fetcher, and web search.

## Features

### Backend

- **PDF Ingestion and Retrieval**: Upload PDFs, split them into chunks, and store them in a FAISS vector store for similarity-based retrieval.
- **Tool Integration**:
  - **Calculator**: Perform basic arithmetic operations.
  - **Stock Price Fetcher**: Fetch real-time stock prices using the Alpha Vantage API.
  - **Web Search**: Perform web searches using DuckDuckGo.
- **State Management**: Maintain conversation context across threads using SQLite-based checkpointing.
- **Graph-Based Workflow**: Use a graph structure to manage chatbot states and tool invocations.

### Frontend

- **Streamlit Interface**: A user-friendly web interface for interacting with the chatbot.
- **Thread Management**: Create, reset, and load chat threads.
- **Conversation History**: Maintain and display message history for each thread.

---

## Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/allpurpose-chatbot.git
   cd allpurpose-chatbot
   ```
2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **Set Up Environment Variables**
   Create a .env file in the root directory and add your API keys:

```
ALPHA_VANTAGE_API_KEY=your_alpha_vantage_api_key
```

---

## Usage

### 1. Start the Backend

The backend is implemented in langgraph_rag_backend.py. It handles PDF ingestion, tool integration, and chatbot state management.

### 2. Run the Frontend

The frontend is implemented in streamlit_rag_frontend_new.py. Launch the Streamlit app:

```bash
streamlit run streamlit_rag_frontend_new.py
```

### 3. Interact with the Chatbot

- **Upload PDFs**: Upload a PDF to enable document-based question answering.
- **Use Tools**: Perform calculations, fetch stock prices, or search the web.
- **Manage Threads**: Create new threads, reset conversations, and load previous threads.

---

## File Structure

```
.
├── langgraph_rag_backend.py       # Backend implementation
├── streamlit_rag_frontend_new.py  # Streamlit-based frontend
├── requirements.txt               # Python dependencies
├── .env                           # Environment variables (not included in repo)
└── README.md                      # Project documentation
```

---

## Example Usage

1. **Upload a PDF**:

   - Drag and drop a PDF file into the Streamlit app.
   - The chatbot will process the document and allow you to query its content.

2. **Ask Questions**:

   - Type a question related to the uploaded document or use one of the tools.

3. **Use Tools**:
   - **Calculator**: Perform operations like addition, subtraction, multiplication, and division.
   - **Stock Price Fetcher**: Get real-time stock prices for symbols like `AAPL` or `TSLA`.
   - **Web Search**: Search the web for additional information.

---

## Dependencies

- **Python 3.8+**
- **LangChain**
- **FAISS**
- **Streamlit**
- **SQLite**
- **Requests**

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

## Contributing

## Contributions are welcome! Feel free to open issues or submit pull requests.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

## Acknowledgments

- [LangChain](https://github.com/hwchase17/langchain)
- [Streamlit](https://streamlit.io/)
- [FAISS](https://github.com/facebookresearch/faiss)

---

Let me know if you need further modifications!
