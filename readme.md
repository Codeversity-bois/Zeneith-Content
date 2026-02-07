# Zeneith


## Overview

Zeneith is an end-to-end intelligent recruitment platform designed to transform hiring through semantic candidate matching, automated assessment generation, and multi-stage fraud detection. The platform integrates FAISS-based vector search with AI-powered evaluation across the entire hiring pipeline, enabling automated candidate discovery, verification, assessment, and ranking while ensuring integrity through comprehensive proctoring and plagiarism detection.

The system follows a structured hiring flow:
- AI-powered Job Description (JD) parsing
- Semantic candidate profile matching
- Two-stage shortlisting (vector search + LLM evaluation)
- Automated assessment generation
- Proctored online evaluations
- Forensic verification and plagiarism detection
- Final explainable rankings via an LLM Council with complete audit trails

This repository serves as a **content and reference index** for all microservices that together form the Zeneith platform.

---

## Microservices Repositories

### JD Parser & Semantic Search Service  
Repository: https://github.com/Codeversity-bois/JD_parser

Handles job description parsing and candidate matching using FAISS-based semantic search. The service extracts structured information from job descriptions using OpenRouter’s GPT-4o-mini, generates embeddings for jobs and candidates, and performs two-stage shortlisting. In the first stage, FAISS semantic matching eliminates the bottom 60% of candidates. In the second stage, an LLM evaluates the remaining 40% to produce final recommendations for the OA round.

Data is stored in MongoDB with separate collections for jobs (skills, experience, education, responsibilities, benefits) and candidates (profiles, skills, experience, projects, education).

---

### Question–Answer Generation Service  
Repository: https://github.com/Codeversity-bois/QA_generation

Generates coding questions with guaranteed working solutions using a retry-based orchestration system. The service generates DSA questions across multiple difficulty levels using GPT-4o-mini, automatically solves them in sandboxed Docker containers (Python 3.11, 256 MB RAM, 10-second timeout), and validates solutions through test execution and LLM verification.

Retry logic ensures reliability, with only fully validated questions and solutions persisted in MongoDB.

---

### Code Plagiarism Checker  
Repository: https://github.com/Codeversity-bois/plagiarism_check

Detects code plagiarism by comparing submissions against public GitHub repositories while excluding repositories owned by the candidate. The service fetches user repositories via PyGithub, searches GitHub Code Search for similar code patterns, and computes similarity scores using SequenceMatcher.

Matches are categorized into high (≥80%), medium (50–80%), and low (<50%) similarity. All results, including matched file paths and repository URLs, are stored in MongoDB for auditability.

---

### Neural Graph & Comparison System  
Repository: https://github.com/Codeversity-bois/Candidate_neural_graph

Provides interactive 3D skill graph visualization and AI-powered candidate comparison. Candidate skills are visualized using Three.js with force-directed layouts, category-based color coding, and node sizing based on proficiency.

Includes a Smart Comparison Matrix for comparing 2–5 candidates with AI-generated trade-off analysis, team-fit scoring, diversity impact assessment, and gap analysis. Advanced features include graph analytics, learning path generation, redundancy detection, and team overlay visualizations.

---

### Hiring Management Service  
Repository: https://github.com/Codeversity-bois/application_services

Core Node.js/Express service responsible for hiring workflow orchestration. Manages job postings, candidate applications, interview scheduling, assessment delivery, and service coordination.

The service uses MongoDB for persistence, Redis for caching and session management, Bull queues with IORedis for background processing, Socket.io for real-time notifications, and JWT-based authentication. It acts as the backbone that integrates all other microservices.

---

### LLM Council  
Repository: https://github.com/Codeversity-bois/llm-council

Implements a multi-agent LLM-based evaluation council. Each LLM evaluates candidates based on a specific domain (technical ability, communication, behavioral traits, risk, growth potential). An overseer LLM consolidates all evaluations into a single structured report and produces final candidate rankings with explainability and auditability.

---

### Sandbox & Experimentation Service  
Repository: https://github.com/Codeversity-bois/sandbox

Provides a controlled Python-based sandbox environment for experimentation, validation, and testing of AI logic used across the platform. It is used to prototype parsing strategies, scoring mechanisms, and model outputs before production integration.

---

### Zeneith Frontend  
Repository: https://github.com/Codeversity-bois/Zeneith_frontend

Contains the frontend application for the Zeneith platform. It supports recruiter and candidate workflows including job creation, application submission, assessment participation, interview interaction, and result visualization. The frontend communicates with backend microservices via REST APIs and presents AI-driven insights in a clear and intuitive manner.

---

### AI Interviewer Service  
Repository: https://github.com/Codeversity-bois/AI-interviewer

Powers real-time AI-driven technical and behavioral interviews. The service orchestrates live interview sessions using speech-to-text processing, conversational intelligence, response verification, and behavioral monitoring.

It supports resume-aware questioning via RAG pipelines, real-time frontend interaction, structured evaluation, and proctoring features such as eye-movement monitoring and interaction tracking. All interview data, transcripts, evaluations, and feedback are persisted for explainable and auditable outcomes.

---

## Technology Stack

- Backend: Python (FastAPI), Node.js (Express)
- AI/ML: OpenRouter (GPT-4o-mini), FAISS, Sentence Transformers
- Databases: MongoDB, Redis
- Code Execution: Docker (sandboxed containers)
- External APIs: PyGithub, GitHub Code Search
- Visualization: Three.js
- Job Processing: Bull queues with IORedis
- Real-time Communication: Socket.io

---

## Getting Started

Each microservice repository includes its own README with setup instructions. General steps include:

1. Install dependencies (`pip install -r requirements.txt` or `npm install`)
2. Configure environment variables using `.env` files
3. Ensure MongoDB and Redis services are available
4. Start the service (FastAPI: `uvicorn app:app`, Node.js: `npm start`)
5. Access API documentation via `/docs` (FastAPI) or the service-specific port

---

## Purpose of This Repository

This repository serves as a centralized documentation and reference index for all Zeneith microservices. It does not contain executable code but provides architectural context, service responsibilities, and repository links to support development, onboarding, evaluation, and presentation.
