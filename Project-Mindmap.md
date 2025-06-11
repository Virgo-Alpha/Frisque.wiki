This mindmap provides a high-level, hierarchical overview of the entire Frisque project, from the core problem to the technical implementation and key features.

* **Frisque: AI-Powered VC Due Diligence**
    * **Problem:** Time-consuming VC due diligence, asymmetrical returns from a small percentage of investments.
    * **Solution:** An agentic AI system for automating research and generating comprehensive investment memos.
    * **Core Functionality**
        * User Input (Company Info, Docs, Scan Types)
        * Asynchronous Scan Processing (Celery)
        * ADK Agent Orchestration
            * Master Bot (Orchestrator)
            * Specialized Bots (Tech, Legal, Market, Financial, etc.)
        * Data Analysis & Synthesis
        * Output Generation (Investment Memo, Dashboard & Score)
        * Data Storage (PostgreSQL + Google Cloud Storage)
        * Notifications & Real-time Updates (Email, WebSockets)
    * **Technical Stack**
        * Backend: Django
        * AI Agents: Google ADK
        * Database: PostgreSQL
        * Task Queue: Celery
        * Real-time: Django Channels
        * Storage: Google Cloud Storage (GCS)
        * Containerization: Docker, Docker Compose
        * Infrastructure as Code: Terraform
        * Cloud: Google Cloud Platform (GCP)
    * **Key Features (Phased)**
        * **MVP:** Authentication, Basic Data Models, Minimal ADK Agents, Basic Scan UI, Celery Task for Scan, Basic Results Display.
        * **V1.x Enhancements:** Advanced Inputs (File Uploads), Selective Scan Types, More Specialized Agents, Structured Outputs, GCS Integration, Real-time UI updates.
        * **Future:** Management Commands (Batch Scans), RAG (Chat with Scans), Advanced Scoring & Valuation, Serverless Agent Deployment, AI Deal Sourcing.
    * **Target Users**
        * VC Analysts
        * Investment Associates
        * VC Partners