# Codex CLI Integration Planning

This document outlines research findings and a plan for enhancing Codex CLI support in the compound-engineering-plugin.

## Executive Summary

**Current State**: The repository already has a working Claude-to-Codex converter (`src/converters/claude-to-codex.ts`) that transforms Claude Code plugins into Codex-compatible format. The implementation covers basic conversion of agents, commands, skills, and MCP servers.

**Opportunity**: While functional, there are several areas where Codex CLI support can be enhanced to provide a better developer experience and leverage more Codex features.

---

## Research Findings

### What is Codex CLI?

[Codex CLI](https://github.com/openai/codex) is OpenAI's official command-line coding agent that runs locally in your terminal. Key characteristics:

- **Open Source**: Built in Rust for performance, available on GitHub
- **Local Execution**: Runs on macOS, Windows, and Linux
- **Sandboxed**: OS-level sandboxing (macOS Seatbelt, Linux Landlock) with three safety modes
- **MCP Support**: Connects to Model Context Protocol servers
- **ChatGPT Integration**: Included with Plus, Pro, Team, Edu, and Enterprise plans
- **Multimodal**: Supports passing images/screenshots alongside prompts

### Codex CLI Configuration System

| Location | Purpose |
|----------|---------|
| `~/.codex/config.toml` | Global configuration (model, sandbox, MCP servers) |
| `~/.codex/AGENTS.md` | Global instructions (applied to all sessions) |
| `~/.codex/prompts/` | Custom prompt templates |
| `~/.codex/skills/` | Global skills (SKILL.md format) |
| `~/.codex/sessions/` | Session history and transcripts |
| `<project>/AGENTS.md` | Project-level instructions (override global) |
| `<project>/AGENTS.override.md` | Priority override for project instructions |

### Codex AGENTS.md Discovery Order

1. **Global scope**: `~/.codex/AGENTS.override.md` OR `~/.codex/AGENTS.md` (first non-empty)
2. **Project scope**: Walk from project root to current directory, checking each for:
   - `AGENTS.override.md`
   - `AGENTS.md`
   - Fallback filenames from `project_doc_fallback_filenames` config

### Codex Skills Format

Skills use `SKILL.md` files (exactly this name) with frontmatter:

```markdown
---
name: skill-name
description: Brief description of the skill
---

# Skill Title

Detailed instructions...
```

Skills are auto-discovered at startup. Codex injects only metadata (name, description, path) into context—the body stays on disk until invoked.

### Codex Custom Prompts

Stored in `~/.codex/prompts/` as `.md` files with optional frontmatter:

```markdown
---
description: What this prompt does
argument-hint: [optional user input hint]
---

Prompt body with instructions...
```

### Codex Configuration Profiles

Define profiles in `config.toml` for different use cases:

```toml
[profiles.deep-review]
model = "gpt-5-codex"
sandbox = "read-only"

[profiles.fast]
model = "gpt-4.1-mini"
sandbox = "workspace-write"
```

Use with: `codex --profile deep-review`

---

## Current Implementation Analysis

### What's Already Implemented (`src/converters/claude-to-codex.ts`)

| Feature | Status | Notes |
|---------|--------|-------|
| Agent → Skill conversion | ✅ Complete | Converts Claude agents to SKILL.md format |
| Command → Prompt conversion | ✅ Complete | Creates prompt files referencing skills |
| Command → Skill conversion | ✅ Complete | Backs prompts with skill instructions |
| Existing skills passthrough | ✅ Complete | Copies skill directories directly |
| MCP server config | ✅ Complete | Generates config.toml with MCP servers |
| AGENTS.md tool mapping | ✅ Complete | Adds Claude→Codex tool compatibility block |
| Name normalization | ✅ Complete | Handles special characters, uniqueness |
| Description sanitization | ✅ Complete | Truncates to 1024 chars, single line |

### Current Output Structure

```
~/.codex/
├── config.toml              # MCP servers
├── AGENTS.md                # Tool mapping block
├── prompts/
│   ├── workflows-plan.md
│   └── review.md
└── skills/
    ├── existing-skill/      # Copied from Claude plugin
    │   └── SKILL.md
    ├── workflows-plan/      # Generated from command
    │   └── SKILL.md
    └── kieran-rails-reviewer/  # Generated from agent
        └── SKILL.md
```

### What's Missing or Could Be Improved

1. **No profile generation** - Could generate profiles for different use cases
2. **Basic AGENTS.md** - Only has tool mapping, no project conventions
3. **No slash command equivalent** - Codex doesn't have `/slash` commands like Claude
4. **No validation** - No tests that verify output works with actual Codex CLI
5. **Documentation** - No user guide for using plugin with Codex
6. **Feature flags** - Not configuring Codex feature flags
7. **Skill dependencies** - Not handling skill-to-skill references
8. **Environment variables** - Not forwarding env var requirements

---

## Recommended Enhancements

### Priority 1: Enhanced AGENTS.md Generation

**Goal**: Generate a comprehensive AGENTS.md that captures the plugin's philosophy and conventions.

**Implementation**:

```typescript
// src/utils/codex-agents.ts enhancements

export function generateComprehensiveAgentsFile(plugin: ClaudePlugin): string {
  const sections = [
    generatePhilosophySection(),           // Compounding engineering principles
    generateToolMappingSection(),          // Existing tool mapping
    generateSkillDiscoverySection(plugin), // How to discover/invoke skills
    generatePromptGuideSection(plugin),    // How to use custom prompts
    generateConventionsSection(plugin),    // Code style, PR conventions
  ]
  return sections.join('\n\n')
}
```

**Example Output**:

```markdown
# Compound Engineering Plugin for Codex

## Philosophy
Each unit of engineering work should make subsequent units easier—not harder.

## Available Skills
- **kieran-rails-reviewer** - Review Rails code with strict quality standards
- **workflows-plan** - Transform feature descriptions into implementation plans
[...generated from plugin...]

## Tool Mapping (Claude Compatibility)
[...existing tool mapping block...]

## Conventions
- Always create atomic commits
- Include test coverage for new features
- Follow the Plan → Delegate → Assess → Codify cycle
```

### Priority 2: Profile Generation

**Goal**: Generate Codex profiles that match Claude plugin workflows.

**Implementation**:

```typescript
// src/targets/codex.ts enhancement

function generateProfiles(plugin: ClaudePlugin): string {
  return `
# Profiles for ${plugin.manifest.name}

[profiles.review]
model = "gpt-5-codex"
sandbox = "read-only"
ask_for_approval = "on-failure"

[profiles.implement]
model = "gpt-5-codex"
sandbox = "workspace-write"
ask_for_approval = "on-failure"

[profiles.auto]
model = "gpt-5-codex"
sandbox = "workspace-write"
ask_for_approval = "on-request"
`
}
```

### Priority 3: Skill Reference Documentation

**Goal**: Add a skill index that helps Codex discover and explain available skills.

**Implementation**: Generate a `~/.codex/skills/INDEX.md` file:

```markdown
# Compound Engineering Skills Index

## Code Review
| Skill | Description |
|-------|-------------|
| kieran-rails-reviewer | Review Rails code with strict quality standards |
| security-reviewer | Security-focused code review |

## Workflow
| Skill | Description |
|-------|-------------|
| workflows-plan | Transform feature descriptions into plans |
| workflows-work | Execute tasks from a plan |

## Research
| Skill | Description |
|-------|-------------|
| best-practices-researcher | Research best practices for a topic |
```

### Priority 4: Validation Test Suite

**Goal**: Add tests that verify generated output matches Codex expectations.

**Implementation**:

```typescript
// tests/codex-validation.test.ts

describe("Codex output validation", () => {
  test("generated skills have valid SKILL.md format", async () => {
    const bundle = convertClaudeToCodex(testPlugin, defaultOptions)

    for (const skill of bundle.generatedSkills) {
      const parsed = parseFrontmatter(skill.content)
      expect(parsed.data.name).toBeDefined()
      expect(parsed.data.description).toBeDefined()
      expect(parsed.data.description.length).toBeLessThanOrEqual(1024)
      expect(parsed.body.trim().length).toBeGreaterThan(0)
    }
  })

  test("config.toml is valid TOML", async () => {
    const bundle = convertClaudeToCodex(testPlugin, defaultOptions)
    const config = renderCodexConfig(bundle.mcpServers)

    // Parse with TOML library to validate syntax
    expect(() => TOML.parse(config)).not.toThrow()
  })

  test("AGENTS.md blocks don't exceed max size", async () => {
    const agentsContent = generateComprehensiveAgentsFile(testPlugin)
    const bytes = new TextEncoder().encode(agentsContent).length

    // Codex default: 32KB max, configurable via project_doc_max_bytes
    expect(bytes).toBeLessThan(32 * 1024)
  })
})
```

### Priority 5: Feature Flag Configuration

**Goal**: Enable useful Codex features by default.

**Implementation**: Extend config.toml generation:

```toml
# Generated by compound-plugin

[features]
web_search_request = true
shell_snapshot = true

[mcp_servers.context7]
url = "https://mcp.context7.com/mcp"
```

### Priority 6: Environment Variable Documentation

**Goal**: Document required environment variables for skills.

**Implementation**: Generate `~/.codex/skills/REQUIREMENTS.md`:

```markdown
# Skill Requirements

## gemini-imagegen
- `GEMINI_API_KEY` - Required for Google Gemini image generation
- Python packages: `google-genai`, `pillow`

## rclone
- `rclone` CLI must be installed and configured
- Run `rclone config` to set up remotes
```

### Priority 7: User Documentation

**Goal**: Create a guide for using the plugin with Codex CLI.

**Location**: `docs/pages/codex-integration.html`

**Content**:
1. Prerequisites (Codex CLI installed, ChatGPT subscription)
2. Installation command
3. How skills map from Claude agents
4. How prompts map from Claude commands
5. Using profiles for different workflows
6. Customizing AGENTS.md
7. Troubleshooting common issues

---

## Implementation Plan

### Phase 1: Core Enhancements (Recommended First)

| Task | Files to Modify | Effort |
|------|-----------------|--------|
| Enhanced AGENTS.md generation | `src/utils/codex-agents.ts` | Medium |
| Profile generation in config.toml | `src/targets/codex.ts` | Low |
| Feature flags in config.toml | `src/targets/codex.ts` | Low |
| Add validation tests | `tests/codex-validation.test.ts` | Medium |

### Phase 2: Documentation & Discovery

| Task | Files to Create/Modify | Effort |
|------|------------------------|--------|
| Skills INDEX.md generation | `src/targets/codex.ts` | Low |
| REQUIREMENTS.md generation | `src/targets/codex.ts` | Low |
| User documentation page | `docs/pages/codex-integration.html` | Medium |
| Update README with Codex section | `plugins/compound-engineering/README.md` | Low |

### Phase 3: Advanced Features

| Task | Files to Modify | Effort |
|------|-----------------|--------|
| Skill dependency handling | `src/converters/claude-to-codex.ts` | High |
| Project-level AGENTS.md support | `src/commands/install.ts` | Medium |
| Interactive install wizard | `src/commands/install.ts` | High |

---

## Migration Considerations

### Claude Code vs Codex CLI Differences

| Feature | Claude Code | Codex CLI |
|---------|-------------|-----------|
| Slash commands | `/command` syntax | Custom prompts in `~/.codex/prompts/` |
| Agents | `claude agent <name>` | Skills invoked via `$skill-name` |
| Model selection | Per-command/agent | Per-profile or global |
| Sandboxing | Permission profiles | Seatbelt/Landlock + modes |
| MCP servers | plugin.json | config.toml |
| Project instructions | CLAUDE.md | AGENTS.md |

### Tool Mapping Reference (Current Implementation)

| Claude Tool | Codex Equivalent |
|-------------|------------------|
| Read | shell reads (cat/sed) or rg |
| Write | shell redirection or apply_patch |
| Edit/MultiEdit | apply_patch |
| Bash | shell_command |
| Grep | rg (fallback: grep) |
| Glob | rg --files or find |
| LS | ls via shell_command |
| WebFetch/WebSearch | curl or Context7 MCP |
| Task/Subagent | Sequential execution + multi_tool_use.parallel |
| TodoWrite/TodoRead | File-based todos with file-todos skill |
| Skill | Open SKILL.md and follow instructions |

---

## Open Questions

1. **Codex Custom Slash Commands**: Research whether Codex plans to add `/slash` command support similar to Claude Code.

2. **MCP Server Authentication**: How to handle MCP servers that require authentication (headers, tokens)?

3. **Skill Invocation Syntax**: Verify the exact syntax for invoking skills (`$skill-name` vs other patterns).

4. **Profile Inheritance**: Can profiles inherit from each other?

5. **Session Persistence**: Should we generate any session-related configuration?

---

## Success Metrics

1. **Installation Success Rate**: Users can run `compound-plugin install compound-engineering --to codex` without errors
2. **Skill Discovery**: All converted skills appear in `codex skill list`
3. **Prompt Usability**: Custom prompts work as expected
4. **MCP Integration**: Context7 and other MCP servers connect successfully
5. **Documentation Clarity**: Users can follow docs without support requests

---

## References

- [Codex CLI Documentation](https://developers.openai.com/codex/cli/)
- [Codex CLI GitHub](https://github.com/openai/codex)
- [AGENTS.md Guide](https://developers.openai.com/codex/guides/agents-md)
- [Codex Configuration Reference](https://developers.openai.com/codex/config-reference/)
- [Codex CLI Features](https://developers.openai.com/codex/cli/features/)

---

*Generated: 2026-01-22*
