# Week 25 — FRIDAY gives back

## Chosen project
python-dotenv (theskumar/python-dotenv), used by FRIDAY for .env loading.

## Contributing guide
https://github.com/theskumar/python-dotenv/blob/main/CONTRIBUTING.md

## Issue
https://github.com/theskumar/python-dotenv/issues/617

## Problem
The docs do not clearly state whether shell-style `source` / `.` is supported; users are unsure how to combine multiple .env files.

## Intended fix
Add a short documentation clarification: shell-style `source` is not supported; use `dotenv_values()` to combine multiple files, as already shown in the README.

## Done line
A maintainer can check that the docs explicitly answer the `source` question and point to the supported multi-file pattern.

- **Status:** Upstream PR #779 is now open and linked in UPSTREAM.md
