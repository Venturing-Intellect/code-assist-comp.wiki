# Evaluation
Used Replit early access AI Agent (2024 Nov 17)

Replit is a different animal from the rest -  bold and self-sufficient. Powerful features:
* Improve Prompt - a single button for polishing your spec/requirements. Worked wonderfully.
* Feature Suggestions - after the inital prompt replit suggested four highly relevant additional features (see screenshot). We declined to keep our evaluation fair and comparable with the other assistants.
* Observability - it was generally easy to follow the agent's work - we could see on screen what is being worked on, the steps taken, code created, screenshots taken and commands executed. Interactive and visual overview.
* GIT commits are automatic and at relevant milestones. Very useful - see screenshot.
* Couldn't connect the REPL to our external Github. Later, when I started new REPL from "github import", then github connection worked nicely. A small glitch.
* Deployement automation - ambitious and welcome. Unfortunately it ran into execution issues and we were forced to stop due to replit agent usage time limits. See screenshots.

# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |      9        |        8          |
| making changes in multiple files.              |      x        |        x          |
| making changes to one file                     |      x        |        x          |
| debugging errors                               |      9        |        9          |

Remark: didn't get to testing adding functionality into existing project.

The initial prompt took the Agent 25 minutes to complete. It did ask two times our help, but didn't need it in the end. We just answered "how can I help?" and it proceeded on it's own. In the end, working application was ready, it had debugged all the situations.

It iterated quite a lot about start script, gradle and jvm installation. In the end, produced a working solution.

25 minutes might sound a lot, but given there's rarely user input needed, then by "user time", it's actually little.


# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| General code quality                        |       10      |
| Dependency management                       |        6      |

The quality of code and the layout was spot on. It added even helpful log statements. The log messages were added when debugging it's own code, but the result is really nice.

The task was to use Java 21. It installed and used Java 17.
Spring boot version was set to 3.2.0. Current latest is 3.3.5.

# Patterns (Quality)

| Item                               | Quality Score |
|------------------------------------|---------------|
| hexagonal (aka ports and adapters) |      10       |

Goal was to produce hexagonal architecture and it did it. No shortcuts.

# Testing (Quality, Ease of Use)

| Item                         | Quality Score |
|------------------------------|---------------|
| creating thorough test cases |      8        |
| integration tests            |      x        |

It didn't produce integration tests with the initial run.

Some unit tests were created in initial run, but not very thorough. When asked separately, spent 5 minutes crafting very nice unit tests for various e-mail combinations. No other prompts needed. The initial unit test coverage is still quite low, definitely not practising Test-Drived-Development approach :)


# Documentation (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| create readme for devs    |               |
| create components diagram |               |

Didn't get to this.