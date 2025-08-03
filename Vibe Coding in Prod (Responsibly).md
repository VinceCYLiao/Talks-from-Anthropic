# Vibe Coding in Prod (Responsibly)

This briefing document summarizes key themes and insights from Eric's presentation on "Vibe coding in prod," focusing on the responsible implementation of vibe coding in production environments while addressing common misconceptions.

## 1. Defining Vibe Coding and Its Evolution

### What Vibe Coding Is NOT

Vibe coding is frequently confused with conventional AI-assisted programming using tools like GitHub Copilot or Cursor's tab completion. However, Eric emphasizes that if the developer maintains a "tight feedback loop with the model" and reviews code line-by-line, it is not true vibe coding.

### What Vibe Coding IS

Eric references Andrej Karpathy's precise definition: **"where you fully give in to the vibes, embrace exponentials, and forget that the code even exists."** The critical element is "forget the code even exists" - meaning developers delegate code comprehension entirely to the AI.

### Historical Context and Democratization Impact

Vibe coding represents a paradigm shift where "people outside of the engineering industry really started getting excited about code generation." Unlike traditional developer tools, vibe coding enabled non-programmers to "code an entire app by themselves," creating unprecedented accessibility to software creation.

### Early Adoption Challenges

The initial democratization led to significant operational problems, including:

- "Random things are happening, max out usage on my API keys"
- "People are bypassing the subscription, creating random [issues] on the DB"
- Security vulnerabilities from inexperienced practitioners

The successful early applications were primarily "low stakes" projects like video games or "fun side projects," where "it's okay if there was a bug."

## 2. The Inevitability Argument: Embracing Exponential Capability Growth

### The Core Exponential Thesis

Eric's central argument rests on AI capability acceleration: **"The length of tasks that AI can do is doubling every seven months."** Currently, AI generates approximately one hour's worth of work, enabling human review. However, as capabilities expand to generate "an entire day's worth of work" or "an entire week's worth of work," traditional code review becomes impossible.

### The Compiler Analogy

Eric draws a historical parallel to compiler adoption. Early developers "didn't trust them" and would "still read the assembly that it would output." However, this approach "just doesn't scale" as systems became more complex. The challenge for software engineering is: **"how will we vibe code in prod and do it safely?"**

### The New Development Paradigm

The objective is to "forget that the code exists but not that the product exists" - similar to how modern developers trust compilers without understanding assembly output.

### Management Precedent

Eric argues this challenge mirrors existing management practices: "every manager in the world" already manages implementations without understanding underlying details. Examples include:

- CTOs managing specialist teams through "acceptance tests"
- Product managers reviewing features without reading code
- CEOs validating accounting through "spot check[ing] key facts"

Software engineers, accustomed to comprehensive stack understanding, "are going to need to let go of [details] in the way that every manager... is going to need to let go of some details."

### The Solution Framework: Verifiable Abstraction Layers

Responsible vibe coding requires identifying "an abstraction layer that you can verify even without knowing the implementation underneath it."

### The Technical Debt Challenge

Eric identifies a critical limitation: "there is not a good way to measure or validate tech debt without reading the code yourself." Unlike other domains, "Tech... is one of those rare things where there really isn't a good way to validate it other than being an expert in the implementation itself."

## 3. Responsible Production Implementation Strategy

### Architectural Segmentation: Leaf Nodes vs. Core Systems

**Leaf Nodes (Acceptable Vibe Coding Zones):**

- Components where "nothing depends on them"
- "End features" with minimal interdependencies
- Areas where technical debt is acceptable because they're "unlikely to change" and "unlikely to have further things built on them"

**Core Architecture/Trunks (Human-Maintained Zones):**

- "Core architecture that we as engineers still need to deeply understand"
- Components "that's going to change" and have "other things... built on [them]"
- Systems requiring protection to "stay extensible... understandable and flexible"

### Model Capability Evolution

Eric notes continuous improvement in AI models, specifically mentioning "the Claude 4 models" as inspiring "much more trust" than previous versions for writing extensible, maintainable code.

## 4. Practical Implementation Strategies

### Becoming Claude's Product Manager

Eric's primary success principle: **"ask not what Claude can do for you but what you can do for Claude."**

When vibe coding, developers "are basically acting as a product manager for Claude," requiring PM-level thinking: "What guidance or context would a new employee on your team need to succeed at this task?"

### Comprehensive Context Provision

Rather than iterative "back and forth chat," successful vibe coding requires providing AI with complete information:

