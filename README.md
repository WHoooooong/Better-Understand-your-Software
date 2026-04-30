# software-understanding

Help an agent understand unfamiliar desktop or web software faster before attempting refactors, recreations, or automation.

## What it does

- asks for the right screenshots, recordings, and context before diving into a product
- builds a structured map of navigation, objects, workflows, actions, and risks
- helps agents observe software in a safer, more deliberate way
- reduces the "can control the app but does not understand the app" problem
- prepares a cleaner foundation for later rebuilding, refactoring, or automation work

## Why it matters

Modern agents can operate local software, but raw control is not the same as real understanding.
Without a map of the product surface, agents click randomly, miss key concepts, and make weak changes.
This skill forces the agent to learn the product before acting inside it.

## When to use it

- exploring a client desktop app, internal system, or web product for the first time
- helping an agent understand a local application before rebuilding it
- preparing for UI refactors, clone work, automation, or workflow redesign
- diagnosing why an agent keeps getting lost inside a software product

## What to provide

- screenshots or screen recordings of the software
- the platform and operating system
- the main user roles
- the core workflows that matter most
- any docs, menus, labels, or onboarding notes you already have
- which tasks are safe to observe and which actions are risky

## What you get

- a product surface map
- a navigation and information architecture summary
- a likely object model and terminology dictionary
- core workflow maps
- a risk and permission map
- a clearer observation plan for the next pass
- a readiness view for refactor, recreation, or automation work

## Flow

```mermaid
flowchart TD
    A[Collect screenshots context and task goals] --> B[Map surfaces and navigation]
    B --> C[Infer objects workflows and actions]
    C --> D[Mark unknowns risks and safe observation paths]
    D --> E[Validate with the user or low-risk exploration]
    E --> F[Return software map and next-step plan]
```
