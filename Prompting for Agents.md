# Prompting for Agents

## What is Prompt Engineering?

Prompt engineering is the practice of systematically improving prompts for LLM applications through testing, evaluation, analysis, and optimization. It's essentially **programming in natural language** and involves **conceptual engineering** - deciding expected behaviors, defining performance criteria, and sharing crisp concepts with the model.

Key skills include:

- Clear, unambiguous writing
- Creating evaluations with a scientific mindset
- Product thinking about ideal model behavior
- Understanding LLM tendencies and limitations
- Analyzing failure modes and edge cases

## Understanding Agents

**Definition**: Agents are models using tools in a loop. They work continuously, make decisions based on feedback, and operate independently until task completion.

### When to Use Agents

Agents are best for **complex and valuable tasks**, not as a universal solution. Consider these criteria:

1. **Task Complexity**: Is the step-by-step process unclear? Agents excel when the path to completion isn't predetermined.
2. **Task Value**: Is it worth the resources? Use agents for high-leverage, revenue-generating, or highly valuable workflows.
3. **Feasibility**: Can you provide necessary tools? Ensure the agent has access to required information and capabilities.
4. **Error Tolerance**: How costly are mistakes? Consider human-in-the-loop approaches for high-stakes scenarios.

### Great Use Cases for Agents

- **Coding**: From design document to PR (high value, complex path)
- **Search**: Errors are recoverable through citations and verification
- **Computer Use**: Can retry and recover from mistakes
- **Data Analysis**: Unknown data formats, quality issues, complex transformations

## Core Principles for Prompting Agents

### 1. Think Like Your Agent

Develop a mental model of the agent's environment and perspective. If a human couldn't understand the task given the tools and context, neither will the AI.

### 2. Provide Reasonable Heuristics

Give clear conceptual frameworks:

- Define concepts like "irreversibility" for safety
- Set explicit stopping conditions
- Provide budget guidelines (e.g., "use under 5 tool calls for simple queries")
- Think of it like managing a fresh college intern

### 3. Tool Selection is Key

- Modern models can handle 100+ tools
- Be explicit about which tools to use when
- Consider company-specific contexts (e.g., "use Slack for internal info")
- Avoid similar tool names/descriptions that cause confusion

### 4. Guide the Thinking Process

- Use thinking blocks for planning
- Implement interleaved thinking between tool calls
- Have the model reflect on result quality
- Don't just enable thinking - guide how to use it effectively

### 5. Expect Unintended Side Effects

- Agents operate autonomously in loops
- Small prompt changes can have large impacts
- Example: "Keep searching for the perfect source" might cause infinite loops
- Always include escape conditions

### 6. Help Manage Context Windows

Strategies for 200k token limits:

- **Compaction**: Summarize at ~190k tokens
- **External memory**: Write to files
- **Sub-agents**: Delegate tasks to manage context
- **Multi-agent systems**: Lead agent with specialized sub-agents

### 7. Let Claude be Claude

- Start with minimal prompting
- Test and identify failure modes
- Add instructions only when needed
- Don't over-constrain with prescriptive examples

## Tool Design Best Practices

Strong tools have:

- **Simple, accurate names**
- **Thorough testing**
- **Detailed descriptions** (what it returns, how to use it)
- **Distinct purposes** (avoid overlapping functionality)
- **Single actions** (prefer separate tools over complex parameters)

## Evaluation Strategies for Agents

### Key Principles

- **Start small**: Large effect sizes need fewer test cases
- **Use realistic tasks**: Real-world scenarios, not arbitrary tests
- **LLM-as-judge**: Powerful with clear rubrics
- **Human evaluation**: Still irreplaceable for finding edge cases

### Evaluation Types

1. **Answer Accuracy**: LLM judges correctness with rubrics
2. **Tool Use Accuracy**: Verify correct tool selection/parameters
3. **Final State Evaluation** (T-bench): Check if agent reaches correct end state

## Practical Approach

1. **Start Simple**: Begin with bare-bones prompts and tools
2. **Test and Observe**: Use tools like Anthropic Console to see agent thinking
3. **Iterate Based on Failures**: Add instructions only when needed
4. **Build Gradually**: Don't assume the model can't do something - test first

## Key Takeaway

Prompting for agents differs from traditional prompting. Rather than prescriptive step-by-step instructions, focus on:

- Providing clear concepts and heuristics
- Designing intuitive tools
- Starting simple and iterating
- Understanding the agent's perspective
- Managing context and side effects

The goal is to enable the model's capabilities while providing just enough guidance to ensure reliable, valuable outcomes.
