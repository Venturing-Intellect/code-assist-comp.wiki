Tested [Continue.dev](https://www.continue.dev/)

TLDR version:
Code generated is decent. Inline editing is a nice feature. Has also project wide context, but it's gimmicky. Developer has to provide context for chat - it's not automatically selecting it.

Scores
* Overall score: 6.7
  * AI coding score: 5.5
  * Integration with human workflow: 8

Improvements that I would like to see:
* Adding new files automatically
* Making multiple file changes also with a diff.
* Automatic context selection based on my question.
* Connect to live data for latest information.

## Metadata
* Finished code: https://github.com/Venturing-Intellect/java-continue-dev-2
* IntelliJ plugin: 0.0.69
* Model: claude-3-5-sonnet-20240620
* Autocomplete model: codestral-latest (2024-09-29)
* Scores up to 0-10 (10 means the output wows you, so not giving 10 easily)

# Longer version

Goal what to implement this: https://github.com/Venturing-Intellect/code-assist-comp/wiki/Software-project-for-comparison is two steps, first Rest API, then Frontend.

# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |       7       |        2          |
| making changes in multiple files.              |       7       |        2          |
| making changes to one file                     |       7       |        7          |
| debugging errors                               |       8       |        5          |

Created code was understandable and quite ok from the start. Didn't create all the files at first (for example tests). Some debugging was needed.

No easy way to create new files, needed to create them manually. Has "place code at cursor" button, which is a tiny bit better than copy-paste.

When modifying existing files, it depends where to ask the change. In chat windows needed to track where is file, what changed etc.
Possible to ask inline editing, then change diffs are added to editor, which is quite nice. But this works only for single file changes.

Debugging was quite ok, paste error into chat windows and LLM guides you through.

Has different context options, which have to be activated manually. For example "whole codebase", "certain files", "terminal" etc. This needs to be set every time.

Functions had would make life a lot easier: 
* Adding new files automatically
* Making multiple file changes also with a diff.
* Automatic context selection based on my question.

# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| General code quality                        |      7        |
| Dependency management                       |      3        |

Created small classes, which is Java standard. Used Spring conventions. Ok, understandable code.

Dependencies needed special attention. Does not offer latest versions. When asked specially, then says it doesn't have fresh data.
In summary offers dependencies with vulnerabilities. 

What is missing:
* Connect to live data for latest information.

# Patterns (Quality)

| Item                               | Quality Score |
|------------------------------------|---------------|
| hexagonal (aka ports and adapters) |      10       |

Created ports and adapters as I'd expect.

# Testing (Quality, Ease of Use)

| Item                         | Quality Score |
|------------------------------|---------------|
| creating thorough test cases |       8       |
| integration tests            |       8       |

Did create integration tests from controller to database repository.

Unit tests for e-mail validation were not very thorough at first, but created nice coverage after asking specifically for that. Had also to explicitly ask for parameterized tests.

# Documentation (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| create readme for devs    |      2        |
| create components diagram |      -        |

While creating readme couldn't create markdown file. So the structuring was off.
From content perspective was very long, had too many details.

