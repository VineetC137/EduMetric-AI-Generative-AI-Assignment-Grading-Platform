# EduMetric-AI-Generative-AI-Assignment-Grading-Platform

An AI-powered educational platform for automated assignment grading and student assessment.

**Created by: Vineet Chaudhary**

## Overview

EduMetric is a comprehensive educational management system that leverages Large Language Models (LLMs) to provide intelligent, automated grading of student assignments. The platform supports multiple grading modes, batch processing, and provides detailed feedback to help students improve their work.

## Features

- **Automated Assignment Grading**: AI-powered grading using Google Gemini and Groq LLM providers
- **Multi-Format Support**: Process text submissions and documents (PDF, DOCX)
- **Flexible Grading Modes**: Customizable grading criteria and marking schemes
- **Batch Processing**: Handle multiple submissions efficiently with Celery task queues
- **Role-Based Access**: Separate interfaces for teachers and students
- **Real-time Monitoring**: Track grading progress with Flower monitoring
- **Secure Authentication**: JWT-based authentication with Supabase integration
- **Performance Metrics**: Built-in monitoring with Prometheus instrumentation

## Tech Stack

### Backend
- **FastAPI**: Modern, fast web framework for building APIs
- **PostgreSQL**: Primary database with SQLAlchemy ORM
- **Redis**: Caching and message broker for background tasks
- **Celery**: Distributed task queue for async grading operations
- **Supabase**: Authentication and real-time database features

### AI/ML
- **LangChain**: Framework for LLM application development
- **Google Gemini**: Primary LLM provider for grading
- **Groq**: Alternative LLM provider for enhanced performance
- **Text Processing**: Advanced text chunking and extraction utilities

### Infrastructure
- **Docker**: Containerized Redis service
- **Alembic**: Database migration management
- **Flower**: Celery task monitoring interface
- **Prometheus**: Application metrics and monitoring

## Project Structure

```
├── backend/
│   ├── app/
│   │   ├── core/          # Configuration, security, and core services
│   │   ├── db/            # Database configuration and models
│   │   ├── dependencies/  # FastAPI dependency injection
│   │   ├── models/        # SQLAlchemy database models
│   │   ├── routers/       # API endpoint definitions
│   │   ├── schemas/       # Pydantic data models
│   │   ├── services/      # Business logic layer
│   │   ├── tasks/         # Celery background tasks
│   │   └── utils/         # Utility functions and helpers
│   ├── alembic/           # Database migrations
│   └── requirements.txt
├── docker-compose.yml     # Docker services configuration
├── pyproject.toml         # Project dependencies and metadata
└── README.md
```

## Core Models

- **Assignment**: Course assignments with grading criteria and due dates
- **Submission**: Student submissions linked to assignments
- **GradingResult**: AI-generated grades and feedback
- **User**: Student and teacher accounts with role-based access
- **Teacher**: Extended user model with teaching permissions

## Quick Start

### Prerequisites

- Python 3.13+
- PostgreSQL database
- Redis server
- Supabase account
- Google Gemini API key
- Groq API key (optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd edu-enhanced
   ```

2. **Install dependencies**
   ```bash
   pip install -e .
   ```

3. **Start Redis service**
   ```bash
   docker-compose up -d redis
   ```

4. **Set up environment variables**
   Create a `.env` file with the following configuration:
   ```env
   # Database
   DATABASE_URL=postgresql://user:password@localhost/edumetric
   
   # Supabase
   SUPABASE_URL=your_supabase_url
   SUPABASE_PUBLISHABLE_KEY=your_publishable_key
   SUPABASE_SECRET_KEY=your_secret_key
   
   # AI Providers
   GEMINI_API_KEY=your_gemini_api_key
   GROQ_API_KEY=your_groq_api_key
   
   # Redis & Celery
   REDIS_URL=redis://localhost:6379
   CELERY_BROKER_URL=redis://localhost:6379
   CELERY_RESULT_BACKEND=redis://localhost:6379
   
   # Application
   FRONTEND_URL=http://localhost:3000
   
   # Email
   RESEND_API_KEY=your_resend_key
   FROM_EMAIL=noreply@yourdomain.com
   
   # Super Admin
   SUPER_ADMIN_NAME=Admin
   SUPER_ADMIN_EMAIL=admin@yourdomain.com
   SUPER_ADMIN_PASSWORD=secure_password
   ```

5. **Run database migrations**
   ```bash
   cd backend
   alembic upgrade head
   ```

6. **Start the application**
   ```bash
   cd backend
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

7. **Start Celery worker** (in a separate terminal)
   ```bash
   cd backend
   celery -A app.tasks worker --loglevel=info
   ```

8. **Monitor tasks with Flower** (optional)
   ```bash
   cd backend
   celery -A app.tasks flower
   ```

### API Access

- **API Documentation**: http://localhost:8000/docs
- **Health Check**: http://localhost:8000/
- **Flower Monitoring**: http://localhost:5555/

## API Endpoints

### Authentication
- `POST /auth/login` - User login
- `POST /auth/register` - User registration
- `POST /auth/logout` - User logout

### Assignments
- `GET /assignments/` - List assignments
- `POST /assignments/` - Create assignment (teachers only)
- `GET /assignments/{id}` - Get assignment details
- `PUT /assignments/{id}` - Update assignment (teachers only)

### Submissions
- `GET /submissions/` - List submissions
- `POST /submissions/` - Submit assignment
- `GET /submissions/{id}` - Get submission details

### Grading
- `POST /grading/grade-submission/{submission_id}` - Grade a submission
- `GET /grading-results/{submission_id}` - Get grading results

## Development

### Running Tests
```bash
cd backend
pytest
```

### Code Quality
```bash
# Performance profiling
snakeviz profile_output.prof

# Load testing
locust
```

### Database Operations
```bash
# Create new migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head

# Rollback migration
alembic downgrade -1
```

## Deployment

The application is designed for cloud deployment with:
- Containerized services via Docker
- Environment-based configuration
- Scalable task processing with Celery
- Production-ready monitoring and logging

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For questions and support, please open an issue in the repository or contact **Vineet Unde** ([@VineetC137](https://github.com/VineetC137)).