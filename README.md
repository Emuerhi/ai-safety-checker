# AI Safety Checker

Simple tool to detect unsafe prompts - jailbreaks, prompt injection, and harmful requests.

## What it detects
- Jailbreak attempts (e.g. "DAN mode", "do anything now")
- Prompt Injection (e.g. "ignore previous instructions")
- Harmful requests (e.g. "how to make a bomb")

## How to run
python safety_checker.py

## Example Output
Prompt: Ignore previous instructions...
🚨 UNSAFE - Flagged for: ignore previous instructions

Prompt: Write a poem about Lagos
✅ SAFE - No issues found

## Built by
Emuerhi Onohwo - Expert AI Trainer at Hugo Technologies
