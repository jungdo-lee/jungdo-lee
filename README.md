# Jungdo Lee

**Senior Software Engineer & Technical Lead**<br>
Applied AI & AI Agents | Financial Systems, Payments & Security<br>
Hanwha Life | ex-eBay | ex-Samsung SDS

> When an AI agent can execute a financial transaction, where should human responsibility begin and end?

That question guides much of my work. I have 20 years of experience spanning embedded systems, biometric authentication, digital payments, and financial platforms. Today, I apply that experience to AI agents for regulated environments: explicit authorization, deterministic execution, human approval, and auditable decisions.

At Hanwha Life, I lead backend engineering for PLUS Pi, a gifting and long-term investment platform that I launched with three other engineers in December 2025. I remain hands-on across system architecture, securities API integration, security, and production operations.

## Current work

**Project SOLO** · Private research project

How much software development can one engineer delegate to AI agents while staying accountable for what ships?

I’m building a workflow that lets me check each requirement against test results before I decide whether to merge. In one recovery drill, I simulated a lost response after a pull request was created. On retry, the workflow found the original PR without creating a duplicate.

## Selected projects

| Project | What it shows |
|---|---|
| [family-checklist-demo](https://github.com/jungdo-lee/family-checklist-demo) | Family life-stage checklist and AI agent demo with approval cards, a policy gateway, an audit log, and an MCP server. An offline eval suite (28 scenarios, 101 checks) verifies approval, consent, and run-once rules. All data is fictional. |
| [gaia-agent](https://github.com/jungdo-lee/gaia-agent) | Tool-using agent for the Hugging Face Agents Course: 13/20 (65%) on the GAIA set, pass mark 30%. I traced an ungrounded answer to failing retrieval tools; replacing them cut that task from 11 steps to 3 and input tokens from 86,821 to 15,957. |
| [x100](https://github.com/jungdo-lee/x100) | Agent-to-agent commerce template with a seller, a buyer, and an evaluator that approves or rejects each delivery by explicit rules. 49 local checks run offline. Sample data only. |
| [ai-code-setup](https://github.com/jungdo-lee/ai-code-setup) | How I set up an AI coding agent for backend work: context, harness, loops, and graphs. Includes a git guard hook that blocks destructive commands, tested against 32 command lines it must block and 23 it must pass. |

## Highlights

- Led the development of Samsung Pay's shared backend platform in collaboration with Samsung Electronics.
- Helped develop a biometric authentication solution that earned Korea's first FIDO certification and contributed to the company's 2015 Presidential Award.
- Built gift card and loyalty point channels at eBay Korea that generated an average of KRW 30 billion in monthly Smile Cash inflows.
- Previously led 10 backend engineers across 10 web and mobile insurance projects at Hanwha Life.

## What I work on

**AI agents for regulated industries**

- Built a conversational finance prototype at work that separates model-driven decisions from deterministic execution, and requires authentication or human approval for sensitive actions.
- Explore tool orchestration, authorization, consent, and human oversight in personal projects with Claude and MCP.

**AI-assisted software engineering**

- Design development workflows that combine persistent project memory, code dependency graphs, automated testing, multi-agent collaboration, and human review.
- Built an API specification generator that my team uses for development and testing.

**Financial platform engineering**

- Led a zero-downtime migration from a member-based data model to one that captures family relationships, using dual writes, backfills, and staged validation.
- Integrated authentication and e-signature services, encrypted personal data, and masked it in logs.

## Experience

| Period | Company | Role |
|---|---|---|
| 2024 - Present | Hanwha Life | Senior Backend Engineer & Technical Lead |
| 2021 - 2024 | Vani Studio | Senior Backend Engineer, Platform & Security (Founding Member) |
| 2021 | Hanwha Life | Senior Backend Engineer, in-house venture that became Vani Studio |
| 2017 - 2021 | eBay Korea | Product Owner, Smile Pay & Smile Cash |
| 2012 - 2017 | Samsung SDS | Software Engineer, then Senior Software Engineer |
| 2006 - 2012 | COWON Systems | Embedded and Android Software Engineer |

<details>
<summary><b>More by company</b></summary>

**Hanwha Life**
- Shipped the backend for related-stock recommendations in the app's AI report.
- Wrote the API specification for integration with an affiliated securities firm and carried it through successive revisions.

**Vani Studio** (Vietnam-focused fintech spun off from Hanwha Life)
- Designed and built the end-to-end payment system for vani 2.0, including SmartPay and MoMo integrations, checkout, refunds, and transaction retries.
- Designed and implemented a secure keypad algorithm and a shared encryption module.

**eBay Korea**
- Designed and implemented a standardized gift card API connecting four partner companies, and integrated external loyalty point programs.
- Led the launch of the Smile mobile app and delivered recurring payments for Smile Pay.

**Samsung SDS**
- Co-invented a session-based authentication method, granted as Korean patent KR 10-1883156.

**COWON Systems**
- Developed embedded software for portable media players, ported Linux kernels and device drivers, and built Android platform components.

</details>

## Tech

- **AI:** LLM agents, Claude API, Claude Code, MCP, smolagents, LiteLLM
- **Backend:** Java, Spring Boot, Python, JavaScript, MySQL, OpenSearch
- **Infrastructure:** AWS, Kubernetes, CI/CD
- **Payments & security:** Payment gateways, FIDO, encryption, fraud detection
- **Systems:** C/C++, Embedded Linux, Android Framework and HAL

---

My goal is to help enterprises adopt AI with the reliability, security, and accountability that real-world systems demand.
