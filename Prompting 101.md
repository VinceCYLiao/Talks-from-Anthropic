# Prompting 101: Best Practices for Claude

*Notes from Anthropic Applied AI Team presentation by Hannah Moran and Christian Ryan*

## What is Prompt Engineering?

**Definition:** The practice of systematically improving prompts for LLM applications through testing, evaluation, analysis, and optimization.

**Core principle:** Writing clear instructions, providing necessary context, and arranging information strategically to get optimal results from language models.

**Key Skills Involved:**

- Programming in natural language
- Clear, unambiguous, precise writing
- Conceptual engineering
- Creating evaluations with a scientific mindset
- Product thinking - defining ideal model behavior
- Testing and iteration
- Understanding LLMs and their capabilities
- Aggregating and analyzing failure modes
- Making LLMs scale across diverse inputs

## The Iterative Nature of Prompt Engineering

Prompt engineering is an **empirical science** - always test your prompts and iterate often! The process involves:

1. **Engineer preliminary prompt**
2. **Test prompt against cases**
3. **Refine prompt** based on results
4. **Repeat** until desired performance is achieved

## Recommended Prompt Structure

For API-based tasks (rather than conversational interactions), use this structured approach:

### 1. Task Context (1-2 sentences)

- Establish role and high-level task description
- Set the stage for what Claude should accomplish

### 2. Tone Context

- Define desired behavior (factual, confident, etc.)
- Specify when Claude should decline to answer (e.g., when not confident)

### 3. Background Data, Documents, and Images

- Provide static information that won't change between queries
- Include form structures, document formats, etc.
- **Tip:** Great candidate for prompt caching since this stays constant

### 4. Detailed Task Instructions & Rules

- Step-by-step guidance for approaching the task
- **Order matters!** Sequence instructions logically (e.g., analyze form first, then sketch)

### 5. Examples (Optional but Powerful)

- Few-shot examples showing desired input/output patterns
- Especially useful for edge cases and complex scenarios
- Can include visual examples (base64 encoded images)

### 6. Conversation History (If Applicable)

- Include relevant context from previous interactions
- Enriches Claude's understanding for ongoing tasks

### 7. Immediate Task Description/Request

- The specific current request
- Clear statement of what needs to be done now

### 8. Thinking Step-by-Step

- Encourage deliberate reasoning process
- Can request Claude to "think before answering"

### 9. Output Formatting

- Specify desired response structure
- Use XML tags for structured outputs
- Essential for applications that need to parse responses

### 10. Prefilled Response (Optional)

- Start Claude's response with specific text/formatting
- Useful for ensuring consistent output structure (e.g., JSON, XML)
- Gives greater control over response format

## Organization Best Practices

### Use XML Tags for Structure

- **Why:** Disorganized prompts are hard for Claude to comprehend
- XML tags work like section headers - they help Claude understand prompt structure
- Claude is fine-tuned on XML and processes it efficiently
- Clear boundaries make content more token-efficient

**Example:**

```xml
<location>
{{LOCATION}}
</location>

<user_preferences>
{{USER_PREFERENCES}}
</user_preferences>
```

### Provide Examples Strategically

- Examples act as concrete templates for desired outputs
- Crucial for tasks requiring consistent formatting, specific jargon, or industry standards
- More efficient to show 1-2 examples than describe all nuances in text
- **Minimum recommendation:** 3-5 examples for best results
- Focus on: Relevance, Diversity, Quantity (at least 3-5)

## Preventing Hallucinations

Key strategies to minimize incorrect or fabricated responses:

1. **Have Claude say "I don't know" when uncertain**
2. **Tell Claude to answer only if very confident**
3. **Have Claude think before answering**
4. **Ask Claude to find relevant quotes from documents, then answer using those quotes**

## Advanced Techniques

### Prefilling Responses

- Write text in the "Assistant" field to start Claude's response
- Claude continues from where you left off
- Allows you to steer behavior and control output formatting
- Useful for ensuring responses begin with specific structures (JSON, XML tags, etc.)

### Extended Thinking vs. Prompt Engineering

**When to use Extended Thinking:**

- Great first step to give Claude more time to think
- Follow the thinking traces to understand Claude's reasoning process
- Use insights to improve your system prompt

**Limitations of Extended Thinking:**

- Can require "reinventing the wheel" in thinking process (higher token usage)
- Requires temperature = 1, which can be less reproducible
- Often more token-efficient to build reasoning into system prompt directly

## Real-World Example: Car Insurance Claims

The presentation demonstrated building a prompt for analyzing Swedish car accident forms, showing progression from a basic prompt that misidentified a car accident as a skiing accident to a sophisticated system that:

1. **Properly contextualized** the task (Swedish insurance claims adjuster)
2. **Provided detailed form structure** in system prompt
3. **Specified analysis order** (form first, then sketch)
4. **Included confidence requirements** (only make determinations when certain)
5. **Formatted output** for downstream processing

**Key insight:** The order of analysis matters - analyze structured data (forms) before unstructured data (hand-drawn sketches) to provide context for interpretation.

## Key Takeaways

- **Prompt engineering is empirical** - test and iterate constantly
- **Structure matters** - organize information clearly with XML tags
- **Order matters** - sequence instructions logically
- **Examples are powerful** - show don't just tell
- **Prevent hallucinations** - build in confidence checks
- **Use extended thinking strategically** - as a tool for understanding, then build insights into prompts
- **Focus on the end goal** - structure prompts for your specific application needs
