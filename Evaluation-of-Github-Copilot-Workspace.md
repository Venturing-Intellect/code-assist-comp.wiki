# Evaluation

* Total score: 6.3
  * Integration with human workflow: 6'
  * AI coding score: 6.5

' Integration with workflow depends very much if you want your issues to be in Github and you using VSCode. If not, then this tool is not for you. If yes, then does add value in it's own niche.

Code: https://github.com/Venturing-Intellect/java-github-workspaces-preview-2


# General comments

* It's not directly comparable to previously evaluated solutions as it's a web-based software project management tool. But it generates code and can work with your project, so it is an AI coder.
* It's NOT a chat bot inside your IDE - you would still use your favourite chatbot in addition to Workspaces.

## Workflow
* Development workflow starts from github issue. It's like any other issue tracking system, where issue is written in human language. From there you can click "Open in Workspace" button.
  * Phase 1. The tool generates generic overview what needs to be done. It checks what the project already has built in regards do the task and then outlines what needs to be added. E.g. when asking for better documentation, it understands what documentation already exists. User can easily chat in this phase and tweak that plan.
* Phase 2. User can initiate generating a plan. That plan includes files that will be created, modified or deleted. For each file, subtasks are created (user can modify these directly or via chat). At this stage no code is written, just overview of which files will be modified.
* Phase 3. User can initiate generating code according to plan. You can see file changes in the UI and regenerate them if needed.
* Phase 3.5 I call this part of phase 3 as it's related to code, but it's not as the original phase. User can open the project in the IDE.  Either web-based Github Codespace or desktop VS Code are supported. Both set up syncing between the IDE and the webpage. So making changes will be visible in both environments. Theoretically you could go through the "brainstorm-plan-implement code" cycle with project being open in IDE, but in practise that seems too complicated. In my flow, I finished the task with my normal VS Code copilot.
  * Github codespace is a web-based IDE that was a bit clunky, but worked in general. Each session started from blank IDE (installing Java, RedHat Consent, etc).
  * VS Code syncing worked pretty well. There was some rough edges, like branch and Pull Request management wasn't very well synced with rest of the Github and I ended up with multiple branched and pull requests as each part of the flow asked me if I wanted to create some. Something to keep in mind when using this flow. In the end, not a big deal.

## Part of big picture
This tool ties together the bigger lifecycle of developing software. Where IDE chatbot is like a pair programmer during coding, then Workspaces is like pair something during thinking and planning phase. Starting from empty project it doesn't shine very well. Other AI coders can bootstrap the project too. But making changed to bigger codebases feels very natural with the planning tool. You get the first draft of the code too from Workspaces and then delve into details inside the IDE.

## Dependency from Github
This tool is tightly coupled into Github. Starting a workspace starts from Github issue. So for using it well, you should move your issue management into Github.
Syncing code works only with VSCode right now. Another tight coupling.
This provides better experience for sure. If it suits your organisation, is up to you to decide.

## Missing features
* Having common prompt for the whole project would be helpful, so the coding guidelines are always followed, even by the AI.
* Proper dependency management - it's missing from all LLM's currently. Seems quite easy feature.


# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |      7        |        9          |
| making changes in multiple files.              |      9        |        9          |
| making changes to one file                     |      9        |        9          |
| debugging errors                               |      -        |        -          |

The code generated was on par with Github Copilot. Having the extra phases to plan the work was actually quite helpful. Specially when modifying existing project. 

For debugging the Workspaces doesn't bring anything on the table. It's more of a planning tool. I relied on Copilot to help me weird errors I faced. More about that in the next sections.


# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| General code quality                        |      8        |
| Dependency management                       |      4        |

Code quality was ok. I didn't need to make a lot of modification, only some. LLM's make mistakes and using Workspaces it's even more important to spot the glaring issues at the planning phase. For example the CORS configuration was generated into completely wrong package at first. I found out later in the IDE and debugged it with Copilot.

Dependency management is as bad as any other LLM. Providing old versions or versions not matching with each other. The fact that you cannot boot the application in planning phase means you won't spot these errors early on. I spent a lot of time debugging why react didn't start - in the end needed to update dependencies.

I really think AI coders should handle dependencies with some expert system and use that from LLM.

# Patterns (Quality)

| Item                               | Quality Score |
|------------------------------------|---------------|
| hexagonal (aka ports and adapters) |      6        |

By default the plan was quite poor. I revised the plan a lot to get the layers in place. Proper functionality into ports and core business logic into inner layer. I thought LLM would be better at this stage. I think a good prompt would solve this, which I'd add every time to the Issue.
That would be good feature - to have your project custom prompt (like with any other LLM). Laying out coding guidelines that all other developers follow would save a lot of explaining these to LLM manually.

# Testing (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| creating thorough test cases |     5       |
| integration tests            |     5       |

Workspaces didn't give too much in testing front. Only thing was to see that test files are created as expected. But later tweaking the tests to actually work goes to the Copilot area again.


# Documentation (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| create readme for devs    |       9       |
| create components diagram |       9       |

Adding documentation together with each issue was very easy. It's the only task that I completed without opening up project in the IDE.
When creating component diagram, it was good to discuss options with LLM at planning phase. It's always the question which tool to use for generating diagrams. LLM offered multiple choices. I picked mermaid as it's the one LLM's can generate ok graphs from.
