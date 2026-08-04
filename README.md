# GenLearn

> An AI-powered educational platform that transforms dense, unstructured learning materials — textbooks, PDFs, lecture notes, and presentations — into structured, video-based online courses.

[![Backend](https://img.shields.io/badge/Backend-NestJS-E0234E?logo=nestjs)](https://nestjs.com)
[![Frontend](https://img.shields.io/badge/Frontend-React_19-61DAFB?logo=react)](https://react.dev)
[![Mobile](https://img.shields.io/badge/Mobile-Flutter-02569B?logo=flutter)](https://flutter.dev)
[![AI](https://img.shields.io/badge/AI-Azure_Foundry-0078D4?logo=microsoftazure)](https://azure.microsoft.com)
[![DB](https://img.shields.io/badge/DB-PostgreSQL-4169E1?logo=postgresql)](https://www.postgresql.org)
[![Pipeline](https://img.shields.io/badge/Orchestration-Azure_Durable_Functions-0078D4?logo=microsoftazure)](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview)
[![License](https://img.shields.io/badge/License-proprietary-red)](#license)

**GenLearn - Making Learning Interactive, Accessible, and Enjoyable.**

---

## Table of Contents

- [Abstract](#abstract)
- [Team](#team)
- [Repositories](#repositories)
- [Core Features](#core-features)
- [High-Level Architecture](#high-level-architecture)
- [1. System Design & Architecture](#1-system-design--architecture)
- [2. The AI Pipeline](#2-the-ai-pipeline)
- [3. Backend](#3-backend)
- [4. Frontend Application](#4-frontend-application)
- [5. Mobile Application](#5-mobile-application)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [License](#license)

---

## Abstract

GenLearn is an AI-powered educational platform designed to address the challenges students face when studying from dense, unstructured learning materials such as textbooks, PDFs, lecture notes, and presentations. Traditional study methods require significant manual effort to summarize content, organize topics, and assess understanding, often leading to cognitive overload, poor retention, and reduced motivation.

The system implements a **multi-stage generation pipeline** that includes document processing, semantic content chunking, course structure generation, lecture material creation, and automated video rendering. Extracted document content is processed into meaningful topics, which are then converted into lecture slides, narration scripts, and synchronized educational videos using HTML rendering, Text-to-Speech (TTS) synthesis, and video assembly tools.

In addition to the AI pipeline, GenLearn emphasizes user-centered UI/UX design to reduce cognitive load and enhance learning engagement. The platform bridges the gap between complex academic materials and accessible learning by automatically converting written content into interactive educational experiences.

**Live demo:** [https://gen-learn-front-end.vercel.app/](https://gen-learn-front-end.vercel.app/)

<video controls width="100%">
  <source src="Videos/lecture_lec_1_1.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

---

## Team

**GenLearn team members:**

<table align="center">
  <tr>
    <td align="center"><a href="https://github.com/mahmoudserrag"><img src="images/Team/Mahmoud%20Serag.jpeg" width="100px" alt="Mahmoud Serag"/><br /><sub><b>Mahmoud Serag</b></sub></a></td>
    <td align="center"><a href="https://www.linkedin.com/in/0xabdallah-nabil/"><img src="images/Team/Abdallah%20Nabil.jpeg" width="100px" alt="Abdallah Nabil"/><br /><sub><b>Abdallah Nabil</b></sub></a></td>
    <td align="center"><a href="https://www.linkedin.com/in/omar1azzam/"><img src="images/Team/Omar%20Azzam.jpeg" width="100px" alt="Omar Azzam"/><br /><sub><b>Omar Azzam</b></sub></a></td>
    <td align="center"><a href="https://www.linkedin.com/in/menna-abdelaziz-964a87351/"><img src="images/Team/Menna%20Abdelaziz.jpg" width="100px" alt="Menna Abdelaziz"/><br /><sub><b>Menna Abdelaziz</b></sub></a></td>
    <td align="center"><a href="https://www.linkedin.com/in/al-zahraa-elghandour-449620249/"><img src="images/Team/Al-Zahraa%20Hassan.jpg" width="100px" alt="Al-Zahraa Elghandour"/><br /><sub><b>Al-Zahraa Elghandour</b></sub></a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://www.linkedin.com/in/mohamed-m-metwally-profile/"><img src="images/Team/Mohamed%20Metwaly.jpeg" width="100px" alt="Mohamed M. Metwally"/><br /><sub><b>Mohamed M. Metwally</b></sub></a></td>
    <td align="center"><a href="https://www.linkedin.com/in/m0hamed-gamall/"><img src="images/Team/Mohamed%20Gamal.jpeg" width="100px" alt="Mohamed Gamal"/><br /><sub><b>Mohamed Gamal</b></sub></a></td>
    <td align="center"><a href="https://www.linkedin.com/in/zfouda/"><img src="images/Team/Ziad%20Fouda.jpeg" width="100px" alt="Ziyad Fouda"/><br /><sub><b>Ziyad Fouda</b></sub></a></td>
    <td align="center"><a href="https://www.linkedin.com/in/khaled-nashat-a85193257/"><img src="images/Team/kHaled%20Nashat.jpeg" width="100px" alt="Khaled Nashat"/><br /><sub><b>Khaled Nashat</b></sub></a></td>
    <td align="center"><a href="https://www.linkedin.com/in/mohamedelshahabya852277/"><img src="images/Team/Mohamed%20ELshahaby.jpeg" width="100px" alt="Mohamed Elshahaby"/><br /><sub><b>Mohamed Elshahaby</b></sub></a></td>
  </tr>
</table>

**Under the supervision of:**

- **Assoc. Prof. Eman M. El-Gendy**
- **Eng. Alhasan Sameh**

Computer and Control Systems Department, Faculty of Engineering, Mansoura University.

---

## Repositories

| Repository                            | Description                                                                 |
| ------------------------------------- | --------------------------------------------------------------------------- |
| Gen-Learn-BackEnd                     | NestJS + PostgreSQL backend (API gateway, async pipeline, auth, WebSockets) |
| GenLearn-Ai-PipeLine-Durable-Function | Azure Durable Functions orchestrating the AI generation workflow            |
| Genlearn-Video-Render-Container       | Playwright + FFmpeg rendering workers (Container Apps)                      |
| GenLearn-Front-End                    | React 19 + Vite web application (deployed on Vercel)                        |
| GenLearn-mobile-app                   | Flutter mobile application for Android & iOS                                |
| GenLearn-Ai-Code                      | AI pipeline experiments, LangChain workflows & TTS generation               |
| Documentation                         | This repository — project documentation & graduation book                   |

---

## Core Features

- **AI Course Generation** — Upload a PDF; GenLearn automatically builds a structured course with sections, video lectures, transcripts, and quizzes.
- **Automated Video Rendering** — HTML slides + neural TTS narration are combined into natural, human-like educational videos.
- **AI Chatbot (RAG)** — A context-aware assistant answers questions grounded in your course content (FAISS vector store + LLM), with optional web search.
- **Quizzes & Feedback** — Lecture-level and section-level quizzes with multiple attempts, explanations, and analytics.
- **Progress Tracking & Gamification** — XP, levels, daily streaks, badges, and weekly activity charts.
- **Lecture Notes** — Timestamped annotations synced to video positions.
- **Sharing & Collaboration** — Share generated courses with other students via direct links or in-platform.
- **Multi-platform** — Responsive web app (React) and native mobile app (Flutter).
- **Secure Authentication** — Email/password, Google & Facebook OAuth, JWT in httpOnly cookies, email verification, password reset.

---

## High-Level Architecture

GenLearn adopts a **cloud-native, event-driven architecture** built on Microsoft Azure. Independent services collaborate to automate the generation of educational videos while promoting scalability, maintainability, and fault isolation.

![High-Level System Architecture](images/high-level-architecture.png)

**Figure 1.1 — High-Level System Architecture**

| Component                              | Primary Responsibility                                |
| -------------------------------------- | ----------------------------------------------------- |
| **Client Application**                 | User interaction and progress monitoring              |
| **Azure App Service**                  | API gateway, authentication, and system coordination  |
| **Azure Durable Functions**            | Orchestrates the AI workflow and rendering pipeline   |
| **Azure AI Foundry**                   | Generates educational content using foundation models |
| **Azure Service Bus**                  | Asynchronous communication between services           |
| **Rendering Workers** (Container Apps) | Produce the final educational video                   |
| **Azure Blob Storage**                 | Store uploaded assets and generated media             |
| **Azure Database for PostgreSQL**      | Store application and workflow data                   |

---

## 1. System Design & Architecture

### 1.1 Design Goals

- **Scalability** — handle concurrent users and long-running rendering tasks without degradation; support horizontal scaling.
- **Reliability** — remain operational during transient failures; prevent data loss, preserve job progress, and provide fault recovery.
- **Performance** — minimize user-perceived latency; execute time-consuming operations asynchronously.
- **Maintainability** — modular separation of responsibilities for easier debugging, testing, deployment, and enhancement.
- **Security** — protect user data, generated content, and cloud resources from unauthorized access.
- **Cost Efficiency** — use managed services and elastic allocation to minimize operational cost.

### 1.2 Key Architectural Decisions

#### 1.2.1 Asynchronous Request Processing

![Async Requests](images/async-requests.png)

**Figure 1.2 — Client-Server Async Requests**

**Problem:** The complete video-generation workflow can take several minutes, exceeding HTTP request limits and blocking server resources.

**Solution:** After validating and storing the request, the backend returns **HTTP 202 Accepted** immediately. The remaining workflow runs independently in the orchestration layer, while the client receives **real-time WebSocket updates** as the job progresses.

#### 1.2.2 Stateful Orchestration with Azure Durable Functions

![Azure Function vs Durable Functions](images/azure-function-vs-durable.png)

**Figure 1.3 — Azure Functions vs Azure Durable Functions**

The AI pipeline consists of dependent stages that must run in order and survive failures. GenLearn adopts **Azure Durable Functions** — a stateful, serverless, reliable, event-driven orchestration platform built on the **Durable Task Framework (DTFx)**, which uses **event sourcing**, **checkpointing & replay**, and **deterministic execution** so workflows survive restarts without losing progress.

![Orchestration Architecture](images/orchestration-architecture.png)

**Figure 1.4 — GenLearn Orchestration Architecture**

The orchestration layer is organized **hierarchically**: a primary orchestrator coordinates specialized sub-orchestrators (document preprocessing, chunk processing, course generation, slide generation), each invoking multiple activity functions.

![Durable Azure Function](images/durable-azure-function.png)

**Figure 1.5 — GenLearn Durable Azure Function**

![Orchestration Execution](images/orchestration-execution.png)

**Figure 1.6 — Orchestration Execution**

#### 1.2.3 Separation of AI Orchestration and Video Rendering

![Rendering Separation](images/rendering-separation.png)

**Figure 1.7 — Video Rendering Separation**

**Problem:** AI orchestration (lightweight, event-driven) and video rendering (CPU-intensive, long-running) have very different computational requirements and shouldn't share an execution environment.

**Solution:** Once the AI pipeline completes, the Durable Function publishes a **render manifest** to Azure Service Bus. Dedicated **rendering workers** (Container Apps) consume the request, produce the video, upload it to Blob Storage, and publish a completion event. Benefits: independent scaling, fault isolation, cost efficiency (scale-to-zero), and clear separation of responsibilities.

#### 1.2.4 Message-Based Communication Using Azure Service Bus

![Service Bus Lock Renewal](images/service-bus-lock-renewal.png)

**Figure 1.8 — Service Bus Lock Renewal**

![Message Based Communication](images/message-based-communication.png)

**Figure 1.9 — GenLearn Message-Based Communication**

Azure Service Bus provides reliable enterprise messaging with guaranteed delivery, dead-letter queues, message locking (Peek-Lock with automatic lock renewal), duplicate detection, and advanced retry — enabling loose coupling, fault tolerance, and independent scaling of the rendering service.

#### 1.2.5 Identity-Based Authentication Using Managed Identity

Azure **Managed Identity** provides secretless authentication between services via Microsoft Entra ID tokens and fine-grained Azure RBAC — eliminating API keys, connection strings, and client secrets while enforcing the Principle of Least Privilege.

### 1.3 Request Flow

![GenLearn Request Flow](images/request-flow.png)

**Figure 1.10 — GenLearn Request Flow**

1. **Request Submission** — the user uploads a document; the backend validates, persists a job record, stores the PDF in Blob Storage, and starts a Durable Function instance, returning **HTTP 202 Accepted**.
2. **AI Content Generation** — the Durable Function runs the pipeline (preprocessing → chunk processing → course generation → slide generation → quiz/image creation), storing artifacts in Blob Storage.
3. **Rendering** — the orchestrator publishes a render request to Service Bus; rendering workers generate and upload the video.
4. **Completion Notification** — the rendering service publishes a completion event; the backend updates the job status and notifies the client over WebSocket.

---

## 2. The AI Pipeline

### 2.1 Problem Statement

Students today are overwhelmed by the volume and complexity of educational materials. These resources are often static, unstructured, and designed for passive consumption, making it difficult for learners to extract key concepts, maintain engagement, and assess their understanding effectively. Traditional study methods are time-consuming, inefficient, and highly dependent on individual study skills, leading to poor retention, lack of motivation, and uneven learning outcomes.

### 2.2 Objective

Using advanced Large Language Models (LLMs) and modern AI tools, the system automatically generates comprehensive courses from user-provided materials. Each generated course is structured into sections containing detailed lectures, interactive exercises, and quizzes — with natural-sounding narration, selectable instructor voices, and easy course sharing.

### 2.3 Generation Pipeline Overview

![Pipeline Overview](images/pipeline-overview.png)

**Figure 2.1 — Pipeline Overview**

The pipeline consists of four main stages:

1. **Loading Stage**
2. **Chunking and Course Structure**
3. **Generating Lecture Content**
4. **Generating Videos**

### 2.3.1 Loading Stage

![Loading Stage](images/loading-stage.png)

**Figure 2.2 — Loading Stage**

**Objective:** Transform original student materials into processed, high-fidelity textual data that AI models can efficiently interpret and utilize.

**Steps:**

1. **Download** the user's document from Azure Storage.
2. **OCR** (Azure Content Understanding) transforms static images of text — scanned PDFs, old research papers, image-based slides — into machine-readable, editable text.
3. **Text cleaning** filters out extraneous information and OCR artifacts or noise.

**Output:** Refined textual data prepared for the generation pipeline.

### 2.3.2 Chunking and Course Structure

![Chunking and Course Structure](images/chunking-course-structure.png)

**Figure 2.3 — Chunking and Course Structure Stage**

**Objective:** Organize the refined text into a logical, comprehensive curriculum framework.

**Steps:**

1. **Paragraph-Level Chunking** — split refined data into discrete, manageable units.
2. **Semantic Merging** — use embedding models to consolidate conceptually related segments.
3. **Chunk Filtering & Summarization** — remove irrelevant blocks (agendas, author listings, references) and generate concise summaries via LLMs.
4. **Deduplication** — eliminate identical or highly redundant text segments.
5. **Course Architecture** — use the summaries to construct the full curriculum structure without exceeding the model's context window, minimizing token usage on large books.

**Output:** A logically organized curriculum framework of sections and lectures.

### 2.3.3 Generating Lecture Content

![Lecture Generation](images/lecture-generation.png)

**Figure 2.4 — Generation Stage**

**Objective:** Generate lecture HTML (visual elements), narrative scripts (for TTS), and quiz questions. HTML layout and script generation run in **parallel** for each lecture.

**Steps:**

1. **Planner** — outlines the instructional narrative for every slide, cross-referencing previous lecture blueprints to eliminate redundancy, and selects the appropriate visual templates.
2. **Script Generation** — produces comprehensive narrative scripts for every slide (the input for text-to-speech).
3. **Slide Generation** — integrates scripts with chosen templates into a standardized JSON schema, then fills HTML templates using the **Nunjucks** templating engine. Pre-designed templates guarantee high-quality CSS styling and animations.
4. **Quiz Generation** — creates **5 questions per lecture** (lecture quizzes) and **3 questions per lecture** (for the broader section quiz) across various difficulty levels.

**Output:** HTML layouts, narrative scripts, and a diverse set of assessment questions.

### 2.3.4 Generating Videos

![Video Rendering Stage](images/video-rendering-stage.png)

**Figure 2.5 — Video Rendering Stage**

**Objective:** Transform generated assets into a complete educational video by combining visuals with synthesized narration.

**Steps:**

1. **HTML Rendering using Playwright** — launches a headless Chromium browser to render complex CSS, JavaScript, SVG, and animations, capturing screenshots at intervals as animation frames (pixel-perfect rendering).
2. **Speech Generation** — Azure Text-to-Speech converts narration scripts into natural-sounding neural voices, executed in parallel with visual rendering.
3. **Frame Encoding using FFmpeg** — converts image frames into H.264-encoded video at a fixed frame rate (30/60 FPS).
4. **Slide Video Composition** — synchronizes the encoded animation with the narration audio so the video duration matches the narration.
5. **Lecture Video Assembly** — concatenates all slide videos in instructional order using FFmpeg — only modified slides need regeneration.

**Output:** High-resolution frames, encoded slide animations, narration-synced slide videos, and a fully assembled lecture video.

### 2.4 AI Chatbot (RAG)

The chatbot uses a **Retrieval-Augmented Generation (RAG)** architecture so answers are grounded in the generated educational material:

- **Knowledge Indexing** — semantic chunks from the chunking phase are embedded (text-embedding-3-large) and stored in a **FAISS** InMemoryVectorStore, serialized and persisted to Azure Blob Storage.
- **Question Answering** — `POST /api/v1/chatbot` forwards the question to **GPT-4.1-mini**, which orchestrates two tools: a **Retrieval Tool** (FAISS semantic search over lecture chunks) and a **Search Tool** (structured searches / Tavily web search).

This significantly reduces hallucinations, improves factual accuracy, and lets the chatbot answer questions about newly generated courses without retraining.

### 2.5 Tech Stack

- **Language:** TypeScript
- **Frameworks & Tools:** LangChain, FFmpeg, Playwright, Nunjucks
- **AI Models (Azure Foundry):** GPT-5 mini, GPT-5.1, GPT-4.1 mini, GPT-5.1 Codex mini, text-embedding-3-large
- **Image Generation:** mai-image-2e
- **TTS:** Azure TTS (mai-AI voice 2)
- **OCR:** Azure Content Understanding

---

## 3. Backend

The GenLearn backend mediates all interactions between the frontend, database, Azure services, and the AI pipeline. It is written as a monorepo with a single **NestJS** application serving all API endpoints, WebSocket connections, and background consumers.

**Four responsibilities:** API gateway & request orchestration, asynchronous pipeline management, real-time communication, and security enforcement.

![Backend Architecture](images/backend-architecture.png)

**Figure 3.1 — Back-End Architecture**

### 3.1 Backend Stack

| Layer      | Technology                    | Why                                                                                                |
| ---------- | ----------------------------- | -------------------------------------------------------------------------------------------------- |
| Language   | **TypeScript**                | Compile-time enforcement across 17 modules, 20 entities, 4 auth strategies, and the async pipeline |
| Framework  | **NestJS**                    | Opinionated modular structure + built-in dependency injection                                      |
| Database   | **PostgreSQL + TypeORM**      | `jsonb` columns, native enums, ACID compliance for multi-entity transactions, 30 migration files   |
| Auth       | **JWT, OAuth 2.0, bcrypt.js** | Stateless dual-token strategy, Google/Facebook OAuth, hashed passwords (10 salt rounds)            |
| Real-time  | **Socket.IO**                 | Room-based scoping, auto-reconnection, `jobStatusUpdated` / `jobCompleted` events                  |
| Validation | **class-validator + Zod**     | HTTP DTO validation pipeline; Zod for env vars & Service Bus message parsing                       |

### 3.2 Module Architecture

![Module Architecture](images/module-architecture.png)

**Figure 3.2 — Backend Module Architecture**

The module dependency graph reveals three layers: core infrastructure (config, auth, database) at the bottom, shared infrastructure (StorageModule) in the middle, and feature modules at the top. Feature modules only depend on shared infrastructure — never on other feature modules — preventing circular dependencies.

### 3.3 Database Design

The schema consists of **20 tables across five domains**. Every table uses UUID primary keys and `createdAt`/`updatedAt` timestamps.

![Entity-Relationship Diagram](images/erd.png)

**Figure 3.3 — Entity-Relationship Diagram**

- **User Domain (4 tables):** users, user_analytics, daily_activities, onboarding_answers
- **Course Domain (7 tables):** courses, sections, lectures, scripts, lecture_notes, lecture_users, course_users
- **Assessment Domain (6 tables):** quizzes, questions, options, quiz_users, quiz_attempts, quiz_answers
- **System Domain (3 tables):** generation_jobs, resources, contacts

**Key strategies:**

- **Indexing** — composite unique indexes (e.g., `course_users (user, course)`, `lecture_notes (user, lecture, videoSecond)`), explicit FK indexes.
- **Cascades** — `ON DELETE CASCADE` for child aggregates (users→courses, courses→sections, quizzes→questions); `ON DELETE SET NULL` preserves orphaned rows for auditing (generation_jobs, resources).
- **Security** — `fileUrl` / `uniqueName` columns marked `select: false` to prevent storage-path leakage.

### 3.4 Authentication & Authorization

- **Three auth methods:** local (email/password), Google OAuth, Facebook OAuth.
- **Dual-token JWT:** 15-minute access token (`{ id, name }`) and 7-day refresh token (`{ id }`) stored in **httpOnly, Secure, SameSite=None cookies** (XSS-resistant).
- **Email verification** via SHA-256 hashed tokens compared with `crypto.timingSafeEqual()`.
- **Password reset** via token link or 6-digit OTP (both single-use).
- **Resource-based authorization** — every access compares the authenticated user's ID with the resource's owner (identity always from `@CurrentUser()`, never request parameters).

### 3.5 Azure Integration

**Five Azure services:** Blob Storage, Service Bus, Durable Functions, OpenAI, and Managed Identity — all authenticated through a single `DefaultAzureCredential` instance (chains env vars, Azure CLI, and managed identity).

- **Blob Storage** — six containers (PDFs, Videos, Profile Images, Course Images, Indexes, Course Image Thumbnails); uploads, streaming downloads, User Delegation SAS URLs (read-only, HTTPS-only, 1-hour expiry), FAISS store restoration.
- **Service Bus** — async channel between Durable Functions and backend; `autoCompleteMessages: false` for manual completion control; Zod-validated messages; abandon (≤10 deliveries) then dead-letter.
- **OpenAI** — `AzureChatOpenAI` for the chatbot; `AzureOpenAIEmbeddings` (text-embedding-3-large) for the FAISS vector store.
- **LangChain agent** — two tools: Tavily web search (maxResults: 5) and an optional FAISS course-content retriever; FAISS stores cached in an LRU cache (max 20).

### 3.6 API Architecture

**36 endpoints** under `/api/v1/` with a uniform response envelope `{ statusCode, data, message }`. Key modules:

| Module                                                   | Endpoints | Description                                                                                      |
| -------------------------------------------------------- | --------- | ------------------------------------------------------------------------------------------------ |
| Auth                                                     | 12        | Registration, verification, login/logout, token refresh, OAuth, password recovery                |
| Users                                                    | 7         | Profile CRUD, profile image, analytics                                                           |
| Courses                                                  | 4         | Paginated listing, detail, image streaming, mock data                                            |
| Lectures                                                 | 4         | Detail, SAS URL, proxy streaming with Range support, completion state                            |
| Generation                                               | 4         | PDF upload, test generation, job status, file download                                           |
| Chatbot                                                  | 1         | AI response via LangChain agent with RAG                                                         |
| Quizzes                                                  | 3         | Quiz retrieval, submission, attempt history                                                      |
| Onboarding / Resources / Notes / Contact / Home / Health | 13        | Questionnaire, file metadata & streaming, timestamped notes CRUD, feedback, stats, health checks |

### 3.7 Course Generation Pipeline

The pipeline coordinates **five Azure services** (Blob Storage, Durable Functions, Service Bus, OpenAI, Email) with an **8-state job machine** and WebSocket notifications.

![Job Status Updates](images/job-status-updates.png)

**Figure 3.5 — Job Status Updates**

1. **Synchronous upload** — multipart PDF POST; validated (PDF, 20MB max); Service Bus readiness checked; PDF uploaded to Blob Storage; `ResourceEntity` + `GenerationJob` created.
2. **Durable Function invocation** — `DurableInvokerService` POSTs `{ JobId, FileName, theme, schemaVersion }`; the function acknowledges with 202 immediately (30s `AbortController` timeout).
3. **Immediate response** — the frontend receives 202 with the `jobId` to display progress.
4. **Intermediate updates** — Service Bus status updates (`extracting`, `generation`, `creating`, `finalizing`) update the DB and emit `jobStatusUpdated` via WebSocket.
5. **Completion** — the final message contains the full course payload; `processServiceBusMessage()` validates with Zod, performs idempotency checks, and persists the entity tree inside a **single database transaction**, then sends a completion email and emits `jobCompleted`.

**Idempotency guards** — `job.status !== 'completed'` detects terminal state; `job.completedMessageId !== messageId` deduplicates redelivered messages (exactly-once semantics under at-least-once delivery).

### 3.8 Transaction Management

![Transaction Boundaries](images/transaction-boundaries.png)

**Figure 3.6 — Transaction Boundaries**

Up to nine entities (course, sections, lectures, scripts, quizzes, questions, options, job, resource) are persisted atomically. Email notification runs **outside** the transaction so SMTP delays never hold a database connection. Onboarding uses `pessimistic_write` locking (FOR UPDATE) to prevent concurrent submissions.

### 3.9 Video Streaming & Storage Security

![Course Image URL Resolution Flow](images/course-image-flow.png)

**Figure 3.7 — Course Image URL Resolution Flow**

- **SAS URL approach** (primary) — 1-hour, read-only, HTTPS-only User Delegation SAS URLs; the browser streams directly from Azure's CDN with native Range support (seek, scrubbing).
- **Proxy streaming approach** (fallback) — enforces authorization on every byte; parses the `Range` header and returns `206 Partial Content`.
- **Three-layer security** — entity-level column hiding (`select: false`), blob-scoped SAS URLs, and ownership enforcement at the consumer layer.

### 3.10 Quizzes & Analytics

![Submit Flow and Analytics](images/submit-flow-analytics.png)

**Figure 3.8 — Submit Flow and Analytics**

Quizzes are either **lecture-scoped** or **section-scoped** (exactly one parent FK is non-null). After submission, analytics follow three scenarios (first attempt, new personal best, lower/equal score). `quizAvg` uses a running-average formula, and `UserAnalyticsEntity`/`DailyActivityEntity` accumulate computed aggregates incrementally.

### 3.11 Chatbot Agent Architecture

![Agent Architecture](images/agent-architecture.png)

**Figure 3.9 — Agent Architecture**

![Agent Request Flow](images/agent-request-flow.png)

**Figure 3.10 — Agent Request Flow**

The RAG pipeline: **index resolution** (validates `vectorStoreIndexPath`) → **FAISS restoration** (downloads `faiss.index` + `docstore.json` from Blob Storage, LRU-cached) → **agent invocation** (similarity search returning top-8 chunks as context) → response. If the vector store is missing (`'0'`), the agent degrades to web search only.

---

## 4. Frontend Application

The frontend is the primary interaction layer that translates complex AI outputs into meaningful learning experiences.

### 4.1 Technologies

- **React 19 + TypeScript** (strict mode) — UI framework
- **Vite 7** — build tool with instant HMR and path aliases (`@` → `./src`)
- **Tailwind CSS v4** — utility-first styling with custom theme (purple primary, cyan secondary)
- **React Router DOM v7** — client-side routing (18 routes)
- **TanStack React Query v5** — server-state management (staleTime 10 min, gcTime 30 min)
- **Axios** — HTTP client with cookie auth, interceptors, and a token-refresh queue pattern
- **Socket.io Client, Video.js, React Markdown, Lucide React, AOS, Animate.css**

### 4.2 Architecture & Project Structure

![Layer Diagram](images/layer-diagram.png)

**Figure 4.2 — Layer Diagram Architecture**

Layered architecture: **Services → Custom Hooks → Pages → Reusable Components**, using Service Layer, Custom Hooks, Context + Provider, Singleton (Socket.io), Barrel Exports, and Compound Component patterns.

![Provider Hierarchy](images/provider-hierarchy.png)

**Figure 4.3 — Provider Hierarchy**

```
<QueryClientProvider>          # TanStack React Query
  <AuthProvider>               # Authentication
    <NotificationProvider>     # In-app notifications
      <App />                  # Router + Routes
```

![Project Structure](images/project-structure.png)

**Figure 4.4 — Project File Structure**

### 4.3 Main Pages

| Page               | Description                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------- |
| **Home**           | Landing page: Hero, TrustedBy, HowItWorks, Features, SampleCourses, Statistics, Testimonials, FAQ |
| **Courses**        | Search, status filter, sort options, grid/list toggle                                             |
| **Course Details** | Hero card + expandable content accordion                                                          |
| **Course Content** | Video player, quiz overlay, transcript/notes/materials tabs, mobile drawer sidebar                |
| **Generate**       | Drag-and-drop PDF upload with 4-state workflow (Idle / In Progress / Failed / Complete)           |
| **Profile**        | Gamified: XP, level badge, streaks, weekly activity chart, badges                                 |
| **Auth**           | Split-layout login/signup with smart email validation & password strength                         |
| **Onboarding**     | Multi-step conditional questionnaire                                                              |

### 4.4 Performance & UX Features

- TanStack React Query caching (10-min staleTime) to eliminate redundant re-fetching
- 13 skeleton loaders + 7 empty states
- `React.lazy()` code-splitting — each page a separate chunk
- GPU-accelerated animations (transform/opacity only)
- Socket.io singleton, request cancellation (AbortController), IntersectionObserver
- Transcript synchronization, scroll-to-top, smart email validation (typo detection + disposable email blocking)
- Gamification, AI chatbot, onboarding wizard

![Lazy Loading](images/lazy-loading.png)

**Figure 4.7 — Lazy Loading Code Example**

### 4.5 Deployment

Deployed on **Vercel** with automatic builds from GitHub (CD), global CDN, HTTPS by default, and easy rollback.

---

## 5. Mobile Application

The Flutter mobile application enables learners to interact with the platform from anywhere — uploading materials, generating AI-powered courses, watching video lectures, completing quizzes, chatting with the AI, and tracking progress — from a single codebase for Android and iOS.

### 5.1 Onboarding Experience

Three consecutive screens introduce the platform: AI-powered course generation from books and PDFs, personalized study planning & progress tracking, and gamification features.

### 5.2 Authentication Module

Secure account creation, login, and multi-stage password recovery (email → OTP → new password). Consistent color palette, rounded inputs, and gradient action buttons.

### 5.3 Home Dashboard

The dashboard is the primary navigation hub with personalized welcome info, educational tips, recent courses, a bottom navigation bar (Home, Courses, Chatbot, Profile), and a floating action button for course generation.

### 5.4 AI Course Generation

The generation module guides users through the complete workflow with a stage-by-stage progress interface that visualizes every pipeline stage.

### 5.5 Course Management

Card-based course layouts with thumbnails, categories, status, and completion progress; hierarchical chapter/lecture navigation mirroring the AI-generated curriculum.

### 5.6 AI Chatbot

The RAG-powered chatbot answers questions grounded in course material using familiar messaging conventions.

### 5.7 User Profile

Profile overview with avatar, display name, biography, account controls, and secure logout.

### 5.8 Mobile UI/UX Design Considerations

A unified purple-gradient color palette, rounded components, generous spacing, persistent bottom navigation, consistent visual feedback (loading indicators, progress tracking, success dialogs), and responsive layouts for various screen sizes.

---

## Technology Stack

| Layer           | Technology                                                                                                                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Backend**     | NestJS, TypeScript, PostgreSQL, TypeORM, Socket.IO, Passport.js, JWT, Zod, class-validator                                                                                                 |
| **AI Pipeline** | Azure Durable Functions, LangChain, Nunjucks, Playwright, FFmpeg, Azure AI Foundry (GPT models), Azure TTS, Azure Content Understanding, FAISS                                             |
| **Rendering**   | Playwright (headless Chromium), FFmpeg, Azure Service Bus, Azure Blob Storage                                                                                                              |
| **Frontend**    | React 19, TypeScript, Vite 7, Tailwind CSS v4, TanStack React Query v5, React Router v7, Video.js, Axios, Socket.io                                                                        |
| **Mobile**      | Flutter (Dart), Android & iOS                                                                                                                                                              |
| **Cloud**       | Azure App Service, Azure Durable Functions, Azure Service Bus, Azure Blob Storage, Azure Database for PostgreSQL, Azure Container Apps, Azure AI Foundry, Microsoft Entra Managed Identity |
| **Deployment**  | Vercel (frontend), Azure (backend & services)                                                                                                                                              |

---

## Getting Started

Each component is a separate repository with its own setup instructions. See the [Repositories](#repositories) section.

**Prerequisites:** Node.js ≥ 18, npm ≥ 9, Git, an Azure subscription (for backend/pipeline), Flutter SDK (for mobile).

**High-level flow to run locally:**

```bash
# 1. Backend (NestJS)
cd Gen-Learn-BackEnd
npm install
npm run start:dev

# 2. Frontend (React + Vite)
cd GenLearn-Front-End
npm install
npm run dev

# 3. Mobile (Flutter)
cd GenLearn-mobile-app
flutter pub get
flutter run
```

> The backend expects the Azure environment variables validated by its Zod schema. Use the `POST /api/v1/generate/test` endpoint to exercise the generation pipeline with a local mock when Azure services are unavailable.

---

## License

This project is proprietary software. All rights reserved.

---

> **Documentation source:** _GenLearn Graduation Project Book_ — Mansoura University, Faculty of Engineering, Computer and Control Systems Department.
> **Maintainer:** Gen-Learn
