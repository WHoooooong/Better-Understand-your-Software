# Software Understanding Research

This note captures the current patterns behind `software-understanding`.

## Source-backed findings

### 1. Computer-use agents work through evidence loops, not intuition

Anthropic's computer use documentation describes an explicit agent loop:
- the model receives a prompt and tool access
- it requests actions
- the host environment executes those actions
- screenshots and results are returned
- the loop continues until the task is complete

OpenAI's computer-use guidance follows the same idea: the agent acts through a controlled environment and should be treated as operating across a real security boundary.

Practical implication:
- software understanding should be built from observation artifacts and tool results, not from guesswork
- each new assumption should be grounded in screenshots, visible labels, or safe exploratory steps

### 2. Screenshots are not a nice-to-have, they are the agent's perception layer

Anthropic explicitly frames computer use around screenshots plus mouse and keyboard control.
It also recommends including example screenshots and successful tool calls for repeatable UI tasks.

Practical implication:
- ask for screenshots or recordings early when the agent is unfamiliar with the product
- prefer screen evidence over long narrative explanations when mapping surfaces

### 3. Some UI elements require alternate strategies

Anthropic notes that dropdowns, scrollbars, and similar UI elements can be awkward for pointer-driven automation and suggests using keyboard shortcuts when needed.

Practical implication:
- the skill should not assume point-and-click is always the best path
- safe observation may come from keyboard navigation, search, or user-provided captures instead

### 4. Human-in-the-loop control is essential for risky software exploration

OpenAI's computer-use guidance says to keep a human in the loop for purchases, authenticated flows, destructive actions, or anything hard to reverse.
It also recommends isolated environments and explicit allow lists for domains and actions.

Practical implication:
- when software is unfamiliar, the first pass should be mapping and classification, not unrestricted execution
- risky actions should be clearly labeled before they are attempted

### 5. Tooling helps, but stable understanding still needs reusable context

OpenAI's recent Codex materials emphasize skills, preferences, memory, and ongoing automations as ways to help agents work more effectively over time.

Practical implication:
- a good software-understanding skill should produce reusable artifacts:
  - terminology map
  - workflow map
  - risk map
  - observation checklist
- these artifacts let later agents resume from understanding instead of restarting from confusion

## Derived working rules

These are reasoned inferences from the sources above:

- start with observation mode, not action mode
- gather a minimum viable software map before attempting deep tasks
- treat user screenshots as first-class evidence
- separate confirmed facts from inferred structure
- never hide uncertainty when the product model is still partial

## Default evidence order

1. screenshots
2. screen recordings
3. menus, labels, or docs
4. safe direct exploration
5. user corrections

## Sources

- Anthropic computer use tool docs  
  https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool
- OpenAI computer use guide  
  https://developers.openai.com/api/docs/guides/tools-computer-use
- OpenAI Codex for (almost) everything  
  https://openai.com/index/codex-for-almost-everything/
- OpenAI Introducing the Codex app  
  https://openai.com/index/introducing-the-codex-app/
