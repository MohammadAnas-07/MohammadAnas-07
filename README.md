# Hey, I'm Mohammad Anas.

**Software Engineer. Backend Builder. Always Learning.**

I build backend systems with Java and Spring Boot, with a focus on APIs, distributed workflows, and data consistency.

I'm interested in what happens beyond the happy path: what happens when requests arrive concurrently, messages get processed more than once, or one service fails while the rest of a workflow is still running.

That's why I enjoy working on backend engineering problems where correctness, reliability, and clear system design matter.

I want to build software that doesn't just work in a demo, but is designed to handle real-world edge cases.

[LinkedIn](https://www.linkedin.com/in/mohammad-anas-790556236) | [Portfolio](https://mohammad-anas.vercel.app/) | [Email](mailto:ansarianas53665@gmail.com)

---

## What I've been building

I'm focused on strengthening my backend engineering skills by building projects around transactional systems, asynchronous communication, and distributed workflows.

I use projects to explore not just how to implement a feature, but also how to reason about failure cases, consistency, and the trade-offs behind engineering decisions.

## Things I've built

### [EyesClose](https://github.com/MohammadAnas-07/EyesClose)

**After a death in the family, closing accounts shouldn't mean guessing what to do next.**

A free website that helps families in India close or claim a person's accounts after they die: mobile numbers, bank accounts, UPI apps, email and social accounts, provident fund, pension, insurance, and more.

Families answer about ten short questions and get a checklist of only the steps that apply, each with who to contact and a link to the official source. Letters are made as PDFs in the browser. The form, checklist, and letters never send data off the device, and lint rules block network calls in that code.

**Focus:** TypeScript · React · Vite · Tailwind CSS · Node.js · PostgreSQL · Vercel · Vitest

[Live site](https://eyesclose.vercel.app)

### [Mantle AI](https://github.com/MohammadAnas-07/MantleAI)

**When one LLM hits its limit mid-task, the next one shouldn't start from zero.**

A local, open-source workspace for building software with several LLMs, using your own API keys.

Mantle keeps a project's requirements, decisions, tasks, a rolling conversation summary, and the indexed code in a local database, so you can switch models mid-conversation and the next one picks up where the last one stopped. It indexes a local folder for hybrid code search, and answers cite the `path:lines` they used. Every model call goes through one gateway that logs usage, and a context builder fits each prompt into the target model's token budget.

**Focus:** Python · FastAPI · PostgreSQL · pgvector · RAG · LangGraph · LiteLLM · React · TypeScript · Docker

[Live site](https://mohammadanas-07.github.io/MantleAI/)

### [Saga Fulfillment Engine](https://github.com/MohammadAnas-07/saga-fulfillment-engine)

**Distributed workflows get interesting when something fails halfway through.**

A distributed order fulfillment system that coordinates a multi-step workflow across services using the Saga pattern and Apache Kafka.

The project explores how services communicate asynchronously, how failed workflows can trigger compensating actions, and how distributed operations can be coordinated without relying on a single database transaction.

**Focus:** Java · Spring Boot · Microservices · Apache Kafka · Saga Pattern · Docker

### [Ledger Wallet API](https://github.com/MohammadAnas-07/ledger-wallet-api)

**Moving money between accounts requires more than a few API endpoints.**

A wallet and ledger API built around double-entry bookkeeping and transactional consistency.

It supports deposits, withdrawals, and transfers, with database locking to manage concurrent updates and idempotency keys to help prevent duplicate money movements. Kafka is used to publish transaction events.

The goal is to explore how backend systems can preserve correctness when multiple requests interact with the same financial data.

**Focus:** Java · Spring Boot · PostgreSQL · Apache Kafka · Transactions · Concurrency · Idempotency · Docker

---

## What I work with

| Area | Technologies |
|---|---|
| Languages | Java, Python, TypeScript, JavaScript, SQL, HTML, CSS, OOPS |
| Libraries/Frameworks | Spring Boot, FastAPI, React.js, Node.js, Express.js, REST APIs, TailwindCSS |
| Databases & Messaging | PostgreSQL, pgvector, MySQL, Apache Kafka, Redis |
| AI & LLMs | RAG, LangGraph, LiteLLM, OpenAI API, Gemini API |
| Tools & Infrastructure | Git, GitHub, GitHub Actions, Docker, Vercel |

I choose technologies based on the problem I'm trying to solve and the concepts I want to understand more deeply.

## What I care about

**Correctness matters.**

An API returning a successful response doesn't automatically mean the underlying operation was correct. Data consistency, validation, and failure handling deserve attention.

**Concurrency changes everything.**

Code that works for one request may behave differently when multiple requests update the same resource at the same time. I want to get better at understanding and handling those cases.

**Distributed systems require failure thinking.**

Services can fail, messages can be duplicated, and workflows can stop halfway through. Designing for those possibilities is part of building reliable systems.

**Good engineering is about trade-offs.**

I want to understand why a particular architecture makes sense, what complexity it introduces, and when a simpler solution would be better.

**Building is how I learn.**

I learn best by implementing systems, investigating edge cases, reading documentation, and improving my understanding through practical work.

---

## Currently learning and improving

- Backend architecture and production-grade API design
- Distributed systems and event-driven architecture
- Database transactions, locking, and concurrency control
- Data structures and algorithms
- Testing, debugging, and software reliability
- System design and engineering trade-offs

I'm also interested in full-stack development and developer tools, and I want to keep expanding the kinds of problems I can solve.

## What I'm working toward

I'm a Computer Science graduate building toward a Software Engineer role where I can contribute to real products, learn from experienced engineers, and take ownership of meaningful engineering problems.

I'm particularly interested in backend development, platform engineering, distributed systems, and teams that value code quality, thoughtful design, and continuous learning.

My goal is to become an engineer who can understand a problem, design a sensible solution, implement it, and reason about how it behaves when things don't go as planned.

## Let's connect

I'm happy to connect with developers, engineers, and teams working on backend systems, distributed applications, and developer tools.

- **LinkedIn:** [Mohammad Anas](https://www.linkedin.com/in/mohammad-anas-790556236)
- **GitHub:** [MohammadAnas-07](https://github.com/MohammadAnas-07)
- **Portfolio:** [Visit my portfolio](https://mohammad-anas.vercel.app/)
- **Email:** [ansarianas53665@gmail.com](mailto:ansarianas53665@gmail.com)

I believe the best way to demonstrate engineering ability is to make the work available for others to inspect. Feel free to explore the repositories.
