# AI Chatbot with RAG Implementation

A comprehensive chatbot implementation featuring Retrieval-Augmented Generation (RAG) capabilities, built with modern AI technologies including OpenAI, Ollama, and vector databases.

## 📁 Project Structure

```
├── 1.1-openai/          # OpenAI integration module
├── 1.2-ollama/          # Ollama local LLM integration
├── 3.2-DataIngestion/   # Data processing and ingestion pipeline
├── 3.3-Data Transformer/ # Data transformation utilities
├── 4-Embeddings/        # Text embedding generation
├── 5-VectorStore/       # Vector database operations
├── chatbot/             # Main chatbot application
└── requirements.txt     # Project dependencies
```

## 🚀 Features

- **Multi-LLM Support**: Integration with both OpenAI GPT models and local Ollama models
- **RAG Implementation**: Retrieval-Augmented Generation for enhanced responses
- **Data Pipeline**: Complete data ingestion and transformation workflow
- **Vector Search**: Semantic search capabilities using embeddings
- **Modular Architecture**: Clean separation of concerns across components

## 📋 Prerequisites

- Python 3.8+
- OpenAI API key (for OpenAI integration)
- Ollama installed locally (for local LLM support)
- Vector database (Chroma, Pinecone, or similar)

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <project-directory>
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   ```bash
   # Create .env file
   OPENAI_API_KEY=your_openai_api_key_here
   OLLAMA_BASE_URL=http://localhost:11434
   ```

4. **Install Ollama (if using local models)**
   ```bash
   # Visit https://ollama.ai for installation instructions
   ollama pull llama2  # or your preferred model
   ```

## 🏃‍♂️ Quick Start

1. **Run Data Ingestion**
   ```bash
   python 3.2-DataIngestion/ingest.py
   ```

2. **Generate Embeddings**
   ```bash
   python 4-Embeddings/generate_embeddings.py
   ```

3. **Start the Chatbot**
   ```bash
   python chatbot/app.py
   ```

## 📚 Module Overview

### 1.1-openai/
OpenAI GPT integration for cloud-based language model inference.

### 1.2-ollama/
Local language model integration using Ollama for privacy-focused deployments.

### 3.2-DataIngestion/
Handles various data sources and formats:
- PDF documents
- Text files
- Web scraping
- Database connections

### 3.3-Data Transformer/
Data preprocessing and transformation:
- Text cleaning
- Chunking strategies
- Format normalization

### 4-Embeddings/
Text embedding generation using:
- OpenAI embeddings
- Sentence transformers
- Custom embedding models

### 5-VectorStore/
Vector database operations:
- Document storage
- Similarity search
- Index management

### chatbot/
Main application with:
- User interface
- Query processing
- Response generation
- Chat history

## 🔧 Configuration

Key configuration files:
- `config.py`: Main application settings
- `.env`: Environment variables
- `requirements.txt`: Python dependencies

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For issues and questions:
- Create an issue in the GitHub repository
- Check existing documentation
- Review the troubleshooting guide

## 🔄 Recent Updates

- ✅ Multi-LLM support added
- ✅ RAG implementation completed
- ✅ Vector search optimization
- 🔄 UI improvements in progress

---

**Built with ❤️ using Python, OpenAI, and Ollama**
