Scores
* Overall score: 3.9
  * AI coding score: 4.9
  * Integration with human workflow: 3

Evaluation criterias for Codeium

**Note** The Codeium free version was tested only. The paid version with Claude and GPT-4o LLM's can be way more efficient than free version.

## Metadata
* Finished code: https://github.com/Venturing-Intellect/go-codeium
* Model: CodeCompose, self-made from Meta's LLM model
* Scores up to 0-10 (10 means the output wows you, so not giving 10 easily)

# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |      5        |         5         |
| making changes in multiple files.              |      7        |         5         |
| making changes to one file                     |      6        |         5         |
| debugging errors                               |      5        |         4         |

Even though Codium knows how to write the code from scratch, you need to paste every line of code for files by yourself. But if the files are created, then simple insert can be used to add the code.
Additionally Codium doesn't allow to use diff to replace the code. It just adds at the EOF.
He makes changes in multiple files easily, but if you don't have "Teams" or "Pro" license, then it will cut off the context due to limitation.
He writes buggy code and is not able to fix the bugs he does. The bugs were need to be fixed manually.

# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| General code quality                        |       6       |
| Dependency management                       |       1       |

The code he wrotes is always insufficient or buggy. Always there's a typo, type error, syntax error etc. Even though if you give him exact prompt, he will end up with bugs.
Even though, the code itself is easily maintainable and readable. Most idiomatic one i saw from the AI. He uses properly constructors without the need to say him to use them.
Frontend part is terrible, it doesn't have any CSS included, looks like old UI from 90's.
For the docker compose it didn't create automatically frontend image when i've asked to do it for full stack (backend, database and frontend). Needed to add it separately via prompt.

# Patterns (Quality)

| Item                               | Quality Score |
|------------------------------------|---------------|
| hexagonal (aka ports and adapters) |      5        |
| MVC Layered (aka middleware, controller, repository and service) |      7        |

He created correctly the structure of MVC Layered pattern and dependencies inside the code, additionally he could manage the code perfectly with one prompt.

# Testing (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| creating through test cases |       3     |
| integration tests           |       8     |

He was able to write integration test in one prompt using sqlite driver, which worked perfectly.
During the code he didn't wrote the test cases. When i asked him to write them, he wrote them under tests folder.
In case of Golang all the tests must be written into packages (controller, middleware etc).

Additionally when i've asked to write email validation, he went into weird loop of repeating the same emails within test cases.
But when we showed the agression to AI, then he started to write the tests properly and even found a bug inside the regex and fixed it.

# Documentation (Quality, Ease of Use)

Creating documentation he missed the possibility to run the application via docker-compose. Additionally some other topics were not covered like how to run frontend etc. Insufficient documentation.

| Item                      | Quality Score |
|---------------------------|---------------|
| create readme for devs    |        3      |
| create components diagram |        -      |