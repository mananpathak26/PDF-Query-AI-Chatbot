This is a Retrieval-Augmented Generation (RAG) application built with Python, LangChain, and Streamlit. It allows users to upload a PDF document and ask specific questions about its content. The AI uses only the provided document context to generate accurate, well-explained answers.

### Key Features

PDF Extraction: Uses pdfplumber to pull text from every page of your uploaded document.


Smart Chunking: Implements RecursiveCharacterTextSplitter to divide text into 1,000-character chunks with a 200-character overlap for better context retention.


Vector Search: Stores text embeddings in a FAISS (Facebook AI Similarity Search) vector database for high-speed retrieval.


MMR Retrieval: Uses Maximal Marginal Relevance (MMR) to find the 4 most relevant and diverse chunks related to your question.


Context-Strict Responses: The AI is strictly guided to only use information from the provided PDF—avoiding "hallucinations" or outside knowledge.

### How It Works (The Logic)
The application follows a standard RAG pipeline:

Document Upload: The user uploads a file via the Streamlit sidebar.

Embedding Generation: Text is converted into numerical vectors using OpenAI’s text-embedding-3-small model.

The Chain:

Retriever: Scans the vector store for content matching the user's question.


Prompt: A custom system message instructs the LLM to be thorough, use bullets for long info, and remain polite if information is missing.

LLM: The gpt-4o-mini model processes the context and question to generate a response.


Output: The StrOutputParser extracts the final text for display in the UI.

To install all of libraries at once to ensure your chatbot runs with the correct versions,add the required versions in file requirements.txt and run the following command in your terminal:

pip install -r requirements.txt