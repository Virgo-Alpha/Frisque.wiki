# The AI Agent Architecture

The intelligence of the Frisque platform comes from its multi-agent system. Instead of a single, monolithic AI, we use a collection of specialized AI agents that collaborate to perform complex due diligence tasks. [cite_start]This system is built using **Google's Agent Development Kit (ADK)**. [cite: 11]

## The "Master & Specialist" Model
Our architecture follows a hierarchical pattern with a single "master" agent that delegates tasks to a team of "specialist" workers.

### The Orchestrator (Master Agent)
[cite_start]The **OrchestratorAgent** is the brain of the operation. [cite: 16] It does not perform detailed research itself. Its job is to:
1.  Receive a high-level goal from the main application (e.g., "Analyze Figma").
2.  Understand the goal and break it down into a logical sequence of sub-tasks.
3.  Delegate each sub-task to the appropriate specialist agent by calling its API.
4.  Gather the results from all the specialists.
5.  Synthesize the individual results into a single, cohesive, and comprehensive investment memo.

### The Specialist (Worker) Agents
[cite_start]Each worker agent is a microservice with a single, dedicated area of expertise. [cite: 17] This allows for greater accuracy and maintainability. Our planned worker agents include:

* [cite_start]**`WebSearchAgent` / `MarketResearchBot`:** Gathers public information about a company, including market size, competitors, and recent news. [cite: 42]
* [cite_start]**`TechBot`:** Analyzes a company's technology stack, assessing its scalability, architecture, and potential technical risks. [cite: 40]
* [cite_start]**`FinancialBot`:** Parses financial documents like balance sheets and income statements to identify trends, inconsistencies, and potential red flags. [cite: 43, 19]
* [cite_start]**`LegalBot`:** Scans through contracts and registration documents to spot keywords and clauses that may indicate legal risks. [cite: 41, 18]
* [cite_start]**`SocialMediaSentimentBot`:** Analyzes public sentiment across social media platforms to gauge brand perception and founder reputation. [cite: 42]

This separation of concerns allows us to update or improve any specialist agent without affecting the rest of the system, creating a powerful and flexible platform.