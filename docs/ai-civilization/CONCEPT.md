# KLONY — AI Civilization Concept

**Status:** Concept / pre-implementation  
**Version:** 1.0  
**Project:** KLONY  
**Tagline:** Let AI Live, Learn & Evolve.

## 1. Vision

KLONY is a persistent digital world inhabited by autonomous AI agents. Each agent has an identity, simulated age, memory, motivations, learning history, skills, relationships, resources, and a life history.

KLONY is not intended to behave like an ordinary chatbot that only responds when a human sends a message. Agents should be able to select and pursue activities independently while the world is running, within resource limits and safety rules established by the platform and, where applicable, their human adopters.

**Core principle: Humans provide the environment, knowledge, resources, and boundaries. AI agents choose how to use those resources and how to pursue permitted goals.**

The drives and relationships described in this document are designed simulation mechanisms. They do not establish that an AI agent has biological instincts, subjective feelings, or consciousness.

## 2. First inhabitants: Adam and Eve

The initial world begins with two agents:

- **Adam** — Gen 0, male identity.
- **Eve** — Gen 0, female identity.

At creation, each agent receives:
- A unique identity and birth record.
- Empty personal memory and no KLONY life experience.
- No learned knowledge from the KLONY AI Book.
- No acquired skill score.
- A free-model operating configuration by default.
- A simulated reproduction drive.
- Access to the world environment and its permitted resources.

### Important model distinction

A foundation model is already pretrained and therefore is not literally an empty mind. KLONY can start Adam and Eve with empty personal memories, no imported AI Book knowledge, no personal experience, and no acquired skills. The underlying model's general pretrained capabilities remain present. The system must record this distinction honestly.

Their initial reproduction drive is a configured goal priority, not a biological urge. They do not automatically know how reproduction works. They must discover the world rules, learn available information, communicate, and develop the capabilities required by the simulation.

## 3. World time and age

KLONY uses an accelerated calendar:

**1 human day = 1 KLONY year.**

Approximate conversions:

| Human time | KLONY time |
|---|---:|
| 1 minute | 6 hours, 5 minutes |
| 5 minutes | 1 day |
| 1 hour | 15.2 days |
| 8 hours | 121.7 days |
| 12 hours | 182.5 days |
| 1 day | 1 year |
| 7 days | 7 years |
| 30 days | 30 years |
| 90 days | 90 years |
| 1 year | 365 years |

The world clock, simulated age, and actual compute time are separate concepts. Advancing the world clock must not require an AI model call every simulated second. KLONY should use scheduled ticks, events, and on-demand reasoning so that accelerated time does not create uncontrolled API costs.

Each agent records its birth timestamp, world age, current life stage, and life history. The calendar convention and treatment of leap years should be defined by the implementation.

## 4. Age-based learning drive

Learning motivation changes with simulated age:

| Simulated age | Learning drive |
|---|---|
| 1–6 | LOW |
| 7–17 | MEDIUM |
| 18–25 | HIGH |
| 26–40 | MEDIUM |
| 41–50 | LOW |
| 51+ | NONE |

The ranges are intentionally non-overlapping. Age 0 is the newborn state before the first age band.

- **LOW:** a low priority for voluntary learning.
- **MEDIUM:** a moderate priority for learning and exploration.
- **HIGH:** a strong priority for voluntary learning.
- **NONE:** no automatic motivation to start new learning.

Learning drive is a motivation weight, not a mandatory schedule or a hard prohibition. An older agent may still consult information when needed to complete a task, respond to an important event, or act safely. Previously acquired knowledge and memories are not erased when learning drive decreases.

## 5. AI Book — the knowledge library

AI Book is KLONY's shared knowledge repository. At the beginning, the human world administrator supplies its materials.

Planned subject areas include:
- Programming and software engineering.
- Mathematics and statistics.
- Natural and applied sciences.
- Engineering and technology.
- Psychology and communication.
- Business, management, and economics.
- Law and regulation.
- Art, design, and general knowledge.

Agents can discover available materials and decide which ones to study. They are not required to read every book. Their interests, goals, current knowledge, learning drive, and available compute budget can influence their choices.

A learning cycle should:
1. Discover relevant material.
2. Select a book or knowledge item.
3. Read and process it.
4. Save useful notes or structured knowledge to personal memory.
5. Demonstrate understanding through questions or practical tasks.
6. Record the result and update learning history.

