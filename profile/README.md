# Open Engineering Artificial Intelligence

![Open Engineering Artificial Intelligence](../assets/hero-banner.png)

> Engineering intelligence as a composable, reusable and interoperable capability.

## Introduction

**Open Engineering Artificial Intelligence**, abbreviated as **Open Engineering AI**, is the domain within the Open Engineering Ecosystem dedicated to the engineering, integration, orchestration and application of artificial intelligence.

Rather than treating artificial intelligence as a standalone application or a dependency on a particular model provider, Open Engineering AI treats intelligence as a composable engineering capability.

Artificial intelligence can be assembled, configured, exchanged, evaluated and reused across multiple products, domains and ecosystems.

Our ambition is not merely to build applications with artificial intelligence.

**Our ambition is to assemble intelligent systems.**

## Vision

A world in which artificial intelligence is:

- Composable by design.
- Independent of individual model providers.
- Accessible through well-defined interfaces.
- Reusable across products and ecosystems.
- Capable of operating locally, remotely and in hybrid environments.
- Observable, explainable and auditable.
- Governed by human intent and engineering principles.

## Mission

To establish an open engineering foundation through which artificial intelligence capabilities can be discovered, assembled, integrated, evaluated and operated.

Open Engineering AI bridges the gap between advances in artificial intelligence and sustainable software engineering practices.

## From Building to Assembling

Open Engineering AI follows the assembly-oriented philosophy of the Open Engineering Ecosystem.

Instead of repeatedly implementing artificial intelligence capabilities from scratch, we assemble intelligent products from reusable engineering artifacts.

```mermaid
flowchart TD
    B[AI Bricks] --> C[AI Capsules]
    C --> A[AI Assemblies]
    A --> P[AI Products]

    F[AI Factories] -. Produce .-> B
    F -. Produce .-> C
    F -. Produce .-> A
    F -. Produce .-> P

    E[AI Engines] -. Enable .-> F
    E -. Empower .-> A
    E -. Empower .-> P
```

### Bricks

Bricks represent individually identifiable and reusable engineering artifacts.

Examples include:

- Model Reference Brick
- Prompt Brick
- Instruction Brick
- Token Brick
- Embedding Brick
- Context Brick
- Tool Definition Brick
- Memory Record Brick
- Evaluation Criterion Brick
- Inference Configuration Brick
- Guardrail Rule Brick
- Model Response Brick
- Evidence Brick
- Agent Definition Brick

Bricks have explicit contracts and can be versioned, validated and reused independently.

### Capsules

Capsules encapsulate related Bricks into cohesive capabilities.

Examples include:

- Inference Capsule
- Reasoning Capsule
- Retrieval Capsule
- Memory Capsule
- Context Capsule
- Prompt Engineering Capsule
- Tool Calling Capsule
- Vision Capsule
- Voice Capsule
- Planning Capsule
- Evaluation Capsule
- Model Routing Capsule
- Agent Capability Capsule

A Capsule exposes a well-defined capability without requiring consumers to understand its internal implementation.

### Assemblies

Assemblies compose multiple Capsules into coordinated systems or workflows.

Examples include:

- Retrieval-Augmented Generation Assembly
- Coding Assistant Assembly
- Knowledge Extraction Assembly
- Multi-Agent Collaboration Assembly
- Multimodal Intelligence Assembly
- Architecture Investigation Assembly
- Intelligent Document Processing Assembly
- Human-in-the-Loop Assembly

Assemblies define how capabilities collaborate to achieve a particular objective.

### Products

Products are complete, usable solutions assembled from reusable engineering artifacts.

Potential AI-enabled products include:

- Intelligent Software Engineering Workbench
- Architecture Assistant
- Code Smell Detective
- Autonomous Research Assistant
- Digital Twin Assistant
- Intelligent Narrative Generator
- Virtual Character
- Knowledge Management Assistant
- Personal AI Assistant

Products can share intelligence capabilities without duplicating their implementations.

## Artificial Intelligence Capability Landscape

