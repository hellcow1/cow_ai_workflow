# Codex Tool Mapping

## Purpose

Map shared workflow ports to Codex runtime capabilities.

## Mapping

- `issue_reader`
  - preferred: Atlassian Rovo MCP
  - fallback: Jira REST or user-provided issue content
- `issue_comment_writer`
  - preferred: Atlassian Rovo MCP
- `issue_transitioner`
  - preferred: Atlassian Rovo MCP
- `source_reader`
  - local shell reads and `rg`
- `diff_reader`
  - `git diff` and local reads
- `branch_manager`
  - `git branch` and `git checkout`
- `commit_writer`
  - `git commit`
- `merge_executor`
  - `git merge`
- `remote_pusher`
  - `git push`
- `runtime_notifier`
  - Codex commentary and final responses
- `slack_notifier`
  - Slack DM or Slack channel message
  - send only when the user-attention notification policy says the workflow reached a user-check boundary
  - current default channel: `#ai-codex` (`C0AP088707M`)

## Rule

This file maps capabilities only. It does not define business decisions.