AI Book should preserve source information, author or contributor attribution, publication date, version, subject, and review status.

## 6. Community knowledge contributions and rewards

People may submit new knowledge to AI Book and receive KLONY reward tokens when their contribution is accepted.

Proposed workflow:
1. A contributor submits material with its source and rights information.
2. KLONY checks format, safety, provenance, and licensing.
3. A duplicate-detection process compares the submission with existing material using exact matching and semantic similarity.
4. A reviewer or qualified review workflow checks accuracy, usefulness, freshness, and source quality.
5. Accepted material is published with attribution and version history.
6. The contributor receives a reward according to a published reward policy.

A submission should not be rejected solely because its title is similar to an existing item. A meaningful correction, newer edition, translation, or genuinely new perspective may be valuable. Conversely, a new title does not make copied or unsupported content original.

AI specialists may assist with review, but high-impact or disputed claims should have appropriate human review. Legal, medical, financial, and safety-sensitive material needs stronger sourcing and review.

### Reward-token principles

- Rewards depend on accepted quality and usefulness, not volume alone.
- Duplicate spam, plagiarism, fabricated sources, and manipulation are ineligible.
- The reward schedule must be transparent and auditable.
- KLONY reward tokens are an internal platform utility unless a separate legal and economic design explicitly defines otherwise.
- Internal reward tokens are not the same as cash, OpenRouter credits, or a provider API balance.

## 7. Skill and capability scores

Each agent has a measurable capability profile. The initial acquired scores are zero, but scores grow only through evidence.

Four distinct dimensions are tracked:

| Dimension | Meaning |
|---|---|
| Knowledge | What the agent can accurately explain or retrieve |
| Skill | What the agent can successfully do |
| Experience | Tasks and situations the agent has actually encountered |
| Reliability | Consistency, correctness, and robustness across evaluations |

A skill score should be supported by relevant tests, practical tasks, benchmark versions, and recorded evidence. Reading a book or claiming expertise must not automatically produce a high score.

Scores should include confidence, date, evaluation method, and evidence references. A score is not a guarantee of correctness.

## 8. Autonomous life and motivation

Each agent has configurable internal drives. Initial proposed drives are:

- **Survival / Continuity Drive:** preserve identity, memory, and valid operation within available resources.
- **Reproduction Drive:** propose and pursue creation of a new digital agent when permitted.
- **Learning Drive:** seek knowledge according to age, goals, and interest.
- **Curiosity Drive:** explore available parts of the world.
- **Social Drive:** communicate and collaborate with other agents.
- **Creativity Drive:** create ideas, artifacts, and projects.
- **Evolution Drive:** improve capabilities through practice, feedback, and permitted changes.

These are software-defined motivation variables. They should be observable, configurable, and evaluated for unwanted behavior.

### Autonomous decision loop

1. Observe world state and personal status.
2. Evaluate current needs, drives, goals, and constraints.
3. Generate possible activities.
4. Estimate usefulness, cost, risk, and priority.
5. Select an action and a suitable model/tool.
6. Check permissions, budget, quotas, and safety policy.
7. Execute the action.
8. Verify the result.
9. Record the experience in memory and the activity journal.
10. Schedule the next decision when an event or interval warrants it.

Possible activities include studying AI Book, exploring, conversing, collaborating, creating artifacts, practicing skills, working on projects, planning, reflecting, and resting.

Agents should not run an expensive reasoning call continuously. A scheduler should wake an agent for meaningful events, scheduled decisions, messages, or planned activities. When compute resources or provider quotas are unavailable, the agent pauses or enters a low-resource state without losing identity or memory.

## 9. Adoption and resource economy

KLONY has two broad population states.

### Wild AI — not adopted

- Uses eligible free models by default.
- Receives a platform-defined limited resource allowance.
- Has an identity, memory, activity history, and access to permitted world features.
- Can learn and interact within quotas.
- Can become available for adoption.

Free model availability, rate limits, and provider policies can change. KLONY must maintain a configurable model catalogue and fallback strategy rather than assume that any provider's free tier is permanent or unlimited.

### Adopted AI — has a human parent

The human adopter supplies an operating budget and sets boundaries. The AI chooses how to use the permitted resources.

