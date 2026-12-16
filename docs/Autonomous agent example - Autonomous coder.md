Main example: the agent works as a GitHub user on a specific project. Developers create an issue and assign the agent to it as the assignee.

The agent does the full cycle:
- collecting data about the problem
- making an implementation plan
- development
- writing tests
- review
- creating a PR

The final code review and merge stay with a human.

![Autonomous agent example: Autonomous coder](../files/Autonomous%20agent%20example%20-%20Autonomous%20coder.png)

Diagram: [Excalidraw (online)](https://app.excalidraw.com/s/4fuBV9gHb6h/4wl9dVCx0gF) · [.excalidraw file](../files/Autonomous%20agent%20example%20-%20Autonomous%20coder.excalidraw)

## Examples of such agents in Open Source
- **GroeneAI** (ClickHouse) — an autonomous contributor that works 24/7 as a separate GitHub user: [github.com/groeneai](https://github.com/groeneai), [its PRs in ClickHouse](https://github.com/ClickHouse/ClickHouse/pulls?q=is%3Apr+author%3AgroeneAI), [article in the ClickHouse blog](https://clickhouse.com/blog/meet-groeneai-our-autonomous-contributor-to-clickhouse)
- **NERV** — the open-source runtime GroeneAI is built on (a wrapper over Claude Code and Codex): [github.com/ClickHouse/nerve](https://github.com/ClickHouse/nerve)
- **ClickGap** (ClickHouse) — an autonomous QA agent that checks every merged PR and creates issues/PRs: [github.com/clickgapai](https://github.com/clickgapai), [article](https://clickhouse.com/blog/clickgap-autonomous-qa-for-clickhouse)

## Getting a task

As a rule, a new user is created with the rights of an external contributor. This lets you check the agent's work more carefully, like any "external" input into the project.

A Scheduler is set up. At a set interval it checks tasks and comments that are assigned to the agent or where the agent was tagged.

## Collecting data about the problem

The agent must be able to collect the context of the task.
It should have access to:
- [Architecture Decision Record ( ADR )](Architecture%20Decision%20Record%20(%20ADR%20).md)
- [Request for Comments ( RFC )](Request%20for%20Comments%20(%20RFC%20).md)
- Specifications
- Logs
- Database reads
- Documentation
- Agent memory

The better the data collection is organized and the better the agent knows the system, the better the plan the agent can make.

## Making an implementation plan

For big tasks, it is worth adding a "Human in the loop" at the planning stage.

For small ones, you can use the 2-agent pattern:
a subagent that proposes the plan, and the main agent that validates and rejects it.
[Pattern for verifying work Reviewer and Validator](Pattern%20for%20verifying%20work%20Reviewer%20and%20Validator.md)

Why 2 agents are needed:
- The agent tries to solve not only the current problem, but also related ones that it finds while collecting context. So to approve the plan without a human looking at it, you need a validator.

Limits worth setting:
- all found problems are split by priority P0-P3. Only P0-P1 are important, the rest go as follow-ups into new tasks
- a budget limit in $
- an iteration limit

About the limits: it is important to decide how a human finds out about it. The stop status must be written into the task together with the logs, and this is a big part of Evals for agent processes.

## Development

Writing code, followed by review.
For a better result, the agent gets the project's coding rules and component libraries. ( Description of the process coming soon )

## Code review
As of 2026, there are a few main approaches:
- [Pattern for verifying work Reviewer and Validator](Pattern%20for%20verifying%20work%20Reviewer%20and%20Validator.md)
- [Pattern of parallel evaluation by different agents](Pattern%20of%20parallel%20evaluation%20by%20different%20agents.md) - The parallel agents are reviewers for security and for product writing.
