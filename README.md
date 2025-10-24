# Claude Code Custom Agents Collection

A collection of custom agents for Claude Code to enhance development workflows.

## Available Agents

### Development & Architecture

- **fullstack-design-architect** - Creates detailed design documents for implementing new features or modifying existing functionality in fullstack applications
- **research-first-developer** - Always researches before implementation, never guesses
- **serena-code-navigator** - Semantic code search, understanding, and editing using Serena MCP

### Code Quality & Review

- **fact-check-reviewer** - Reviews code by fact-checking against current web sources
- **smart-searcher** - Intelligent web search strategy for development questions

### Pull Requests & Changes

- **pr-creator** - Creates GitHub Pull Requests for feature branches following 'feature_<issue_number>' naming convention
- **change-explainer-jp** - Explains code changes, git diffs, or modifications to a Japanese-speaking audience

### Testing

- **regression-test-creator** - Creates comprehensive regression tests
- **regression-test-runner** - Runs regression tests and reports results
- **picking-report-tester** - Specialized tester for picking report functionality

## Installation

### Option 1: Clone to .claude/agents directory

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/claude-code-agents.git

# Copy agents to your project's .claude directory
mkdir -p .claude/agents
cp claude-code-agents/agents/* .claude/agents/
```

### Option 2: Download specific agents

Download individual agent files from the `agents/` directory and place them in your project's `.claude/agents/` directory.

### Option 3: Symbolic link (for shared usage across projects)

```bash
# Clone the repository to a central location
git clone https://github.com/YOUR_USERNAME/claude-code-agents.git ~/claude-code-agents

# Create symbolic link in your project
ln -s ~/claude-code-agents/agents .claude/agents
```

## Usage

Once installed, these agents will be automatically available in Claude Code. They can be invoked through the Task tool when appropriate for the current task.

Example:
- When you need to create a PR, Claude Code will use the `pr-creator` agent
- When you need detailed design documentation, the `fullstack-design-architect` agent will be used
- For Japanese change explanations, the `change-explainer-jp` agent will be invoked

## Contributing

Feel free to submit pull requests with improvements or new agent definitions.

## License

MIT License - feel free to use and modify these agents for your projects.