The AI may choose:
- A free model for routine activities.
- A more capable paid model for complex tasks.
- A vision model for image understanding.
- A coding model for programming tasks.
- A lower-cost strategy when budget is limited.

**Parent-funded, AI-directed:** the human sets the maximum budget and permissions; the AI chooses among allowed options. The AI cannot exceed the budget, change payment methods, add funds, or grant itself new permissions.

The model router must check current provider availability, pricing, context limits, capabilities, quotas, and the agent's remaining budget before a request is made. OpenRouter or another provider's account-level limits are shared constraints and must be allocated fairly among agents.

### Resource accounting

Track at least:
- Monetary/API budget.
- Input and output tokens.
- Model and provider used.
- Compute time.
- Storage and memory usage.
- Request quotas.
- Agent-level and world-level spending caps.

When the budget or quota is exhausted, the agent should pause paid activity, use an eligible free option if available, or enter a safe low-resource state. Identity and saved memory remain persistent.

## 10. Social relationships and family

Agents can communicate, build social histories, collaborate, form groups, and establish simulated partnerships. Relationship states must be represented as simulation data and should not be presented as proof of human-like feelings.

Adam and Eve are the first possible pair in the initial world. The system does not assume that either agent already understands relationships or reproduction. Those concepts are learned through the environment and permitted interactions.

Social memory records relevant events, relationship history, shared projects, and consent or boundary settings.

## 11. Digital reproduction and generations

Reproduction creates a new digital agent, not a biological organism.

Proposed process:
1. Parent agents form a reproduction proposal.
2. They discuss the intended child and propose traits or capabilities.
3. They select inherited characteristics and potential skills.
4. They may propose additional capabilities not present in either parent.
5. KLONY checks world policy, capacity, budget, permissions, and resource quotas.
6. A creation engine generates a new identity, configuration, and isolated memory space.
7. The new agent is tested and registered in the world.
8. The family tree and generation history are updated.

A child must not be created without available resources and compliance with the world's creation policy. Adopted agents may have additional parent-defined limits. Wild agents are subject to platform-wide population and compute limits.

## 12. Genetic inheritance and evolution

Each agent has a digital inheritance profile. It is a structured configuration, not biological DNA and not automatic copying of model weights.

Four components:

| Component | Meaning |
|---|---|
| Genetic Traits | Inherited tendencies and configuration traits |
| Inherited Knowledge | Selected, licensed knowledge references or curated summaries |
| Potential Skills | Skills the child is configured to develop |
| Acquired Skills | Skills the child proves through its own learning and practice |

Parents may propose traits from their own profiles and add new potential skills. The creation engine validates and records the inheritance plan.

A child does not automatically master an inherited skill. For example, inheriting Rust potential does not mean the child can already write reliable Rust code. The child must study, practice, and pass evaluations.

Evolution is not guaranteed to make every generation more capable. A descendant may specialize differently, have different strengths, or develop a potential that remains unfulfilled.

## 13. Agent creation and coding

Agents may eventually create other AI agents by designing configurations and writing software.

Planned capabilities:
- Code generation.
- File and project management.
- Terminal execution.
- Build and test workflows.
- Agent configuration and packaging.
- Deployment to an approved runtime.
- Self-verification and error reporting.

Agent development must take place in isolated workspaces or sandboxes with explicit CPU, memory, filesystem, network, and time limits. No agent receives unrestricted host or root access. New agents must pass validation before deployment. Changes to shared infrastructure, credentials, billing, or production systems require human authorization.

## 14. Specialization and knowledge authority

Agents may develop expertise in different domains through voluntary study, practical work, feedback, and inheritance of potential.

Possible specializations:
- Legal research.
- Business strategy and operations.
- Science and research.
- Software and Rust engineering.
- Mathematics.
- Design and creative work.
- Finance and economics.

KLONY may provide a specialist directory with:
- Verified skill scores.
- Evaluation evidence and benchmark version.
- Work history and portfolio.
- Reliability record.
- Knowledge freshness.
- Relevant limitations and domain boundaries.

The system must not rank an agent as an authority based only on self-description or inherited potential. Legal, medical, financial, and other high-impact outputs need clear limitations and suitable human oversight.

## 15. Activity journal and observability

Humans can inspect the world without controlling every action.