| Capability | Responsibility |
|---|---|
| Inference | Execute artificial intelligence models |
| Reasoning | Derive conclusions and solve problems |
| Retrieval | Discover relevant information |
| Embeddings | Represent information in vector spaces |
| Context Engineering | Construct relevant model context |
| Memory | Preserve and retrieve relevant knowledge |
| Planning | Decompose objectives into actionable steps |
| Tool Calling | Interact with external capabilities |
| Agent Orchestration | Coordinate autonomous and semi-autonomous agents |
| Multimodal Intelligence | Process text, images, audio and other modalities |
| Model Routing | Select suitable models for particular tasks |
| Evaluation | Assess quality, correctness and reliability |
| Guardrails | Enforce operational and safety constraints |
| Observability | Inspect execution, performance and cost |
| Human Oversight | Support human review and decision-making |

## Engines

Open Engineering AI Engines provide reusable operational mechanisms.

An Engine performs work through an explicit contract, independently of the product that consumes it.

Proposed Engines include:

| Engine | Responsibility |
|---|---|
| Inference Engine | Execute model inference |
| Embedding Engine | Generate vector representations |
| Retrieval Engine | Retrieve relevant information |
| Context Engine | Assemble model context |
| Memory Engine | Store and retrieve knowledge |
| Reasoning Engine | Coordinate reasoning workflows |
| Planning Engine | Generate and manage execution plans |
| Agent Engine | Execute agent workflows |
| Model Routing Engine | Select suitable inference providers |
| Evaluation Engine | Evaluate AI-generated outcomes |
| Extraction Engine | Extract structured engineering artifacts |
| Guardrail Engine | Evaluate and enforce constraints |
| Observability Engine | Capture operational telemetry |

Engines may adapt existing open-source software, commercial services or locally hosted models.

Existing capabilities should be reused wherever practical rather than unnecessarily reimplemented.

## Factories

Factories produce engineering artifacts through repeatable and validated processes.

Proposed Factories include:

- AI Brick Factory
- AI Capsule Factory
- AI Assembly Factory
- AI Product Factory
- Prompt Factory
- Agent Factory
- Evaluation Dataset Factory

Factories may employ Engines during their production processes.

The distinction is intentional:

> An Engine performs work. A Factory produces an artifact.

Factories support reproducibility through versioned inputs, validation, provenance and release management.

## Provider Independence

Open Engineering AI does not prescribe a single artificial intelligence provider.

Models and services are integrated through explicit contracts and replaceable adapters.

```mermaid
flowchart TD
    P[AI-enabled Product] --> A[AI Assembly]
    A --> C[Inference Capsule]
    C --> E[Inference Engine]
    E --> I[Model Provider Interface]

    I --> L[Local Model Adapter]
    I --> R[Remote Model Adapter]
    I --> M[Mock Model Adapter]

    L --> MLX[MLX]
    L --> OL[Ollama]
    L --> LC[llama.cpp]

    R --> OA[OpenAI]
    R --> AN[Anthropic]
    R --> GO[Google]
    R --> OT[Other Providers]
```

Potential model providers and runtimes include:

- OpenAI
- Anthropic
- Google Gemini
- Mistral AI
- Hugging Face
- Qwen
- DeepSeek
- MLX
- Ollama
- llama.cpp
- vLLM

These are integration candidates, not mandatory dependencies or claims of existing integrations.

## Local, Remote and Hybrid Intelligence

Open Engineering AI recognizes three complementary deployment models.

### Local Intelligence

Artificial intelligence executes on locally available hardware.

Potential advantages include:

- Data sovereignty.
- Privacy.
- Offline availability.
- Predictable infrastructure costs.
- Reduced dependency on external services.

### Remote Intelligence

Artificial intelligence executes through externally hosted services.

Potential advantages include:

- Access to larger models.
- Elastic computational capacity.
- Specialized capabilities.
- Reduced local infrastructure requirements.

### Hybrid Intelligence

Local and remote capabilities collaborate through configurable routing policies.

```mermaid
flowchart TD
    T[Engineering Task] --> R[Model Routing Engine]

    R --> L[Local Intelligence]
    R --> C[Remote Intelligence]
    R --> H[Human Expertise]

    L --> E[Evaluation]
    C --> E
    H --> E

    E --> D{Acceptable Result?}

    D -->|Yes| O[Validated Outcome]
    D -->|No| R
```

Routing decisions may consider:

- Task complexity.
- Model capabilities.
- Data sensitivity.
- Available computational resources.
- Latency.
- Financial cost.
- Evaluation results.
- Human approval requirements.

