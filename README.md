# Hi, I'm Vishnu PS

Full-Stack & AI Engineer focused on building practical, production-oriented software combining modern web architectures with applied machine learning and semantic retrieval systems.

---

## Featured Project: AlumniConnect AI

**Intelligent Alumni Mentorship, Semantic Matching & Career Intelligence Platform**

![React 19](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot 3](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white)
![FastAPI](https://img.shields.io/badge/Python-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![FAISS](https://img.shields.io/badge/AI-SentenceTransformers%20%2B%20FAISS-1E3A8A?style=flat-square)
![Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?style=flat-square&logo=google&logoColor=white)

**AlumniConnect AI** is a full-stack institutional mentorship and career intelligence platform designed to connect engineering students with verified alumni across leading technology organizations (including Microsoft, Google, ServiceNow, Freshworks, Chargebee, GE Vernova, Citi, Trimble, and TCS).

Instead of acting as a static directory, the platform pairs a role-based web application with a dedicated Python AI microservice to deliver explainable mentor matching, skill-gap diagnostics, personalized learning roadmaps, and future skill demand forecasting.

![AlumniConnect AI Landing Page](https://raw.githubusercontent.com/iamvishnups/alumniconnect-ai/main/assets/landing-page.png)

### Key Highlights
- **Semantic Mentor Matching:** Uses `SentenceTransformers (all-MiniLM-L6-v2)` and `FAISS` vector retrieval to rank verified alumni mentors with clear match scores and explainable rationales.
- **Career Intelligence Suite:** Includes a Skill Gap Engine, Personalized Learning Roadmap generator, Future Skill Demand Predictor with interactive Chart.js visualizations, and a profile-grounded AI Career Advisor powered by Google Gemini.
- **Role-Based Institutional Portals:** Dedicated workflows for **Students**, **Alumni**, and **Administrators** backed by Spring Boot 3, Spring Security JWT authentication, and MySQL persistence.
- **End-to-End Mentorship & Referrals:** Supports verified alumni onboarding, mentorship requests, direct messaging channels, alumni-posted internships/jobs/referrals, and a community Achievements Hub.

![AlumniConnect AI Student Dashboard](https://raw.githubusercontent.com/iamvishnups/alumniconnect-ai/main/assets/student-dashboard.png)

### Architecture Snapshot

```mermaid
flowchart LR
    UI["React 19 + Vite SPA · Student, Alumni & Admin Portals"] <-->|"JWT REST API"| API["Spring Boot 3.3 (Java 21) · Security · JPA · MySQL"]
    API <-->|"AI Inference"| AI["FastAPI AI Engine · SBERT · FAISS · Gemini"]
```

**[View Full Project Showcase ->](https://github.com/iamvishnups/alumniconnect-ai)**

---

© 2026 Vishnu PS. All Rights Reserved.
