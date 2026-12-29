# Hi, I'm Siddhesh Jajurley

I build AI systems in Python: language models and other deep learning methods written from scratch in PyTorch, LLM agents, document AI, and retrieval-augmented chatbots.

Projects marked 🔒 are in private repositories, so they have no link.

## Models built from scratch in PyTorch

| Project | What it is | Built with |
|---|---|---|
| **MiniGPT** 🔒 | A small GPT-style language model for the TinyStories dataset: tokenizer training, causal attention with rotary positions, training loop, sampling, and a key/value cache that makes generation on a CPU 2 to 8 times faster. | PyTorch |
| **MiniRewrite** 🔒 | An encoder-decoder Transformer for rewriting text by task, tone and style. The architecture and training pipeline are complete and tested; training on real data comes next. | PyTorch |
| **MiniRL** 🔒 | Q-learning, DQN and PPO. PPO reaches the maximum score of 500 on CartPole with all three seeds. Includes my own platform game as a training environment. | PyTorch, Gymnasium |
| **MiniNeRF** 🔒 | 3D reconstruction from photos: NeRF, hash grids, Gaussian splatting, and mesh export. The NeRF reaches 33.24 dB on the Lego test scene at 800×800. | PyTorch, NumPy |

## AI systems

| Project | What it does | Built with |
|---|---|---|
| **DocuMind** 🔒 | Reads invoices and receipts from PDFs, scans and phone photos, and links every value to its place on the page. Anything it isn't sure about goes to a person for review. | FastAPI, PostgreSQL, Tesseract, RapidOCR, Docker |
| **IncidentLens** 🔒 | An LLM agent that investigates failures in a small microservice system and reports the likely cause with evidence. In development: it named the right cause in 25 of 30 recorded faults, while my hand-written rules got all 30. | Python, MCP, Docker |
| **SecondLook** 🔒 | A camera-only drone that visits a building twice and reports what changed. Early stage, in simulation: it flies without GPS, using its own position estimate. | PX4, OpenCV, RAFT-Stereo, Docker |

## Retrieval and LLM projects

| Project | What it does | Built with |
|---|---|---|
| [User Persona & RAG Chatbot](https://github.com/SiddheshJajurley/project1) | Answers questions about a history of conversations, offline. Tracks how a user's mood and tone change over time, and flags answers that contradict each other. | scikit-learn, FAISS, VADER, Streamlit |
| [PDF question answering](https://github.com/SiddheshJajurley/Rag-base-project-/tree/HEAD/ProductionGradeRAGPythonApp) | Loads PDFs into a vector database through throttled background jobs, then answers questions with a local model. | FastAPI, Inngest, LangChain, Qdrant, Ollama |
| [Sales Insight Bot](https://github.com/SiddheshJajurley/Rag-base-project-/tree/HEAD/call%20classifier) | Reads sales call transcripts and reports sentiment, outcome, and meetings booked. Runs on a local model. | FLAN-T5, Streamlit |

## Machine learning projects

| Project | What it does | Built with |
|---|---|---|
| [News Recommender](https://github.com/SiddheshJajurley/AI-Personalised-News-Recommender) | Fetches live news and recommends articles based on your interests and reading history. | SBERT, FAISS, Streamlit |
| [Customer Churn Prediction](https://github.com/SiddheshJajurley/Customer_Chun_Prediction) | Predicts which telecom customers are likely to leave, using the Telco churn dataset. | scikit-learn, imbalanced-learn |
| [Fake News Detector](https://github.com/SiddheshJajurley/fake-news-detector) | Labels a headline or article as fake or real in a web app. | TF-IDF, logistic regression, Streamlit |
| [Book Recommender](https://github.com/SiddheshJajurley/Book-Recommender) | Suggests books similar to one you search for. | TF-IDF, cosine similarity |
| [Digit Recognizer](https://github.com/SiddheshJajurley/digit-recognizer) | Recognizes handwritten digits from an image. | SVM, scikit-learn, Streamlit |

## Tools I use

**Language:** Python<br>
**Machine learning:** PyTorch, scikit-learn, pandas, NumPy, OpenCV<br>
**LLMs and retrieval:** LangChain, FAISS, Qdrant, Ollama, Sentence Transformers<br>
**Apps and infrastructure:** FastAPI, Streamlit, PostgreSQL, Docker