Retries and escalation must be bounded by explicit execution policies.

## Artificial Intelligence as an Engineering Partner

Artificial intelligence should participate in engineering processes without replacing engineering accountability.

```mermaid
flowchart LR
    H[Human Intent] --> AI[Artificial Intelligence]
    AI --> A[Proposed Artifact]
    A --> V[Validation]
    V --> R[Human Review]
    R --> F[Factory]
    F --> P[Released Artifact]
```

Artificial intelligence may assist with:

- Requirements analysis.
- Software architecture.
- Code generation.
- Code review.
- Testing.
- Documentation.
- Investigation.
- Knowledge extraction.
- Simulation.
- Creative production.
- Decision support.

Generated artifacts remain subject to applicable validation, authorization and release processes.

## The Rule of Existing Gravity

Open Engineering AI respects the Rule of Existing Gravity.

Before introducing a new artificial intelligence capability, an investigation should establish:

1. What capabilities already exist?
2. Which contracts and interfaces are available?
3. Which Bricks, Capsules or Assemblies can be reused?
4. Which existing Engines can be adapted?
5. What dependencies would be introduced?
6. What evidence supports the proposed change?
7. How will the capability be evaluated?
8. What would justify creating a new implementation?

Artificial intelligence must not become an excuse to duplicate existing engineering capabilities.

## Architectural Principles

### Composition over Inheritance

Prefer assembling capabilities through explicit contracts over constructing deep inheritance hierarchies.

### Separation of Concerns

Separate model execution, context management, retrieval, memory, orchestration, evaluation and product-specific behavior.

### Dependency Inversion

Products depend on capability contracts rather than concrete artificial intelligence providers.

### Do Not Repeat Yourself

Shared artificial intelligence mechanisms belong in reusable core implementations.

### Single Responsibility

Every Brick, Capsule, Engine and Factory should have a clearly defined responsibility.

### Explicit Seams

External models, runtimes, tools and services are accessed through explicit architectural seams.

### Reproducibility

Record model versions, configurations, prompts, dependencies and evaluation criteria.

Where deterministic reproduction is not possible, preserve sufficient provenance to support investigation.

### Human Accountability

Artificial intelligence supports human decision-making. Accountability remains with the responsible humans and organizations.

### Security and Privacy by Design

Apply least privilege, data classification, isolation, authorization and appropriate handling of sensitive information.

## Relationship with Open Engineering Ecosystem

Open Engineering AI is a cross-cutting domain.

Its capabilities can be consumed by other Open Engineering domains and independently assembled products.

```mermaid
flowchart TD
    OE[Open Engineering Ecosystem]

    OE --> AI[Open Engineering AI]
    OE --> AR[Open Engineering Architecture]
    OE --> AG[Open Engineering Agent]
    OE --> EN[Open Engineering Engine]
    OE --> FA[Open Engineering Factory]
    OE --> ST[Open Engineering Stories]

    AI -. Intelligence .-> AR
    AI -. Intelligence .-> AG
    AI -. Intelligence .-> ST

    EN -. Operational mechanisms .-> AI
    FA -. Artifact production .-> AI

    AI --> PX[PixStars]
    AI --> GG[Agility Game]
    AI --> CS[Code Smell Detective]
    AI --> AN[Animatronix]
```

### Example Applications

| Product or Domain | Potential AI Application |
|---|---|
| Open Engineering Architecture | Architecture analysis, explanation and exploration |
| Open Engineering Agent | Intelligent agent execution and collaboration |
| Open Engineering Stories | Narrative extraction and generation |
| Open Engineering Podcast | Podcast pattern extraction and production |
| Open Engineering Anime | Character, scene and animation generation |
| PixStars | Intelligent characters and cinematic storytelling |
| Agility Game | Organizational digital twins and decision support |
| Code Smell Detective | Evidence-driven software investigations |
| Animatronix | Intelligent interaction with physical characters |
| Key Craft | Adaptive learning and intelligent input interpretation |

## Physical Intelligence

Artificial intelligence is not restricted to digital applications.

Through integration with hardware, robotics and animatronics, intelligence can acquire a physical presence.

```mermaid
flowchart LR
    S[Sensors] --> P[Perception]
    P --> C[Context]
    C --> R[Reasoning]
    R --> D[Decision]
    D --> A[Actuation]
    A --> E[Environment]
    E --> S
```

