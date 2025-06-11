# Welcome to the Frisque Project Wiki!

This Wiki contains all the documentation for the Frisque project, from high-level architectural decisions to detailed setup instructions.

## Project Documentation

* [Set Up](<Set-Up>)
* [Testing](<Testing>)
* [Containerization](<Containerization>)
* [Technical Stack](<Technical-Stack>)
* [AI Agents](<AI-Agents>)
* [Key Features](<Key-Features>)
* [Project Mindmap](<Project-Mindmap>)
* [Open Questions & Project Risks](<Open-Questions-&-Project-Risks>)

### Development Phases
* [Phase 0: Project Setup & Core Infrastructure](<Phase-0>)
* [Phase 1: Core Agentic Scan Flow (MVP)](<Phase-1-:-MVP>)
* [Phase 2: Enhanced Analysis & User Experience](<Phase-2>)

---

## Introduction
Frisque (a play on "Faux Risque") is an AI-powered platform designed to revolutionize the due diligence process for venture capital (VC) firms. The core mission is to drastically reduce the time and manual effort required to analyze potential startup investments, allowing VC analysts and partners to make faster, more data-driven decisions.

This project leverages a sophisticated system of AI agents to automate research, data analysis, and report generation, transforming a process that traditionally takes weeks into one that takes minutes.

## Goals and Objectives
* **Primary Goal:** To build a robust, AI-driven platform that automates the initial due diligence process.
* **Key Objectives:**
    * Develop a system of specialized AI agents for different research tasks (e.g., web research, financial analysis).
    * Create an orchestrator agent that can manage and delegate tasks to the specialist agents.
    * Build a user-friendly web interface for initiating scans and viewing results.
    * Ensure the final output is a comprehensive, structured investment memo.

## Target Users
* **Venture Capital Analysts:** The primary users who perform day-to-day due diligence.
* **VC Associates & Partners:** Decision-makers who will consume the final reports to guide investment strategy.
* **Investment Committees:** Groups that review the due diligence findings to approve investments.

## Proposed Solution
The platform is built as a hybrid microservices application:
1.  A central **Django Web Application** provides the user interface, manages user accounts, and handles the database.
2.  A collection of specialized **AI Agent Microservices**, built with the Google Agent Development Kit (ADK), perform the actual research and analysis. Each agent is an independent, deployed application.
3.  An **Orchestrator Agent** acts as the "master" agent, receiving a request from the Django app and delegating tasks to the appropriate "worker" agents.
4.  The system uses **Celery and RabbitMQ** to manage these long-running analysis tasks in the background, ensuring the web application remains fast and responsive for the user.

## Success Metrics
* **Time Reduction:** Significantly decrease the time required for initial due diligence from weeks to hours or minutes.
* **User Adoption:** Achieve active and regular use by the target analyst and partner users.
* **Accuracy:** Ensure the generated investment memos are accurate, comprehensive, and trusted by the investment committee.

## Future Considerations
* Expanding the types of specialized agents (e.g., legal document analysis, patent search).
* Integrating with third-party data providers (e.g., PitchBook, Crunchbase).
* Implementing advanced data visualization for the final reports.
* Migrating the agent services to a fully managed platform like Vertex AI Agent Engine for enhanced scalability and monitoring.