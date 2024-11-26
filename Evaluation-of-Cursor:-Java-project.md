Tested [https://www.cursor.com/](https://www.cursor.com/).

* Overall score: 7.45* (or 8.45)
  * AI coding score: 6.9
  * Integrating with human workflow: 8* (or 10)

TLDR: The best AI editor so far. Is well integrated into IDE with convenience functionalities. Can use different language models, with Claude 3.5 as default. Very powerful context capabilities. There's definitely room for improvement in the future, but this one outshines other AI coding assistants.
* Downside for me personally is that it's based on VSCode IDE, which I'm not familiar with. For VS Code developers the integration is spot on and would get maximum points.

## Metadata
Code: https://github.com/Venturing-Intellect/java-cursor
Cursor version: Version: 0.42.3 (VSCode Version: 1.93.1)
Cursor account: freshly created free account.
LLM: Claude 3.5

# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |      7        |        8          |
| making changes in multiple files.              |      7        |        8          |
| making changes to one file                     |      7        |        8          |
| debugging errors                               |      8        |        9          |

Cursor has specific style for modifications, first lists the file that will be changed and then 2nd time lists the changes. When we got used to this, then it was ok to use. But first times clicked on the current file content window.

Handled changes to multiple files nicely.

Powerful context capabilities. From whole codebase to searching the web! Searching the web is not common for other AI tools for some reason.

Compilation errors has convenient "fix with AI" button, which sends correct prompt to the chat window.
We struggled with getting UI to run. The "tsconfig.json" file was missing, but no-one found it. Finally Cursor did provide a debug checklist, which contained checking this file.

E-mail regex tests were very nice. Created parameterized tests which were mostly right. One correct e-mail was in the invalid e-mail list, but that was fixed quickly.


# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| General code quality                        |      7        |
| Dependency management                       |      7        |

Code worked, the e-mail regex was pretty good.

Web context works very well with dependency versions, so the developer doesn't need to search web separately.


# Patterns (Quality)

| Item                               | Quality Score |
|------------------------------------|---------------|
| hexagonal (aka ports and adapters) |       6       |

Some weird behaviour: it created hexagonal architecture, but used the same data class for all input and outputs and core logic. Also, for some reason put Controller into "infrastructure" package.

# Testing (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| creating thorough test cases |      8      |
| integration tests            |      6      |

Integration tests did not clean the state. Also, re-used the main database for integration tests.

# Documentation (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| create readme for devs    |       6       |
| create components diagram |       5       |

Created quite ok readme. Forgot that docker-compose is available, but had instructions for both frontend and backend.

For component diagram created "mermaid" graph that outlined all layers from UI to database. Struggled creating markdown file with this, because ``` was used and that broke the chat window itself.