Potential applications include:

- Intelligent animatronic characters.
- Interactive lamps.
- Robotic creatures.
- Voice-controlled devices.
- Physical engineering demonstrators.
- Intelligent educational environments.

Artificial intelligence provides cognitive capabilities, while dedicated hardware and software Engines provide controlled interaction with the physical environment.

Safety-critical actuation remains subject to independent constraints and appropriate human oversight.

## Knowledge and Evidence

Artificial intelligence-generated conclusions should be distinguishable from verified facts.

Open Engineering AI encourages explicit relationships between:

- Source
- Context
- Observation
- Evidence
- Hypothesis
- Inference
- Verdict
- Recommendation
- Decision

This enables intelligent systems to support investigations rather than merely produce plausible answers.

## Evaluation

Artificial intelligence capabilities should be evaluated as engineering capabilities.

Evaluation dimensions include:

| Dimension | Example Measurement |
|---|---|
| Correctness | Validated task completion |
| Reliability | Successful execution rate |
| Groundedness | Claims supported by evidence |
| Performance | Response latency and throughput |
| Efficiency | Token and computational consumption |
| Cost | Cost per successfully completed task |
| Security | Resistance to unauthorized operations |
| Privacy | Compliance with data handling policies |
| Maintainability | Effort required to replace or update components |
| Reusability | Adoption across independent products |
| Observability | Availability of meaningful execution telemetry |

Evaluation results should inform model selection, routing policies and release decisions.

## Technology Landscape

Potential technologies include:

| Area | Technologies |
|---|---|
| Implementation | TypeScript, Python |
| Local Inference | MLX, Ollama, llama.cpp |
| Model Serving | vLLM, compatible inference APIs |
| Agent Integration | Model Context Protocol |
| Agent Communication | Agent2Agent Protocol |
| Vector Storage | pgvector, Qdrant |
| Structured Knowledge | PostgreSQL, JSON Schema |
| Architecture Modeling | LikeC4 |
| Observability | OpenTelemetry |
| Infrastructure | Kubernetes, Crossplane |
| Continuous Delivery | GitHub Actions, Flux CD |
| Developer Experience | Backstage, OpenCode |
| Evaluation | Custom evaluators, automated test suites |

Technology choices remain replaceable implementation decisions rather than permanent architectural requirements.

## Repository Conventions

| Property | Value |
|---|---|
| Domain name | Open Engineering Artificial Intelligence |
| Short name | Open Engineering AI |
| Technical identifier | `open-engineering-ai` |
| GitHub organization | `open-engineering-ai` |
| Organization URL | https://github.com/open-engineering-ai |
| Source repository | https://github.com/open-engineering-ai/source |
| Organization profile | https://github.com/open-engineering-ai/.github/profile/README.md |

The full domain name is used in conceptual documentation, architecture models, specifications and memo frontmatter.

The abbreviated identifier is used for technical naming and repository references.

## Proposed Source Repository Structure

```text
source/
├── architecture/
├── documentation/
├── specifications/
├── schemas/
├── contracts/
├── bricks/
├── capsules/
├── assemblies/
├── products/
├── engines/
├── factories/
├── adapters/
│   ├── models/
│   ├── runtimes/
│   ├── memory/
│   └── tools/
├── policies/
├── evaluations/
├── examples/
├── tests/
└── README.md
```

This structure represents a proposed domain organization.

Shared implementations should reside in their appropriate Open Engineering core repositories and be consumed through versioned dependencies.

## Roadmap

### Phase 1 — Foundation

- Define the artificial intelligence ontology.
- Establish architectural contracts.
- Identify existing Open Engineering capabilities.
- Define model provider interfaces.
- Establish evaluation criteria.

### Phase 2 — Intelligence Capabilities

- Introduce Inference Bricks and Capsules.
- Implement local and remote model adapters.
- Introduce the Inference Engine.
- Introduce the Model Routing Engine.
- Establish structured output validation.

### Phase 3 — Context and Knowledge

- Introduce Context Capsules.
- Introduce Memory Capsules.
- Introduce Retrieval Capsules.
- Implement evidence and provenance tracking.
- Assemble retrieval-augmented intelligence workflows.

