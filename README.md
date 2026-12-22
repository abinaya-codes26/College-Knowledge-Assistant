# College Knowledge Assistant 📚

A document-based AI chatbot built using **Retrieval-Augmented Generation (RAG)** and **Google Gemini File Search**.

The application allows users to ask questions about college information documents and receive answers based on the uploaded content.

## 🎯 Project Objective

The goal of this project is to build an AI assistant that retrieves relevant information from documents before generating answers.

Unlike a basic chatbot, this approach helps provide document-grounded answers and handle questions whose information is missing from the uploaded document.

## ⚙️ Technologies Used

- Python
- Google Colab
- Google Gemini API
- Gemini File Search
- Retrieval-Augmented Generation (RAG)

## 🔄 How It Works

1. Upload a college information document.
2. Gemini File Search processes and indexes the document.
3. A user asks a question.
4. Relevant information is retrieved from the document.
5. Gemini generates an answer using the retrieved information.

## ✨ Features

- Document-based question answering.
- Retrieval of relevant information.
- Semantic search using embeddings.
- Answers grounded in uploaded documents.
- Handles questions when information is unavailable.
- Source references for retrieved information.

## 🧪 Sample Tests

| Question | Expected Result |
|---|---|
| How many books can a student borrow? | 3 books at a time |
| What is the annual hostel fee? | Rs. 60,000 |
| Who is the college sports coach? | Information not available in the document |

## 🛠️ How to Run

1. Open the notebook in Google Colab.
2. Create a Gemini API key using Google AI Studio.
3. Add the API key to Colab Secrets using the name `GEMINI_API_KEY`.
4. Enable notebook access to the secret.
5. Run the notebook cells in order.
6. Upload a document and ask questions about its content.

## 📌 Key Concepts Learned

- Retrieval-Augmented Generation (RAG)
- Document chunking
- Text embeddings
- Semantic search
- Information retrieval
- AI response generation
- Grounding and hallucination reduction

## 🚀 Future Improvements

- Support multiple document formats.
- Allow users to upload their own documents.
- Improve answer accuracy and source citations.
- Build a simple web-based user interface.

## 👩‍💻 Author

**Abinaya Vairamuthu**

Computer Science and Engineering Student

Interested in Artificial Intelligence, Generative AI, LLMs and RAG.

---

*This project was built as a hands-on learning project to understand and implement the fundamentals of Retrieval-Augmented Generation.*
