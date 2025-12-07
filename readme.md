# Multi-Agent Event Planning System using CrewAI



## Overview

This project demonstrates a real-world multi-agent AI system built using CrewAI, where multiple specialized agents collaborate to plan and manage an event end-to-end.

Each agent is assigned a specific responsibility—venue selection, logistics planning, and marketing & communication—and uses real-time web search and website scraping to make informed decisions.
The system supports parallel task execution, human-in-the-loop feedback, and structured JSON outputs, closely simulating how AI agents can work together in real-world business workflows.

Each agent uses specialized tools such as real-time web search and website scraping to gather up-to-date information, make decisions, and generate structured outputs.
The system also supports parallel execution, human feedback, and fault handling, making it a practical example of Agentic AI in action.

This project is ideal for showcasing Agentic AI concepts, LLM orchestration, and collaborative AI systems.


---

## Tools & Technologies Used

### AI & Agent Framework
- **CrewAI** – Agent orchestration and task management
- **OpenAI GPT Model** – Reasoning and decision-making

### Agent Tools
- **SerperDevTool**  
  Used for real-time Google-style web search to fetch up-to-date information.

- **ScrapeWebsiteTool**  
  Used to extract and analyze content directly from websites.

### Data & Validation
- **Pydantic** – For structured and validated JSON outputs

### Execution & Configuration
- **Python**
- **Google Colab**
- **Environment Variables** – Secure API key handling
- **Async Execution** – Parallel task processing
- **Human-in-the-loop Input** – User feedback during runtime

---

## Agents Involved

- **Venue Coordinator Agent**  
  Searches, evaluates, and selects the best venue based on event requirements.

- **Logistics Manager Agent**  
  Plans catering, equipment, and operational setup for the event.

- **Marketing & Communications Agent**  
  Researches and creates event promotion and engagement strategies.

---

## Workflow
1. Event details are provided as input.
2. Venue agent performs web search and website scraping.
3. Logistics and marketing agents run in parallel.
4. Agents collaborate and delegate tasks when needed.
5. Outputs are generated in structured JSON and readable reports.

---

## Outputs
- Venue details stored as validated JSON
- Marketing report generated in text/markdown
- Agent reasoning and logs visible during execution

---

## Use Case
This project illustrates how Agentic AI systems can be applied to:
- Event management
- Operations planning
- Business workflow automation
- Multi-agent collaboration systems

---

## Note
Due to the probabilistic nature of LLMs, outputs may vary on each execution.

 