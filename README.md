# Trace Agent Error

A Codex skill for structured, falsifiable postmortems when an AI agent's behavior diverges from the user's expectation.

## What it does

- Locates the first observable divergence and exact decision node.
- Separates observed evidence, inferred reconstruction, and unknowns.
- Assigns causal weights with removal and sufficiency counterfactuals.
- Proposes minimum prompt, reasoning, and validation interventions.
- Judges reproducibility and classifies the error mechanism.

## Installation

Copy the trace-agent-error directory into your Codex skills directory. Keep the directory name unchanged so it matches the skill name in SKILL.md.

## Privacy

The repository contains only skill instructions and interface metadata. Do not commit real prompts, logs, traces, credentials, personal identifiers, or generated incident reports.
