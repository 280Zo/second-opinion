# second-opinion

Three agents that check an AI coding assistant's work.

- **`second-opinion`**: a primary agent for stalled or off-track sessions, high-stakes strategy reviews and critical deliverable checks. It reviews the conversation and files, verifies external claims against current primary sources, and reports findings with evidence. It asks before edits or shell commands; then you switch back.
- **`evaluator`**: a subagent that checks an answer for correctness, evidence, completeness and concision before it's delivered.
- **`metacognitive`**: a subagent that checks the reasoning stays on the question and doesn't go down rabbit holes.

The files are [rulesync](https://github.com/dyoshikawa/rulesync) sources, so one copy installs into OpenCode, Claude Code, Codex CLI and the other tools rulesync supports.

## Install

You need Node.js 22.22 or newer. Clone this repo, then from its root:

```bash
npx rulesync@43.12.0 generate --global --targets opencode,claudecode --features subagents --input-roots .
```

Swap `--targets` for your tools. This adds three agent files to your home folder and changes nothing else: no rules, skills or MCP servers.

If you've installed the `second-opinion` plugin from [Trail of Bits](https://github.com/trailofbits/skills) (a different tool that sends code to Codex or Gemini for review), leave that tool out of `--targets`. Two things with the same name confuse both you and the model.

## Use

- In OpenCode, run `/agents`, pick `second-opinion`, ask "how is this session going?", then switch back to your working agent.
- Ask for the others by name: "have the evaluator check this", "run the metacognitive check on this plan". `second-opinion` calls both itself.

`second-opinion` runs a metacognitive check and requires an explicit evaluator PASS before delivering its report. Missing or denied delegation produces a blocker notice, not a report falsely labeled validated. Both reviews are read-only. Some harnesses can't delegate from custom agents, so the strict review needs a compatible harness and all three agents installed.

Official docs, specifications and project repositories come before forums or posts. Secondary evidence is labeled; model memory alone can't verify an external factual claim.

Tool-only settings stay under `opencode:` and `claudecode:` sections, so each tool gets only its own.

## For agents: install and verify

1. Ask the user which assistants they use and turn the answer into rulesync `--targets` names.
2. If the targets include `claudecode`, run `claude plugin list`; if they include `codexcli`, run `codex plugin list`. If either lists `second-opinion@trailofbits`, drop that target and tell the user why.
3. Generate into a throwaway home first (`HOME=$(mktemp -d) npx rulesync@43.12.0 generate --global ...`), show the user the three files it writes, and ask before the live run.
4. Ask the user to open a new session and check that `second-opinion` is selectable as a primary agent (`/agents` in OpenCode) and that `evaluator` and `metacognitive` are available as subagents.

Remove by deleting the three agent files from each tool's agents folder, with the user's approval.

## Origin

Written by 280Zo. Also used in [instructions-unclear](https://github.com/280Zo/instructions-unclear). [MIT](LICENSE).
