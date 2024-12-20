Scores
* Overall score: 6.3
  * AI coding score: 5.6
  * Integration with human workflow: 7


Evaluation criterias

## Metadata
* Finished code: https://github.com/Venturing-Intellect/go-amazon-q
* Model: preconfigured LLM via Amazon Bedrock
* Scores up to 0-10 (10 means the output wows you, so not giving 10 easily)

# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |        8      |          8        |
| making changes in multiple files.              |        7      |          6        |
| making changes to one file                     |        8      |          7       |
| debugging errors                               |        6      |          5       |

From the starting i've asked Amazon Q to create me init_repo script, which initializes MVC Layered Architecture. He did the exact thing i wanted. After i've run this script, which initialized the folder structure for me.
Even though i gave him the folder structure, he wrote everything into single file, so i needed to specify, that he needs to write code in a way he created the folder structure.

Additionally Amazon Q automatically detects your code within IDE and compares with the code in the Amazon Q Chat. The code can be copy-pasted or just diffed.

Even though it can easily manage MVC Layered Architecture code and do everything by himself, we need to mention sometimes, that we have this kind of folder structure.

Even though the Amazon Q can easily manage the existing projects, he's not able to manage the existing projects from scratch. So if we have for example an application, which has dependencies in different folders, it will confuse up the AI and he will start making mistakes.
But if you were writing the code within the same project via Amazon Q, then he can easily help you to change files in multiple directories.

Debugging errors is also easy, you need to give the prompt of errors, Amazon Q will detect and propose the changes, which works in 70% of times. Amazon Q has problems with bug detection for the test cases.

# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| General code quality                        |        7      |
| Dependency management                       |        1      |

AI gave me the frontend with react-scripts, which gives a lot of deprecated vulnerable packages. If we want secure solution, we need to write, that he needs to use Vite.
General code quality is readable and maintainable, but the standards of one-character vars in Go makes the code less readable.
For the frontend there's a lot of duplicated code with states, but more or less it's good.
The error code was blue, but when i mentioned it, Amazon Q fixed it.

Additionally postgres version in docker compose was outdated. Needed to update manually.

# Patterns (Quality)

| Item                                                             | Quality Score |
|------------------------------------------------------------------|---------------|
| hexagonal (aka ports and adapters)                               |               |
| MVC Layered (aka middleware, controller, repository and service) |      8        |

AI can easily understand how MVC Layered architecture works. He proposed me automatically the solution with interfaces (for the tests), constructors and the right behavior of MVC Layered architecture.

# Testing (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| creating thorough test cases |      5       |
| integration tests            |      7       |

The test cases are written good and check the whole function logic. Unfortunately it couldn't write separately test cases and integration tests. The tests are readable and easy to manage, but the fact, that database connection needs to be up to run the tests is a bit bad.
But the tests are covering the whole code.

Additionally there we huge issues writing the test case for the service layer. Needed to separate the test cases with validation and submit feedback.

# Documentation (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| create readme for devs    |       6       |
| create components diagram |       -       |

The documentation to devs was done by the information that the chat had. More or less it's quite good. Except the fact he added frontend launch via docker to readme, even though it's not possible at the moment. Additionally in readme there's missing point, that the migration needs to be done before launching the application.

For component diagram created some ascii art with minimal practical value. It was very detailed.
