---
layout: post
title: "repo security guard"
subtitle: "Source and notes for repo-security-guard"
gh-repo: avnit/repo-security-guard
gh-badge: [star, fork]
tags: [projects, python]
comments: false
auto-generated: true  # remove this line after editing by hand; the sync script then leaves the post alone
---

`repo-security-guard` is one of my repositories on GitHub.

## What it does

A localhost-only web dashboard built with **Python 3.12 stdlib** (zero extra packages needed) to audit owned GitHub repositories using the **CodeMender MCP Server** from `avnit/Lab07-codemender-deploy-02`, with an optional built-in quick scanner fallback.

## What's inside

The README covers:

- Scan Engines
- 1. CodeMender MCP (default)
- 2. Built-in quick scanner (optional fallback)
- Run
- Security Design
- Tests

## Repository layout

Top-level entries: `.gitignore`, `README.md`, `codemender_client.py`, `scanner.py`, `server.py`, `static/`, `test_codemender_client.py`, `test_scanner.py`.

**Languages:** Python, JavaScript, HTML, CSS

**Source code:** [github.com/avnit/repo-security-guard](https://github.com/avnit/repo-security-guard)
