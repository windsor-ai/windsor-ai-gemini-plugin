# Changelog

The versions follow [Semantic Versioning](https://semver.org/).

## 1.0.1 - 2026-12-22

- Every skill that makes changes ends with a "Before every change" section: show the account or item and the exact change, and run it only after the user approves it.
- File uploads no longer fall back to a command that the user runs on their computer. When the upload widget does not open, the skills give the user the browser link from the upload result.
- 35 skills: the coding-workflow skill `windsor-business-data` is no longer included, because it writes local files.

## 1.0.0 - 2026-12-18

- First version for Gemini Agent, built from version 1.5.1 of the Windsor.ai plugin for Claude Code.
- 36 skills, each with the `windsor-` prefix.
- MCP server: `https://mcp.windsor.ai`.
