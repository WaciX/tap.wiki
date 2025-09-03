# What is it

An internal productivity tool to automatically generate and execute ephemeral testing scenarios based on GitHub PR change, assisted by AI.

# Goals

Improve Dev’s teams productivity:
- by eliminating the need to write testing notes , scenarios from scratch
- by eliminating almost all manual testing during the development and testing phases

## Non-goals

- Not replacing any existing tooling and E2E automation.
- Not replacing dev’s responsibility to review and correct the test scenarios / QA notes.

## Future goals

Improve QA’s teams productivity
- by providing consistency between known test scenarios in QA and Dev’s testing notes.
- by eliminating most of the manual testing during the testing phases

## Other considerations

- Test scenarios knowledge base - once generated testing notes could be persisted and reused later and mapped to existing test scenarios in QA platform. (like a web portal accessible to everyone in product, that the tool could use too)
- Virtual environment setup - Setting up the environment and data to test something often takes a lot of time, especially for Developers time (since in practise QAs mostly use ready to use environments). The tool could help out with some basics, like populating with mock data necessary to perform a task or downloading the browser extension, cli or desktop build from PR and installing it before starting testing.

# Problem statements

That this project solves partially or completely:
- Developers have to do the same amount of testing, as QA’s later do, but often multiple times because of the new change in PR.
- QA’s have to manually figure our and map which existing test scenarios applies to the written dev's test notes, which can be run automatically with regression testing and which have to be executed manually.
- Developers often do not test everything and since test notes writing is usually done at the very last step in development process (just before handling to QA's) and it’s easy to miss a test scenario.
- It’s easy to miss a test scenario or platform to test on when writing test notes by hand. This is especially true for test scenarios for backwards compatibility (like you need a certain state first, like logged in)

# Usage

Download latest https://github.com/mzieniukbw/tap/releases 

A CLI tool (tap) that leverages Anthropic Claude AI to:
- Generate the test scenarios, based on knowledge base from Github PR, linked Jira issue, linked Confluence pages and knowledge base from the product (like help documentation)
  - `tap test-pr --generate-only <url-link-to-PR-number>`
  - Creates output directory with all context and test scenario
  - Skip the `--generate-only` arg to execute the test scenarios without human in the loop.
  - (Optional) Human assisted review and correction of the generated tests scenarios with Claude Cli.
    - Opens Claude CLI where tests scenarios can can be refined by prompting: `./<output-dir>/claude-refine.sh`
- Execute the test scenarios on the current desktop OS. This takes over your computer to execute them.
  - `tap execute-scenarios --file ./test-pr-{PR-number}-{commit-sha}/generated-scenarios.json`

## Setup
1. Require Claude CLI, without requiring the Claude API key, since most dev’s don’t have the latter.
2. Require GitHub API key to access PR details
3. Require Atlassian API key to access Jira and Confluence
4. (Optional, Recommended) Provide your application setup and/or assertion instructions.
5. (Optional) Provide Anthropic API key, required for `exeucte-scenarios` command.
6. (Optional, Recommended) Provide Onyx AI api key to gather more accurate knowledge base on the product.
7. (Optional) Installs open-interprete, required for `exeucte-scenarios` command.

# How it works

## `tap test-pr --generate-only`
Generate accurate test scenarios for a PR:
1. Pulls relevant context from GitHub PR
2. Pulls relevant context from Jira ticket, linked in GitHub PR
3. Pulls relevant context from Confluence documentations, linked in Jira ticket
4. (Optional) Pulls relevant context from Onyx AI to gather product knowledge base
5. Generate test scenarios using all the gathered knowledge with Claude Anthropic AI
6. Writes the test scenarios and context into files(s) in the output directory (Defaults to `test-pr-{PR-number}-{commit-sha}`)
7. (Optional) Claude CLI human assisted review through a shell script `clause-refine.sh` found in output directory

## `tap execute-scenarios`
Execute test scenarios on the computer - takes over screen, keyboard, mouse
1. Executes the test scenarios one by one (from the `generated-scenarios.json` found in output directory)
2. Uses open-interpreter cli with Claude AI help, to takes over screen, keyboard, mouse, screenshot, to be able to execute a test scenario
3. Writes a prompt and result into output directory for each test execution (see `interpreter-prompts` and `interpreter-results` found in output directory)
4. Writes a summary of all test executions in QA report (see `qa-report.md` file found in output directory)