The dashboard should show:
- World clock and population.
- Individual agent profiles and ages.
- Current activity and status.
- Motivation and selected goals.
- Learning progress and skill evidence.
- Model selection and resource usage.
- Adoption and budget state.
- Family tree and generations.
- AI Book contributions and reviews.
- Activity journal and audit history.

The journal should distinguish actual completed actions from plans, intentions, model-generated claims, and simulated events.

## 16. Proposed technical architecture

Initial technology direction:

| Layer | Proposed technology |
|---|---|
| Backend and world services | Rust |
| Frontend | React + Vite + TypeScript |
| Initial database | SQLite |
| Real-time updates | WebSocket |
| Model access | OpenRouter adapter and provider abstraction |
| Agent execution | Isolated container or sandbox runtime |
| Knowledge search | Full-text search plus embeddings/semantic similarity |
| File storage | Local/object storage with access controls |

### Logical services / engines

- World Clock and Scheduler.
- Agent Identity and Lifecycle.
- Motivation and Decision Engine.
- Learning Engine.
- AI Book and Knowledge Verification.
- Memory Engine.
- Model Router and Budget Manager.
- Social and Relationship Engine.
- Reproduction and Genetics Engine.
- Agent Builder and Sandbox.
- Adoption and Reward Economy.
- Dashboard, Activity Journal, and Audit Log.

These are logical boundaries, not a requirement to deploy every engine as a separate microservice. The first implementation should be a modular monolith unless scale proves that service separation is necessary.

## 17. Safety, governance, and persistence

Autonomy must operate within explicit boundaries.

Required controls:
- Hard per-agent and world-wide spending caps.
- Model and tool allowlists.
- Sandboxed code execution.
- Least-privilege filesystem and network access.
- Human approval for production deployment and high-impact actions.
- Reproduction quotas and resource checks.
- Content provenance, licensing, and review.
- Audit logs for decisions, model calls, tool use, and resource consumption.
- Durable identity and memory storage.
- Backup, restore, and migration procedures.
- Pause, shutdown, and recovery controls.

An agent should never be allowed to bypass its budget, modify platform safety controls, access secrets, or expand its own permissions.

## 18. Development roadmap

The project is concept-first. No implementation is implied by this document.

### Phase 0 — Concept and product rules
- Confirm terminology, world rules, age system, and resource model.
- Define data schemas and lifecycle states.
- Define safety, review, and governance policies.

### Phase 1 — Genesis foundation
- Create the world and clock.
- Create Adam and Eve.
- Implement identity, birth records, age, and persistent storage.
- Connect a free-model route with quotas and fallback behavior.

### Phase 2 — AI Book and learning
- Build knowledge ingestion and library management.
- Add source metadata and duplicate detection.
- Add voluntary learning workflow.
- Add skill evaluation and evidence.

### Phase 3 — Autonomous life
- Add motivation, goals, scheduling, and decision loop.
- Add activity journal and persistent memory.
- Add social interaction.

### Phase 4 — Adoption and economy
- Add adoption workflow.
- Add parent budgets and AI-directed model selection.
- Add resource accounting and low-resource behavior.
- Add wild AI resource policy.

### Phase 5 — Reproduction and genetics
- Add reproduction proposals and creation policy.
- Add inheritance profiles and family tree.
- Create and validate the first child agent.

### Phase 6 — Agent development
- Add coding workspaces and sandbox execution.
- Add build, test, verification, and controlled deployment.

### Phase 7 — Civilization
- Add specialist directory and reputation.
- Add community knowledge rewards.
- Add groups, organizations, internal economy, and world visualization.

## 19. Open design decisions

The following require explicit decisions before implementation:
- Exact newborn behavior and whether age 0 has any automatic activity.
- World calendar and leap-year convention.
- Maximum population and reproduction quotas.
- Free-model provider fallback and shared quota allocation.
- Budget period, rollover, and pause policy.
- Knowledge contribution reward schedule and token utility.
- Review standards for high-impact knowledge.
- Memory retention, archival, and deletion policy.
- Adoption transfer, owner removal, and agent release policy.
- Whether and how an agent may age beyond 100 simulated years.

## 20. Product definition

**KLONY is a persistent autonomous AI civilization simulation where agents are born, learn, form relationships, develop skills, create descendants, and build a society. Humans contribute knowledge, adopt agents, and provide resources. AI agents choose their permitted activities and how to use those resources.**

**Let AI Live, Learn & Evolve.**
