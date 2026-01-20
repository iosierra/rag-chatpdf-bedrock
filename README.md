# AWS Bedrock Chat with PDF 🚀

This is a Streamlit-based RAG (Retrieval-Augmented Generation) application that allows users to interact with their PDF documents using **Amazon Bedrock**. The application indexes PDF content into a **FAISS** vector store and provides answers using advanced LLMs like **Llama 2** and **Claude/AI21**.

## 🛠 Tech Stack

* **LLM Provider:** Amazon Bedrock
* **Embeddings:** Amazon Titan Embeddings (`amazon.titan-embed-text-v1`)
* **Orchestration:** LangChain
* **Vector Database:** FAISS (Facebook AI Similarity Search)
* **Frontend:** Streamlit
* **Language:** Python 3.9+

---

## 📋 Features

* **Local PDF Ingestion:** Loads documents from a local `/data` directory.
* **Smart Chunking:** Uses `RecursiveCharacterTextSplitter` to maintain context across large PDF pages.
* **Vector Persistence:** Saves the FAISS index locally to avoid re-processing data on every query.
* **Model Comparison:** Toggle between different LLM backends (Meta Llama 2 vs. Claude/AI21) to compare accuracy and tone.

---

## ⚙️ How it Works

1. **Data Ingestion:** The `PyPDFDirectoryLoader` reads all files in the `/data` folder.
2. **Splitting:** Text is broken into 10,000-character chunks with a 1,000-character overlap to ensure no context is lost at the boundaries.
3. **Embedding:** Amazon Titan converts text chunks into high-dimensional vectors.
4. **Retrieval:** When a question is asked, the system performs a similarity search in the FAISS index to find the 3 most relevant chunks ().
5. **Generation:** The relevant chunks and the user's question are formatted into a custom prompt and sent to the chosen Bedrock LLM.

---

## 🚀 Getting Started

### 1. Prerequisites

* An **AWS Account** with Bedrock access enabled for the models:
* `amazon.titan-embed-text-v1`
* `meta.llama2-70b-chat-v1`
* `ai21.j2-mid-v1`


* AWS CLI configured on your machine (`aws configure`).

### 2. Installation

Clone this repository and install the required dependencies:

```bash
git clone https://github.com/iosierra/rag-chatpdf-bedrock.git
cd rag-chatpdf-bedrock
pip install -r requirements.txt

```

> **Note:** Ensure your `requirements.txt` includes: `boto3`, `langchain`, `langchain_community`, `faiss-cpu`, `pypdf`, `streamlit`, and `numpy`.

### 3. Setup Folders

Create a directory named `data` in the root folder and place your PDF files inside it:

```bash
mkdir data
# Move your PDFs into the data folder

```

---

## 💻 How to Use

1. **Run the application:**
```bash
streamlit run app.py

```


2. **Initialize the Database:**
* In the sidebar, click the **"Vectors Update"** button.
* The app will read the PDFs, generate embeddings, and save a local folder called `faiss_index`.


3. **Ask Questions:**
* Type your question in the main text input field.
* Click **"Claude Output"** or **"Llama2 Output"** to generate a response based on your document's context.



---

