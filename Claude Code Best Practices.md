# Claude Code Best Practices

**Speaker: Cal Rueb, Member of Technical Staff at Anthropic**

## Introduction & Background

Cal Rueb joined Anthropic about a year and a half ago to help start the Applied AI team, whose mission is to help customers and partners build great products on top of Claude. His role involves extensive prompting work to get the best outputs from Claude models.

As someone who loves coding and frequently starts new projects, Cal discovered Claude Code on a Friday night and spent the entire weekend building a note-taking app. This experience fundamentally changed how he approaches software engineering - he was amazed watching Claude Code build a powerful application before his eyes, getting much further than he would have on his own.

His weekend usage shot him to the top of Anthropic's internal Claude Code leaderboard, which led to him joining the core Claude Code team where he now works on prompting, system prompts, tool descriptions, and evaluation methods.

## What is Claude Code?

Cal describes Claude Code as "that co-worker who does everything on the terminal" - someone who never touches the GUI and is a command-line wizard. It's like having a mentor who can solve problems through bash commands and terminal expertise available at all times.

## How Claude Code Works

### Core Architecture

Claude Code follows Anthropic's principle of "doing the simple thing that works." It's designed as a **pure agent** consisting of:

- **Instructions**: System prompts and guidelines
- **Powerful tools**: File creation/editing, terminal access, and MCP integrations
- **Agent loop**: The model runs until it decides the task is complete

### Codebase Understanding

Unlike traditional approaches that might index and embed entire codebases for RAG retrieval, Claude Code uses **agentic search**. It explores codebases the same way a new team member would - through familiar search tools like:

- `glob`
- `grep`
- `find`

This allows Claude to iteratively search, analyze results, and conduct further searches based on what it discovers.

### Additional Features

- **Lightweight UI**: Shows Claude's work process in real-time
- **Permission system**: Balances automation with human control
- **Security focus**: Direct connection to Anthropic APIs or cloud providers (AWS, GCP)

## Use Cases

### 1. Discovery & Onboarding

- Exploring new codebases when switching teams or companies
- Understanding code patterns and project structure
- Analyzing git history to understand code evolution
- Acting as a thought partner for feature planning

### 2. Development

- **Zero-to-one projects**: Building applications from scratch in empty directories
- **Existing codebase work**: The primary focus, working within established projects
- **Testing**: Easy addition of unit tests (Anthropic's codebase has high test coverage thanks to Claude Code)
- **Documentation**: Automatic generation of commit messages and PR descriptions

### 3. Deployment & Operations

- **Headless automation**: Using Claude Code SDK programmatically
- **CI/CD integration**: Incorporating coding agents into GitHub workflows
- **Terminal expertise**: Handling complex CLI tools, Git operations, Docker, BigQuery

### 4. Maintenance & Migration

- **Large-scale refactoring**: Making codebase migrations more manageable
- **Legacy system updates**: Java version upgrades, PHP to React migrations
- **Debugging**: Faster error resolution and troubleshooting

## Best Practices

### Environment Setup & Configuration

#### 1. Use claude.md Files

- **Purpose**: Share state across sessions and team members since Claude Code has no memory

- Placement options

  :

  - Project directory (shared with team)
  - Home directory (personal preferences)
  - Subdirectories (discovered during agentic search)

- Contents

  :

  - Test running instructions
  - Project layout overview
  - Module descriptions
  - Style guides
  - Custom tool information

#### 2. Permission Management

- **Read actions**: Automatically allowed (searching, reading files)
- **Write actions**: Require permission (file changes, bash commands)
- **Autoaccept mode**: Press Shift+Tab to let Claude work without interruption
- **Command whitelisting**: Pre-approve common commands like `npm run test`

#### 3. Integration Setup

- **CLI tools**: Install well-documented tools (e.g., GitHub's `gh` CLI)
- **MCP servers**: For additional functionality
- **Recommendation**: Prefer CLI tools over MCP servers for well-established, documented tools

#### 4. Context Management

- **Context window**: 200,000 tokens that can fill up during long sessions

- Options when full

  :

  - `/clear`: Start fresh (keeps claude.md)
  - `/compact`: Summarizes session for continuation

### Effective Workflows

#### 1. Planning and TODOs

- Ask Claude to analyze and create plans before starting work
- Review and verify Claude's TODO lists
- Intervene early if the plan seems off-track

#### 2. Smart Vibe Coding

- **Test-driven development**: Make small changes, run tests, ensure they pass
- **Regular commits**: Enable easy rollback if things go wrong
- **Code quality checks**: Always run TypeScript and linting
- **Incremental approach**: Small changes rather than large rewrites

#### 3. Visual Guidance

- **Screenshots**: Use for debugging and design guidance
- **Mockups**: Claude can build interfaces from image references
- **Multimodal capabilities**: Leverage Claude's image understanding

### Advanced Techniques

#### 1. Multi-Claude & Parallelization

- Run multiple Claude Code instances simultaneously
- Use in separate tmux sessions or tabs
- Coordinate work across different aspects of projects
- Share context through markdown files

#### 2. Strategic Use of Escape

- **Single press**: Stop Claude and provide guidance
- **Double press**: Jump back in conversation history
- **Timing**: Learn when to intervene vs. let Claude figure things out

#### 3. Tool Expansion & MCP

- Add MCP servers when bash and built-in tools aren't sufficient
- Extend Claude's capabilities for specialized workflows

#### 4. Headless Automation

- Use Claude Code SDK programmatically
- Integrate into CI/CD pipelines
- Explore creative automation opportunities

## New Features (As of the Talk)

### Model Selection

- `/model` command to check current model
- `/config` to switch between models (Sonnet, Opus)
- Choose the model that works best for your use case

### Enhanced Thinking

- Claude 4 can now think between tool calls
- Use "think hard" to trigger deeper reasoning
- Visible thinking process in lighter gray text

### IDE Integrations

- VS Code and JetBrains integrations
- Context awareness of current files
- Seamless workflow integration

## Key Takeaways

1. **Stay updated**: Check the Claude Code GitHub repository weekly for new features and changelog
2. **Start simple**: Use basic features first, then gradually adopt advanced techniques
3. **Leverage terminal expertise**: Claude excels at CLI tools and command-line workflows
4. **Use claude.md files**: Essential for maintaining context and team knowledge
5. **Smart permission management**: Configure appropriately for your workflow
6. **Think iteratively**: Use planning and TODO verification before diving into implementation
7. **Multiple instances**: Don't limit yourself to one Claude Code session
8. **Escape strategically**: Learn when to intervene in Claude's work process

Claude Code represents a shift toward having an expert terminal user as a constant coding companion, capable of handling everything from exploration and planning to implementation and deployment across the entire software development lifecycle.