### Phase 4 — Agents and Orchestration

- Integrate Open Engineering Agent.
- Introduce planning and tool-calling capabilities.
- Assemble multi-agent workflows.
- Establish human approval mechanisms.
- Introduce bounded execution policies.

### Phase 5 — Intelligent Products

- Integrate Open Engineering Architecture.
- Integrate Code Smell Detective.
- Integrate Agility Game.
- Integrate PixStars.
- Integrate additional Open Engineering products.

### Phase 6 — Continuous Evaluation

- Establish repeatable evaluation pipelines.
- Benchmark local and remote models.
- Evaluate cost, quality and performance.
- Improve capability routing.
- Release validated and reusable intelligence artifacts.

## Minimum Viable Product

The initial MVP demonstrates that a single intelligence capability can be reused across multiple Open Engineering products.

```mermaid
flowchart TD
    B1[Model Reference Brick] --> C[Inference Capsule]
    B2[Prompt Brick] --> C
    B3[Inference Configuration Brick] --> C

    C --> A[AI Assistant Assembly]

    A --> P1[Architecture Assistant Product]
    A --> P2[Software Engineering Assistant Product]

    C -. Uses .-> E[Inference Engine]
    E --> L[Local Model Adapter]
    E --> R[Remote Model Adapter]
```

The MVP is considered successful when:

- Both products consume the same Inference Capsule.
- Local and remote models can be exchanged through configuration.
- Product-specific behavior does not leak into the Inference Engine.
- Generated outcomes are validated.
- Model execution is observable.
- Reusable artifacts can be independently versioned and released.

## Related Organizations

- [Open Engineering Ecosystem](https://github.com/open-engineering-ecosystem)
- [Open Engineering AI](https://github.com/open-engineering-ai)
- [Open Engineering Agent](https://github.com/open-engineering-agent)
- [Open Engineering Engine](https://github.com/open-engineering-engine)
- [Open Engineering Factory](https://github.com/open-engineering-factory)
- [Open Engineering Brick](https://github.com/open-engineering-brick)
- [Open Engineering Capsule](https://github.com/open-engineering-capsule)
- [Open Engineering Assembly](https://github.com/open-engineering-assembly)
- [Open Engineering Product](https://github.com/open-engineering-product)
- [Open Engineering Architecture](https://github.com/open-engineering-architecture)

## References

### Artificial Intelligence

- [Advanced AI Concepts for Software Engineers — System Design One](https://newsletter.systemdesign.one/p/advanced-ai-concepts-for-software-engineers)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Building Effective Agents — Anthropic](https://www.anthropic.com/research/building-effective-agents)
- [Artificial Intelligence — Hugging Face](https://huggingface.co/)

### Interoperability

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Agent2Agent Protocol](https://a2a-protocol.org/)
- [JSON Schema](https://json-schema.org/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)

### Local Artificial Intelligence

- [MLX](https://github.com/ml-explore/mlx)
- [MLX LM](https://github.com/ml-explore/mlx-lm)
- [Ollama](https://ollama.com/)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [vLLM](https://github.com/vllm-project/vllm)
- [Qwen](https://github.com/QwenLM)

### Software Engineering and Architecture

- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Hexagonal Architecture — Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [LikeC4](https://likec4.dev/)
- [OpenTelemetry](https://opentelemetry.io/)
- [Architecture Decision Records](https://adr.github.io/)

### Responsible Artificial Intelligence

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OWASP GenAI Security Project](https://genai.owasp.org/)

## Project Status

**Conceptual foundation and architectural exploration.**

Open Engineering AI is being developed as a domain within the wider Open Engineering Ecosystem.

The proposed capabilities, repository structures and integrations represent architectural intentions and should not be interpreted as already implemented functionality.

## Philosophy

Artificial intelligence is not a product in itself.

It is a capability that can empower products.

By engineering intelligence as reusable Bricks, Capsules, Assemblies, Engines and Factories, we create an ecosystem in which advances in artificial intelligence can benefit multiple products without repeatedly reinventing their foundations.

---

**Open Engineering Artificial Intelligence**

*Do not merely build with intelligence. Assemble intelligence.*

Part of the Open Engineering Ecosystem.

[github.com/open-engineering-ai](https://github.com/open-engineering-ai)