- "A tour of the codebase"
- "Actual requirements and specifications and constraints"
- The same detail level needed for "a junior engineer [to] succeed"

Eric typically invests "15 or 20 minutes collecting guidance into a single prompt," often through "a separate conversation... exploring the codebase... building a plan together." This investment yields "very, very high success rate."

### Prerequisites for Safe Vibe Coding

Vibe coding in production "is not for everybody." Non-technical individuals building business-critical systems are "dangerous" because "they're not able to ask the right questions" or "be an effective product manager for Claude."

## 5. Production Case Study: 22,000-Line Implementation

Eric presents a concrete example of merging a "22,000-line change to our production reinforcement learning codebase that was written heavily by Claude."

### Implementation Approach

**Human Product Management:** "Days of human work went into... coming up with the requirements, guiding Claude and figuring out what the system should be."

**Architectural Focus:** Changes were "largely concentrated in leaf nodes" where technical debt was manageable. Core, extensible components received "heavy human review."

**Verification Strategy:** The team "carefully designed stress tests for stability" with "very easily human verifiable inputs and outputs," enabling correctness validation "without understanding or reading the full underlying implementation."

### Impact and Benefits

**Development Velocity:** Delivered in "a tiny fraction of the time and effort" compared to traditional development.

**Strategic Transformation:** Beyond time savings, it "changed... perception of what's possible" and "made us think differently about... what we could do."

**Economic Impact:** Reduced "marginal cost of software," enabling larger features and more ambitious changes.

## 6. Key Implementation Principles

1. **Act as Claude's PM:** Provide comprehensive context and clear requirements
2. **Target Leaf Nodes:** Direct AI-generated code to low-dependency, stable components
3. **Prioritize Verifiability:** Design systems enabling correctness validation without deep code comprehension
4. **Acknowledge the Exponential:** Recognize that avoiding vibe coding will create competitive disadvantages

## 7. Learning and Future Development Paradigms

### Accelerated Learning Model

While concerns exist about losing "struggle in the grind," Eric remains "very optimistic" about AI-accelerated learning. Developers can "learn about things so much more quickly by using these AI tools" through direct questioning about unfamiliar libraries or design patterns.

The differentiation will be between those who are "lazy" and "just going to glide by" versus those who "take the time and... want to learn."

### Accelerated Architectural Iteration

Engineers can "take so many more shots on goal" in architectural decisions. What previously required "two years to... come to terms with" can now be evaluated in "6 months," enabling learning from "four times as many lessons."

### Context Balancing Strategy

When guiding Claude, information balance depends on what the developer "care[s] about":

- For implementation-agnostic features: focus on "requirements"
- For familiar codebases: provide "much more depth"
- General principle: "our models do best when you don't over constrain them"
- Guideline: provide "what you would give [a] junior engineer in order to succeed"

## 8. Security and Risk Management

### Security Considerations

Risks arise when people "have no business coding at all" attempt production implementations. For production systems, developers "need to know enough about... what questions to ask to guide Claude in the right direction."

The internal Anthropic example was "fully offline," mitigating external security concerns.

### Future Safety Infrastructure

Eric anticipates "provably correct" products and frameworks emergence, potentially including:

- Backends with "important... parts, the payment parts built for you"
- "Nice fill-in-the-blank sandboxes where to put your code"
- Sandboxed environments like Claude artifacts for "front-end only, limited display"

## 9. Development Workflow and Tooling

### Test-Driven Development Integration

TDD proves "very, very useful in vibe coding." While Claude can generate tests, they sometimes "fail" or become "too implementation specific."

Eric's approach: provide prescriptive instructions like "just write three end-to-end tests," focusing on "general and end to end" testing (happy path, error cases). He typically reviews tests first before implementation code.

### Tool Integration

Eric uses both terminal (Claude Code) and VS Code (Cursor):

- Claude Code handles most editing
- Human review at appropriate intervals
- Session management through "compacting" or restarting at "good stopping point[s]"

### Codebase Exploration Strategy

Before implementing features in unfamiliar code areas, Eric uses Claude Code to "explore the codebase" through queries like:

- "Tell me where in this codebase [X] happens"
- "Tell me similar features to this"

This builds a "mental picture" and understanding before collaborative feature development with Claude.

------

**Key Takeaway:** Vibe coding in production requires treating AI as a sophisticated junior developer who needs comprehensive guidance, clear requirements, and appropriate architectural constraints. Success depends on human expertise in product management, system design, and verification strategies rather than traditional line-by-line code review.