# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## Project Overview

This is an AI/Agentic application project. It may use the Claude API, Anthropic SDK, or agent workflows.

## Tech Stack

- **AI/LLM**: Claude API (`claude-sonnet-4-6` or `claude-opus-4-6` as default models)
- **SDK**: `anthropic` Python SDK or `@anthropic-ai/sdk` (Node.js)

## Development Guidelines

### Models
- Default to `claude-sonnet-4-6` for most tasks (balance of speed and capability)
- Use `claude-opus-4-6` for complex reasoning tasks
- Use `claude-haiku-4-5-20251001` for fast, lightweight tasks

### Code Style
- Keep agent logic modular and reusable
- Handle API errors gracefully with proper retry logic
- Never hardcode API keys — use environment variables (`ANTHROPIC_API_KEY`)

### Environment Variables
- `ANTHROPIC_API_KEY` — required for Claude API access

### Running the Project
- Document any setup or run commands here as the project grows

## Claude Code Behavior

- Prefer editing existing files over creating new ones
- Avoid over-engineering — keep solutions simple and focused
- Do not auto-commit unless explicitly asked
