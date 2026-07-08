# reduce-tokens

A [Claude Code](https://claude.com/claude-code) skill that audits the request payload Claude Code sends **every turn** and cuts the parts you don't use — unused tools, MCP connectors, and bundled skills — by editing your `settings.json`. Fewer tokens per request means cheaper turns and less for the model to read past before it reaches your problem.

## Install

Uses [`skills`](https://github.com/vercel-labs/skills) — no clone, no npm publish:

```bash
# global (available in every project)
npx skills add Noisemaker111/reduce-tokens -g

# or into the current project (./.claude/skills)
npx skills add Noisemaker111/reduce-tokens
```

Restart Claude Code, then run it:

```
/reduce-tokens
```

## What it does

A five-step sweep:

1. **Measure** the current payload (`/context`, or the bundled `proxy.mjs` for a per-tool byte ranking).
2. **Scan usage** — tallies the tools, MCP servers, and skills you actually invoke across your session transcripts, so it cuts what's genuinely unused rather than guessing.
3. **Decide** — cross-references usage against a removable catalog, protects a load-bearing keep-list (shells, file ops, `Agent`, worktree/task tools), and confirms before removing anything with functional impact.
4. **Apply** — writes `permissions.deny` bare-name rules and feature flags (`enableWorkflows`, `disableClaudeAiConnectors`, `disableBundledSkills`, `skillOverrides`) into `settings.json`, merging with what's already there.
5. **Verify** — reports the before/after and how to reverse any single cut.

Everything it removes from the *payload* stays reachable on demand — dropped skills remain typable as slash commands.

## Repository layout

```
skills/
  reduce-tokens/
    SKILL.md      the skill definition (the 5-step method)
    reference.md  removable catalog, keep-list, settings mechanics
    proxy.mjs     zero-dependency proxy for exact per-tool byte measurement
```

The `skills/<name>/SKILL.md` layout is what the `skills` CLI discovers automatically.

## Measure it yourself

`proxy.mjs` sits between Claude Code and the Anthropic API, forwards every request untouched, and writes each one to `./logs/` as readable Markdown led by a ranked table of what's eating your context:

```bash
node skills/reduce-tokens/proxy.mjs
# in another shell:
ANTHROPIC_BASE_URL=http://localhost:8787 claude
```

## License

MIT
