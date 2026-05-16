# Terraform Plan Parser

A fast, minimal CLI that turns Terraform plan output into clear, actionable summaries.

Terraform plans are powerful—but at scale, they become noisy and hard to reason about.  
This tool cuts through that noise and shows you what actually matters.

---

## Why This Exists

Raw Terraform output answers:
> “What *could* happen?”

This tool answers:
> “What *should I care about right now?”*

It focuses on:
- Resource changes (create, update, delete)
- Signal over noise (filters out irrelevant reads)
- Fast scanning for humans
- Clean signals for CI pipelines

---

## What You Get

- Simple summaries of infrastructure changes
- Filtering to isolate meaningful changes
- Machine-readable output for automation
- Exit codes for enforcing policies in CI

---

## Example

```bash
terraform plan -json | terraform_plan_parser