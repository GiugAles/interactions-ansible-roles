# CLAUDE.MD

This file provides guidance to Claude Code (claude.ai/code) when working with code, in general.

## Using Version Control Software

I mostly use git as version control software and not only for writing software, but also for creating documents, e.g., with Latex, and presentations, e.g., with slide.dev. When writing commit messages:

- apply https://www.conventionalcommits.org/en/v1.0.0/
  - when a git history is already available and uses conventional commits, stick to my interpretation when it comes, e.g., to scoping
- in commit messages, the _why_ is more important than the _what_
- commit messages should be brief

### Code quality is a continual task

When writing code, run code quality tools frequently as the code is written (after each module or
meaningful chunk), and include it explicitly in the verification section of any plan.

**Why:** Deferring lint to a single pass at the end produces a large pile of accumulated findings
that get rubber-stamped rather than genuinely fixed; a clean baseline from the first unit every new
finding is real signal.

**How to apply:** Treat a non-clean code quality tool run as a failing step and fix it before
moving on, rather than continuing and batching the cleanup. State this in plan verification
sections for all coding tasks. List the actual command (e.g. `uv run ruff src/<pkg>` in case of
Python).

## Software Engineering

### Use visualization to plan and document code

When you are in planning a software project, use diagrams from text-base descriptions to visualize
the plan. Prefer mermaid, but if an unsupported UML diagram type facilitates clarity us PlantUML
instead.

**Why:** UML diagrams are an established practice to reduce ambiguity of software project
visualizations.

## Writing Python Code

- Use `uv` to manage all python projects. Older projects might require `uv venv` followed by `uv pip install -r requirements.txt`.
- Use `ty` and `ruff` for code quality checks
  - Add both as a dev dependency with config in `pyproject.toml` from the start.
