Tested Continue.dev.
Quite at the end understood that I wasn't using the context properly and thus has lower scores.

# Metadata
* IntelliJ plugin: 0.0.69
* Model: claude-3-5-sonnet-20240620
* Autocomplete model: codestral-latest (2024-09-29)
* Scores up to 0-10 (10 means the output wows you, so not giving 10 easily)

# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |       7       |        2          |
| making changes in multiple files.              |       7       |        2          |
| making changes to one file                     |       7       |        8          |
| debugging errors                               |       8       |        5          |

Created code was understandable and quite ok from the start. Didn't create all the files at first (for example tests). Some debugging was needed.

No easy way to create new files, needed to create them manually. Has "place code at cursor" button, which is a tiny bit better than copy-paste.

When modifying existing files, it depends where to ask the change. In chat windows needed to track where is file, what changed etc.
Possible to ask inline editing, then change diffs are added to editor, which is quite nice. But this works only for single file changes.

Debugging was quite ok, paste error into chat windows and LLM guides you through.

Has different context options, which have to be activated manually. For example "whole codebase", "certain files", "terminal" etc.

# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| backend (java, spring)                      |      8        |
| frontend (react, typescript)                |      8        |
| dependencies (java, maven; npm, typescript) |      5        |
| docker                                      |      ?        |

Created small classes, which is Java standard. Used Spring conventions.

Frontend needed modifications. Style of frontend was very basic, maybe it's prompt fault.

Dependencies needed special attention. IDEA checks found vulnerabilities in them, so probably not the latest versions were offered. This was definitely the case when it offered Postgres 13 (16 is the latest at the time of writing).

Did create docker compose with postgres inside, but not sure if that's enough to evaluate. Maybe remove this all together?

# Patterns (Quality)

| Item                               | Quality Score |
|------------------------------------|---------------|
| hexagonal (aka ports and adapters) |      10       |

Created ports and adapters as I'd expect.

# Testing (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| creating thorough test cases |      5      |
| integration tests            |      8      |

Did create integration tests from controller to database repository.

Unit tests for e-mail validation were not very thorough. Had only one case for positive and one negative. Did not prompt specially for more use cases however. Creating 

# Documentation (Quality, Ease of Use)

| Item                      | Quality Score | Ease of Use Score |
|---------------------------|---------------|-------------------|
| create readme for devs    |               |                   |
| add comments to code      |               |                   |
| create components diagram |               |                   |

Did not try this yet.