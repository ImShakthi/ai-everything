# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

**ai-everything** is a skills repository for AI-assisted development workflows. It contains structured guidance documents (`SKILL.md` files) that define how Claude Code should behave when invoked for specific tasks.

## Project Structure

Skills live under `skills/<skill-name>/SKILL.md`. Each skill directory may include supporting reference documents alongside the main `SKILL.md`.

Current skills:
- `skills/tdd/` — Test-driven development methodology with supporting docs on testing patterns, interface design, mocking, and module design philosophy
- `skills/grill-me/` — Interactive design review that stress-tests plans through one-at-a-time questioning

## Adding or Modifying Skills

- The `SKILL.md` file in each skill directory is the entry point — it defines the skill's behavior and purpose
- Supporting documents (e.g., `tests.md`, `interface-design.md`) are reference material linked from `SKILL.md`
- Empty placeholder files (`mocking.md`, `refactoring.md`) exist in `skills/tdd/` awaiting content

## TDD Skill Architecture

The TDD skill encodes a specific methodology:
- **Tracer bullet approach**: one test → minimal implementation → repeat (not all tests first, then all code)
- **Behavior-over-implementation**: tests verify observable behavior through public interfaces, not internal details
- Tests that require mocking internal dependencies or testing private methods are considered bad tests
- The workflow has four phases: Planning → Tracer Bullet → Incremental Loop → Refactor

The `interface-design.md` and `deep-modules.md` docs provide the theoretical foundation (drawn from "A Philosophy of Software Design") for why the TDD approach is structured this way.

## No Build System

This repository has no build, lint, or test commands — it is pure documentation. There are no dependencies to install.
