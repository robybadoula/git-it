# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

`git-it` is a minimal test/sandbox repository used for experimenting with GitHub workflows. It contains no application source code, build system, dependencies, or test infrastructure.

## Repository State

- **Branch model:** `master` is the main branch; feature work goes on separate branches (e.g. `claude/*`)
- **No build, lint, or test commands** — there is no package manager, compiler, or test runner configured
- **Single content file:** `README.md` describes the repository purpose

## Working in This Repository

Since there is no project code, typical tasks here involve:
- Git workflow experimentation (branching, merging, PRs)
- Adding initial project scaffolding if the intent is to grow this into a real project
- Documentation changes

If you are setting up an actual project here, establish the language/framework first, then configure the appropriate build, lint, and test tooling before writing application code.
