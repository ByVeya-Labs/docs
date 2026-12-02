<!-- byveya-cost-first:v1 -->
## Mandatory cost-first AI engineering

Before selecting a model, launching or retrying a subagent, running a pstack playbook, review or fallback, read [the cost-first model routing policy](docs/engineering/model-routing-policy.md). Prefer deterministic tools, then the cheapest qualified model and lowest adequate effort; preserve all existing engineering and security gates. No premium model, priority/fast variant, or unknown Auto/inherited fallback without the policy's evidence-based, ticket-specific authorisation. Apply the same policy to every delegate. If model selection cannot be verified, stop the affected dispatch and report the blocker. Default to independently verified PRs without auto-merge.

> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

{/* Add product-specific terms and preferred usage */}
{/* Example: Use "workspace" not "project", "member" not "user" */}

## Style preferences

{/* Add any project-specific style rules below */}

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

{/* Define what should and shouldn't be documented */}
{/* Example: Don't document internal admin features */}
