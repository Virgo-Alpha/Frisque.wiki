The goal of Phase 1 is to build the first functional, end-to-end "slice" of the Frisque application. This Minimum Viable Product (MVP) will prove the core concept: a user can initiate a scan on a company, the AI agents will perform a basic analysis, and the user will receive a result.

### Key Features & User Stories

* **User Authentication:** A user can log in and out of the platform securely.

* **Data Models for Scans:** The database schema for tracking scan jobs and their individual results is implemented. This includes a `ScanJob` model to track the overall request and a `ScanResult` model for the output of each agent.

* **Core Agentic System:** A basic multi-agent system is set up using the Google Agent Development Kit (ADK). This includes a simple `WebSearchAgent` and an `OrchestratorAgent` that can delegate a task to it.

* **Scan Initiation UI:** A user can access a "Run Scan" page where they can input basic company information (like a name and URL) to start the due diligence process.

* **Asynchronous Scan Execution:** When a user starts a scan, a Celery task is dispatched to run the agent workflow in the background. This ensures the user interface remains responsive.

* **Result Storage & Display:** The final text-based report from the agent workflow is successfully saved to the database. The user can then view this report on a simple scan result page.

* **Basic Notifications:** The user receives an email notification when their scan is complete and the report is ready to view.

---
