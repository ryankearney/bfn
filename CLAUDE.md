# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

bfn ("Big Fake Network") is an early-stage project, MIT licensed. The repository currently contains no source code — only the README, LICENSE, and a Python-oriented `.gitignore`.

## Current State

- No build system, dependency manifest, test suite, or CI is configured yet.
- The `.gitignore` is the standard Python template (covers `__pycache__/`, `venv/`, `.pytest_cache/`, packaging artifacts, etc.), indicating the project is intended to be written in Python.

## Guidance for Future Work

- When the first code is added, establish Python project scaffolding (e.g., `pyproject.toml`) rather than ad-hoc scripts, and update this file with the actual build, lint, and test commands once they exist.
- Do not assume tooling (pytest, ruff, etc.) is present until it is declared in a project manifest.
