# DeshSaathi – Voice-First AI Citizen Companion for Bharat
## System Design Document

---

## 1. System Architecture Overview

DeshSaathi is built on a cloud-native, microservices-based architecture designed for massive scale, high availability, and low-latency voice interactions. The system follows an AI-first design philosophy where voice and natural language processing are core primitives, not afterthoughts.

### Architectural Principles

- **Voice-First**: Optimized for conversational AI with sub-2-second response times
- **Microservices**: Loosely coupled services for independent scaling and deployment
- **Event-Driven**: Asynchronous processing for non-blocking operations
- **API-First**: RESTful and GraphQL APIs for extensibility
- **Multi-Tenancy**: Support for state-specific customizations
- **Offline-First**: Progressive Web App with service workers for low-connectivity scenarios
- **Privacy by Design**: Data minimization and encryption at every layer

### Design Goals

- Handle 10,000+ concurrent voice sessions
- Support 10 million users with 99.5% uptime
- Achieve <2s end-to-end voice response latency
- Scale horizontally across all components
- Maintain data sovereignty and regulatory compliance

---

## 2. High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           CLIENT LAYER                                   │
├─────────────────────────────────────────────────────────────────────────┤
│  Mobile App (PWA)  │  Feature Phone (DTMF)  │  Web Portal  │  WhatsApp  │
└──────────────┬──────────────────────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        API GATEWAY LAYER                                 │
├─────────────────────────────────────────────────────────────────────────┤
│  Load Balancer  │  Rate Limiter  │  Auth Gateway  │  API Router         │
└──────────────┬──────────────────────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      MICROSERVICES LAYER                                 │
├──────────────┬──────────────┬──────────────┬──────────────┬─────────────┤
│   Voice      │   Session    │   Scheme     │  Livelihood  │   Legal     │
│   Service    │   Manager    │   Service    │   Service    │   Service   │
├──────────────┼──────────────┼──────────────┼──────────────┼─────────────┤
│   Skills     │   User       │  Grievance   │ Notification │   Analytics │
│   Service    │   Service    │   Service    │   Service    │   Service   │
└──────────────┴──────────────┴──────────────┴──────────────┴─────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          AI LAYER                                        │
├──────────────┬──────────────┬──────────────┬──────────────┬─────────────┤
│   Speech     │     NLU      │     LLM      │     RAG      │    TTS      │
│   to Text    │   Engine     │   Orchestr.  │   Engine     │   Engine    │
└──────────────┴──────────────┴──────────────┴──────────────┴─────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         DATA LAYER                                       │
├──────────────┬──────────────┬──────────────┬──────────────┬─────────────┤
│  PostgreSQL  │    Redis     │   MongoDB    │   Vector DB  │   S3/Blob   │
│  (Primary)   │   (Cache)    │  (Sessions)  │  (Embeddings)│  (Audio)    │
└──────────────┴──────────────┴──────────────┴──────────────┴─────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL INTEGRATIONS                                 │
├──────────────┬──────────────┬──────────────┬──────────────┬─────────────┤
│  MyScheme    │  AGMARKNET   │   UIDAI      │  DigiLocker  │   SMS/IVR   │
│     API      │     API      │   eKYC       │     API      │   Gateway   │
└──────────────┴──────────────┴──────────────┴──────────────┴─────────────┘
```

---

## 3. Component Architecture

### 3.1 Frontend Layer

#### Mobile App (Progressive Web App)
- **Technology**: React Native / Flutter for cross-platform support
- **Features**:
  - Voice recording with noise cancellation
  - Offline mode with service workers
  - Push notifications
  - Multi-language UI (10+ languages)
  - Accessibility features (screen reader support)
- **State Management**: Redux/MobX for complex state
- **Storage**: IndexedDB for offline data caching
- **Size**: <5MB initial bundle for low-bandwidth users

#### Feature Phone Interface (DTMF)
- **Technology**: Twilio/Exotel IVR integration
- **Features**:
  - DTMF menu navigation
  - Pre-recorded audio prompts
  - SMS fallback for responses
  - Call recording for quality assurance
- **Flow**: Tree-based menu system with 3-level depth

#### Web Portal
- **Technology**: Next.js with server-side rendering
- **Features**:
  - Admin dashboard
  - Scheme catalog browser
  - User profile management
  - Analytics visualization
- **Responsive**: Mobile-first design

### 3.2 Backend Layer

#### API Gateway
- **Technology**: Kong/AWS API Gateway
- **Responsibilities**:
  - Request routing and load balancing
  - Authentication and authorization (JWT)
  - Rate limiting (100 req/min per user)
  - API versioning
  - Request/response transformation
  - Circuit breaker pattern

#### Microservices

**Voice Service**
- Handles audio upload and streaming
- Integrates with STT/TTS engines
- Audio format conversion (opus, mp3, wav)
- Noise reduction preprocessing
- WebRTC support for real-time streaming

**Session Manager**
- Maintains conversation context
- Dialogue state tracking
- Session timeout management (15 min idle)
- Context switching between topics
- Multi-turn conversation handling

**Scheme Service**
- Scheme catalog management
- Eligibility calculation engine
- Application tracking integration
- Document requirement mapping
- Deadline and notification management

**Livelihood Service**
- Mandi price aggregation
- Weather data integration
- MGNREGA work availability
- Loan scheme information
- Market trend analysis

**Legal Service**
- Legal knowledge base queries
- Rights information retrieval
- Complaint filing workflows
- Legal aid center locator
- Case status tracking

**Skills Service**
- Course catalog management
- Training center locator
- Enrollment assistance
- Job market insights
- Career path recommendations

**User Service**
- User profile management
- Aadhaar integration
- Preference storage
- Authentication and authorization
- Consent management

**Grievance Service**
- Complaint registration
- Ticket tracking system
- Escalation workflows
- Status notifications
- Analytics and reporting

**Notification Service**
- Push notifications
- SMS gateway integration
- Email delivery
- WhatsApp Business API
- Scheduled reminders

**Analytics Service**
- User behavior tracking
- Usage metrics aggregation
- Impact measurement
- A/B testing framework
- Reporting dashboards

### 3.3 AI Layer

#### Speech-to-Text Engine
- **Primary**: Whisper (OpenAI) fine-tuned on Indian languages
- **Fallback**: Google Cloud Speech-to-Text
- **Features**:
  - Real-time streaming recognition
  - Batch processing for recorded audio
  - Language detection
  - Accent adaptation
  - Noise robustness
- **Optimization**: Model quantization for faster inference

#### Natural Language Understanding (NLU)
- **Intent Classification**: Fine-tuned BERT/IndicBERT
- **Entity Extraction**: Spacy with custom NER models
- **Sentiment Analysis**: Multilingual sentiment models
- **Language Detection**: FastText language identifier
- **Slot Filling**: CRF-based sequence labeling

#### LLM Orchestration
- **Primary Model**: GPT-4 / Claude for complex reasoning
- **Secondary**: Llama 3 (self-hosted) for cost optimization
- **Prompt Engineering**:
  - System prompts with Indian context
  - Few-shot examples for scheme queries
  - Chain-of-thought for eligibility calculation
  - Safety guardrails for sensitive topics
- **Token Management**: Context window optimization (8K tokens)

#### RAG (Retrieval-Augmented Generation)
- **Vector Database**: Pinecone/Weaviate for embeddings
- **Embedding Model**: multilingual-e5-large
- **Knowledge Sources**:
  - Government scheme documents (5000+ docs)
  - Legal statutes and regulations
  - Agricultural advisories
  - Skill course catalogs
- **Retrieval Strategy**:
  - Semantic search with cosine similarity
  - Hybrid search (dense + sparse)
  - Re-ranking with cross-encoder
  - Context compression for LLM input

#### Text-to-Speech Engine
- **Primary**: Azure TTS / Google Cloud TTS
- **Fallback**: Coqui TTS (open-source)
- **Features**:
  - Neural voices for 10+ Indian languages
  - SSML support for prosody control
  - Voice cloning for consistency
  - Streaming synthesis for low latency
- **Caching**: Pre-generate common responses

### 3.4 Data Layer

#### Primary Database (PostgreSQL)
- **Purpose**: Transactional data, user profiles, schemes
- **Schema**: Normalized relational design
- **Partitioning**: By state/region for query optimization
- **Replication**: Master-slave with read replicas
- **Backup**: Daily full + hourly incremental

#### Cache Layer (Redis)
- **Purpose**: Session data, API responses, rate limiting
- **TTL**: 15 min for sessions, 1 hour for API cache
- **Clustering**: Redis Cluster for high availability
- **Persistence**: RDB snapshots + AOF logs

#### Document Store (MongoDB)
- **Purpose**: Conversation logs, unstructured data
- **Collections**: conversations, feedback, analytics_events
- **Indexing**: Compound indexes on user_id + timestamp
- **Sharding**: Hash-based on user_id

#### Vector Database (Pinecone/Weaviate)
- **Purpose**: Semantic search for RAG
- **Dimensions**: 1024 (multilingual-e5-large)
- **Indexes**: Separate per language for optimization
- **Metadata**: Document source, timestamp, category

#### Object Storage (S3/Azure Blob)
- **Purpose**: Audio recordings, documents, backups
- **Lifecycle**: Auto-delete after 30 days (GDPR compliance)
- **CDN**: CloudFront/Azure CDN for low-latency delivery
- **Encryption**: AES-256 at rest, TLS in transit

---

## 4. AI Architecture

### 4.1 Speech-to-Text Pipeline

```
Audio Input (16kHz, mono)
    ↓
