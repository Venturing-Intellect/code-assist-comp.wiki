Evaluation criterias

* Overall score: 7.5
  * AI coding score: 5.0
  * Integration with human workflow: 10

TLDR: 
Probably the most famous AI coding assistant. It is integrated into IDE seamlessly. It's the strength, but could be a minus too. As it's not so configurable as other tools. There is also no way to select which model is used. Generated code quality reflects this, as better models are not available. It is productivity boost for sure, with logs of room to improve.

# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |      7        |        2          |
| making changes in multiple files.              |      6        |        4          |
| making changes to one file                     |      6        |        4          |
| debugging errors                               |      8        |        5          |

No easy way to create new files. We tried a trick to let LLM generate bash script that creates folders and new files for us. It worked kinda ok. But did not include all the necessary code. Still had to go through individual files and fix them later.

Context management is automatic with Copilot, which is twofold. It doesn't have project wide context. For example, it started creating integration tests with H2, even though we already has docker-compose with postgres waiting (which it created some steps before). Copilot seems to use a few files, which it chooses automagically based on your question. Most of the time it's limited to few files. When working with one-two files, it's enough.

With e-mail regex, Copilot struggled to create correct regex and even correct test cases. We had to manually delete some test cases and finally fix the regex ourselves.

When doing changes via chat window, you always need to copy-paste code to the editor yourself. There is no "diff view". Best to use git, so you could easily track what had changed.

For error debugging, you need to copy-paste error into chat window. In our experience it identified errors well and offered solutions.



# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| General code quality                        |      5        |
| Dependency management                       |      1        |

Created small classes, which is Java standard. Struggled with e-mail regex and it's test cases.

Dependencies needed special attention. Does not offer latest versions. When asked specially, it gave link to the maven repository, so we could check it ourselves.

Failed to generate correct pom.xml, even after multiple prompts to get it fixed. We had to fix it manually.

Key points:
* Connect to live data for latest information.
* Runs into circles with some problems, offering the same broken solution repeatadly.

# Patterns (Quality)

| Item                               | Quality Score |
|------------------------------------|---------------|
| hexagonal (aka ports and adapters) |      8        |

In the ports and adapters, it re-used domain class in the web controller, which is a bit of code smell.

# Testing (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| creating thorough test cases |     7       |
| integration tests            |     8       |

Did create integration tests from controller to database repository.

Unit tests for e-mail validation were not very thorough at first, but created more coverage after asking specifically for that. But some e-mails were in the wrong group (invalid e-mails into ok emails list and vica-versa)

Had also to explicitly ask for parameterized tests.

# Documentation (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| create readme for devs    |      5        |
| create components diagram |      -        |

Created readme.md in markdown format. Had a bit too much information and some false claims. But in general good guidance how to start the project (backend and frontend separately). Forgot about starting docker with database.

For component diagram created some ascii art with minimal practical value. It was very detailed.