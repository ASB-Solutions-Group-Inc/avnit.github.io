---
layout: post
title: "mantis red harness"
subtitle: "Source and notes for mantis-red-harness"
gh-repo: avnit/mantis-red-harness
gh-badge: [star, fork]
tags: [projects, python]
comments: false
auto-generated: true  # remove this line after editing by hand; the sync script then leaves the post alone
---

`mantis-red-harness` is one of my repositories on GitHub.

## What it does

An **authorized-testing** red-team harness that wraps the Mantis AI security-review toolkit.

Mantis is an agent-driven toolkit that autonomously finds, reproduces, and patches vulnerabilities in a codebase. This harness is a thin layer on top of it for running the **attacker-perspective discovery pipeline** as a disciplined engagement: it adds authorization, isolation, scope enforcement, auditing, and report normalization, and it delegates the actual discovery work to Mantis.

## What's inside

The README covers:

- Why a wrapper instead of a fork of the pipeline
- The engagement file is the root of trust
- Install
- Use
- Configuration (environment)
- The pipeline (discovery only)
- Safety model, stated plainly
- Layout

## Repository layout

Top-level entries: `.gcloudignore`, `.gitignore`, `Dockerfile`, `LICENSE`, `README.md`, `docker-compose.yml`, `engagement.cloud.yaml`, `engagement.example.yaml`, `prompts/`, `pyproject.toml`, `scripts/`, `src/` and more.

**Languages:** Python, PowerShell, Dockerfile, Shell

**Source code:** [github.com/avnit/mantis-red-harness](https://github.com/avnit/mantis-red-harness)