Preprocessing (noise reduction, normalization)
    ↓
Voice Activity Detection (VAD)
    ↓
Language Detection (FastText)
    ↓
STT Model Selection (language-specific)
    ↓
Whisper/Google STT API
    ↓
Post-processing (punctuation, capitalization)
    ↓
Confidence Scoring
    ↓
Text Output + Metadata
```

**Model Details**:
- **Whisper Large-v3**: Fine-tuned on 1000 hours of Indian language audio
- **Accuracy Target**: 90%+ WER for Hindi, 85%+ for regional languages
- **Latency**: <1.5s for 10-second audio clips
- **Fallback**: If confidence <70%, request user confirmation

### 4.2 LLM Processing Pipeline

```
User Query (text)
    ↓
Intent Classification (BERT)
    ↓
Entity Extraction (NER)
    ↓
Context Retrieval (from session)
    ↓
RAG: Semantic Search (Vector DB)
    ↓
Prompt Construction
    ↓
LLM Inference (GPT-4/Llama)
    ↓
Response Validation
    ↓
Post-processing (formatting, translation)
    ↓
Response Text
```

**Prompt Template**:
```
System: You are DeshSaathi, an AI assistant helping Indian citizens access government services. Respond in {language}. Be concise and empathetic.

Context: {retrieved_documents}
User Profile: {user_demographics}
Conversation History: {last_3_turns}

User: {current_query}
