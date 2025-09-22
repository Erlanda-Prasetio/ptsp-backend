# PTSP RAG Backend API

Intelligent backend API for Central Java DPMPTSP (Pelayanan Terpadu Satu Pintu) services using advanced RAG (Retrieval-Augmented Generation) with hybrid search capabilities.

## 🚀 Features

### 🧠 **Hybrid RAG System**
- **Progressive Fallback Strategy**: Vector Search → Enhanced Vector → Internet Search
- **Quality-Based Routing**: Smart selection based on confidence scores
- **Internet Search Fallback**: DuckDuckGo integration for external knowledge
- **20-Second Timeout Management**: Optimized response times

### 🔧 **Technical Stack**
- **FastAPI**: High-performance async web framework
- **Supabase**: Vector database with PostgreSQL backend
- **OpenRouter**: LLM API integration with retry logic
- **Sentence Transformers**: Local embedding generation
- **Production Ready**: Docker, Railway, and Render deployment

### 📊 **Performance**
- **75% Accuracy**: Enhanced RAG system with semantic chunking
- **551 Knowledge Chunks**: Comprehensive PTSP documentation
- **Smart Quality Assessment**: Confidence and similarity thresholds
- **Retry Logic**: Exponential backoff for service resilience

## 🚀 Quick Start

### 1. Environment Setup
```bash
# Copy environment template
cp .env.template .env

# Add your API keys to .env:
# OPENROUTER_API_KEY=your_key_here
# SUPABASE_URL=your_supabase_url
# SUPABASE_ANON_KEY=your_supabase_key
```

### 2. Installation
```bash
# Install dependencies
pip install -r requirements.txt

# Run locally
python rag_api_production.py
```

### 3. Access API
- **API**: http://localhost:8001
- **Docs**: http://localhost:8001/docs
- **Health**: http://localhost:8001/health

## 🌐 Deployment

### Railway (Recommended)
```bash
# Connect to Railway
railway login
railway link
railway up
```

### Docker
```bash
# Build and run
docker-compose up --build
```

### Manual Deployment
See [DEPLOYMENT.md](./DEPLOYMENT.md) and [RAILWAY_DEPLOY.md](./RAILWAY_DEPLOY.md) for detailed instructions.

## 📡 API Endpoints

### Chat Endpoint
```bash
POST /chat
{
  "messages": [
    {"role": "user", "content": "Apa itu DPMPTSP Jawa Tengah?"}
  ]
}
```

### Health Check
```bash
GET /health
```

### Suggestions
```bash
GET /suggestions
```

## 🔧 Configuration

### Environment Variables
| Variable | Description | Required |
|----------|-------------|----------|
| `OPENROUTER_API_KEY` | OpenRouter API key | ✅ |
| `SUPABASE_URL` | Supabase project URL | ✅ |
| `SUPABASE_ANON_KEY` | Supabase anonymous key | ✅ |
| `VECTOR_BACKEND` | Vector storage backend | ✅ |
| `EMB_MODEL` | Embedding model name | ✅ |

### Hybrid RAG Configuration
- **Vector Timeout**: 5 seconds
- **Enhanced Timeout**: 10 seconds  
- **Internet Timeout**: 5 seconds
- **Total Timeout**: 20 seconds
- **Quality Thresholds**: Similarity 0.65, Confidence 0.75

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   FastAPI       │    │   Hybrid RAG     │    │   Supabase      │
│   Production    │───▶│   System         │───▶│   Vector DB     │
│   Server        │    │                  │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                       ┌──────────────────┐
                       │   Internet       │
                       │   Search         │
                       │   (DuckDuckGo)   │
                       └──────────────────┘
```

## 🔄 Development

### Running Tests
```bash
# Run specific tests
python test_enhanced_rag.py
python test_ptsp_hybrid.py
```

### Local Development
```bash
# Development server with reload
uvicorn rag_api:app --reload --port 8001
```

## 📝 License

MIT License - see [LICENSE](LICENSE) for details.

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch  
5. Create Pull Request

## 📞 Support

For issues and questions:
- **Repository**: https://github.com/Erlanda-Prasetio/ptsp-backend
- **Documentation**: [DEPLOYMENT.md](./DEPLOYMENT.md)
- **Railway Guide**: [RAILWAY_DEPLOY.md](./RAILWAY_DEPLOY.md)

---

**Built with ❤️ for Central Java DPMPTSP Services**