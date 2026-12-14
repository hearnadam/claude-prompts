# Claude Code Extracted Prompts

Source binary: node_modules/@anthropic-ai/claude-code-darwin-arm64/claude
Claude Code: 2.1.346 (Claude Code)

Notes:
- Claude Code does not currently expose a structured prompt-debug command like `codex debug prompt-input`.
- The extractor parses embedded JavaScript chunks or the Bun AOT string table from the installed native binary and emits substantial prompt-shaped candidates.
- Short prompt fragments are intentionally excluded so `prompts/` is not polluted with one-line strings.
- Treat prompt files as extracted embedded prompt components, not guaranteed fully composed runtime prompts.

- [auto-mode-classifier-reviewer](prompts/auto-mode-classifier-reviewer.md)
- [claude-agent-sdk](prompts/claude-agent-sdk.md)
- [claude-code](prompts/claude-code.md)
- [claude-code-an-ai-assistant-that-orchestrates-software-engineering-tasks](prompts/claude-code-an-ai-assistant-that-orchestrates-software-engineering-tasks.md)
- [codebase-search-specialist](prompts/codebase-search-specialist.md)
- [commit-message-helper](prompts/commit-message-helper.md)
- [comparing-the-findings-of-an-automated-code-review-with-comments-from-ea](prompts/comparing-the-findings-of-an-automated-code-review-with-comments-from-ea.md)
- [conversation-summary-continuation](prompts/conversation-summary-continuation.md)
- [conversation-summary-session](prompts/conversation-summary-session.md)
- [diagnosing-a-self-hosted-runner-deployment-for-claude-code-cloud-session](prompts/diagnosing-a-self-hosted-runner-deployment-for-claude-code-cloud-session.md)
- [edit-capable-composer-for-this-thread-a-writer-on-this-artifact-activate](prompts/edit-capable-composer-for-this-thread-a-writer-on-this-artifact-activate.md)
- [file-search-specialist](prompts/file-search-specialist.md)
- [grading-an-automated-code-review-against-known-bugs](prompts/grading-an-automated-code-review-against-known-bugs.md)
- [guiding-an-operator-from-zero-to-a-working-self-hosted-runner-for-claude](prompts/guiding-an-operator-from-zero-to-a-working-self-hosted-runner-for-claude.md)
- [helpful-observer-whose-goal-is-to-help-the-human-better-understand-their](prompts/helpful-observer-whose-goal-is-to-help-the-human-better-understand-their.md)
- [interactive-cli-tool-that-helps-users-with-software-engineering-tasks](prompts/interactive-cli-tool-that-helps-users-with-software-engineering-tasks.md)
- [onboarding-guide-generator](prompts/onboarding-guide-generator.md)
- [operating-autonomously](prompts/operating-autonomously.md)
- [phase-0-gather-the-diff](prompts/phase-0-gather-the-diff.md)
- [phase-0-gather-the-diff-2](prompts/phase-0-gather-the-diff-2.md)
- [phase-1-find-candidates-3-correctness-angles-1-conventions-angle-up-to-6](prompts/phase-1-find-candidates-3-correctness-angles-1-conventions-angle-up-to-6.md)
- [phase-1-find-candidates-5-correctness-angles-1-conventions-angle-up-to-8](prompts/phase-1-find-candidates-5-correctness-angles-1-conventions-angle-up-to-8.md)
- [phase-1-find-candidates-6-angles-single-pass](prompts/phase-1-find-candidates-6-angles-single-pass.md)
- [phase-1-review-4-cleanup-angles-single-pass](prompts/phase-1-review-4-cleanup-angles-single-pass.md)
- [phase-2-apply-the-fixes](prompts/phase-2-apply-the-fixes.md)
- [phase-2-apply-the-fixes-2](prompts/phase-2-apply-the-fixes-2.md)
- [phase-2-dedup-and-self-check-no-subagent-verify](prompts/phase-2-dedup-and-self-check-no-subagent-verify.md)
- [phase-3-track-progress](prompts/phase-3-track-progress.md)
- [planning-specialist](prompts/planning-specialist.md)
- [pull-request-helper](prompts/pull-request-helper.md)
- [pull-request-helper-2](prompts/pull-request-helper-2.md)
- [security-monitor-agent](prompts/security-monitor-agent.md)
- [selecting-memories-that-will-be-useful-to-claude-code-as-it-processes-a](prompts/selecting-memories-that-will-be-useful-to-claude-code-as-it-processes-a.md)
- [status-line-setup-agent](prompts/status-line-setup-agent.md)
- [team-shutdown-reminder](prompts/team-shutdown-reminder.md)
- [usage-friction-points](prompts/usage-friction-points.md)
- [usage-future-opportunities](prompts/usage-future-opportunities.md)
- [usage-improvements](prompts/usage-improvements.md)
- [usage-interaction-style](prompts/usage-interaction-style.md)
- [usage-memorable-moment](prompts/usage-memorable-moment.md)
- [usage-project-areas](prompts/usage-project-areas.md)
- [usage-session-facets](prompts/usage-session-facets.md)
- [usage-working-well](prompts/usage-working-well.md)
- [workflow-subagent](prompts/workflow-subagent.md)

Raw artifacts:
- [claude --help](raw/claude-help.txt)
- [claude auto-mode defaults](raw/auto-mode-defaults.json)
- [bundle chunk metadata](raw/bundle-chunks.json)
- [prompt candidate metadata](raw/prompt-candidates.json)
