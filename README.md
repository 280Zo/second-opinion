# second-opinion

Three agents and a rule that act as a circuit breaker for an AI coding assistant.

- **`second-opinion`**: an outside reviewer for stalled, looping or off-track sessions and for frustration or scope drift. It diagnoses what went wrong from your verbatim messages, the evidence and the files, and prescribes the next step. Your working agent calls it and applies the fix; you can also select it yourself. It never edits anything.
- **`evaluator`**: a subagent that checks an answer for correctness, evidence, completeness and concision before it's delivered.
- **`metacognitive`**: a subagent that checks the reasoning stays on the question and doesn't go down rabbit holes.

The files are [rulesync](https://github.com/dyoshikawa/rulesync) sources, so one copy installs into OpenCode, Claude Code, Codex CLI and the other tools rulesync supports.

## Install

You need Node.js 22.22 or newer. Clone this repo, then from its root:

```bash
npx rulesync@43.12.0 generate --global --targets opencode,claudecode
```

Swap `--targets` for your tools. [`rulesync.jsonc`](rulesync.jsonc) limits the run to these agents and sets `"delete": false`, so it adds three agent files to your home folder and changes nothing else: no rules, skills or MCP servers. Always pass `--global`; without it rulesync writes into this repo.

If you've installed the `second-opinion` plugin from [Trail of Bits](https://github.com/trailofbits/skills) (a different tool that sends code to Codex or Gemini for review), leave that tool out of `--targets`. Two things with the same name confuse both you and the model.

### Add the trigger rule

The agents only fire on their own if your assistant is told when to call them. That's [`rules/second-opinion.md`](rules/second-opinion.md): paste everything below its frontmatter into your own instructions file (`~/.config/opencode/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` or your tool's equivalent). This repo's `rulesync.jsonc` deliberately generates only the agents, because rulesync replaces the whole rules file it writes.

The rule tells the working agent to bring in `second-opinion` when the session stalls, loops or drifts or you show frustration with its work, `metacognitive` before an irreversible or approval-gated plan, and `evaluator` before delivering work that ships, merges or deploys. It names each call as it makes it (say "skip" and it stops calling reviewers for the rest of the session), triggers at most once per stall, stops after two evaluator FAILs and reports what's still open, and hands the reviewer your messages verbatim with the real tool output, not its own summary. Where a tool can't start subagents, it runs the same review on itself and labels it a self-check.

## Use

- Let the rule trigger it, or ask: "get a second opinion on this", "have the evaluator check this", "run the metacognitive check on this plan".
- To start a review yourself in OpenCode, run `/agents`, pick `second-opinion`, ask "what's going wrong here?", then switch back to your working agent to apply the fix.

When it can, `second-opinion` runs a metacognitive check and requires an evaluator PASS before reporting. If it can't start them (some tools don't let a subagent start another), it marks its report **ungated** and names the gates the working agent should run. All three reviewers are read-only.

Official docs, specifications and project repositories come before forums or posts. Secondary evidence is labeled; model memory alone can't verify an external factual claim.

Tool-only settings stay under `opencode:` and `claudecode:` sections, so each tool gets only its own.

## For agents: install and verify

1. Ask the user which assistants they use and turn the answer into rulesync `--targets` names.
2. If the targets include `claudecode`, run `claude plugin list`; if they include `codexcli`, run `codex plugin list`. If either lists `second-opinion@trailofbits`, drop that target and tell the user why.
3. Generate into a throwaway home first, overriding every config path so nothing reaches the user's live settings, then show the user the files it writes and ask before the live run:

   ```bash
   preview=$(mktemp -d)
   env HOME="$preview" XDG_CONFIG_HOME="$preview/.config" XDG_DATA_HOME="$preview/.local/share" \
     XDG_STATE_HOME="$preview/.local/state" XDG_CACHE_HOME="$preview/.cache" \
     npx rulesync@43.12.0 generate --global --targets <targets>
   ```
4. Offer to add the trigger rule: show the user the body of `rules/second-opinion.md` and, with their approval, append it to their tool's instructions file without changing anything else in it. Never run rulesync with the `rules` feature from this repo.
5. Ask the user to open a new session and check that `second-opinion`, `evaluator` and `metacognitive` are available as subagents (in OpenCode, `second-opinion` is also selectable with `/agents`).

Remove by deleting the three agent files from each tool's agents folder, with the user's approval, and remove the pasted rule from their instructions file; left behind, it keeps calling agents that are gone.

## Origin

Written by 280Zo. Also used in [instructions-unclear](https://github.com/280Zo/instructions-unclear). [MIT](LICENSE).
