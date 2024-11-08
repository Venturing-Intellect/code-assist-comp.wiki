> ⚠️ For Tabnine the prompts are limited ⚠️ 

Evaluation criterias

## Metadata
* Finished code: https://github.com/Venturing-Intellect/go-tabnine
* Model: GPT-4o / Claude 3.5 Sonnet
* Scores up to 0-10 (10 means the output wows you, so not giving 10 easily)

# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |        7      |          8        |
| making changes in multiple files.              |        7      |          6        |
| making changes to one file                     |        8      |          8        |
| debugging errors                               |        10     |          8        |

From the starting i've asked Tabnine to create me an RESTFUL API via MVC Layered Pattern.
The AI was able to create me the exact pattern. Even though there were some mistakes with private and public functions, whenever i've gave him errors he was able to self-fix those mistakes. No human interaction was needed.
Additionally when i've added that tests should cover the functionality and write also integration tests, the AI was able to determine that SQL Lite needs to be used for integration tests. Both tests were automatically covered for each package.

One quite good feature that Tabnine has, that there's an "apply" button which automatically creates files in a necessary directories. Additionally it has autocompletion for prompting, which makes fastens the prompting.

# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| General code quality                        |        7      |
| Dependency management                       |        1      |

Code quality itself is good and readable. Idiomatic code approach is followed.

Unfortunately AI is outdated and has last data of October 2023 when Go v1.23 didn't exist.

# Patterns (Quality)

| Item                                                             | Quality Score |
|------------------------------------------------------------------|---------------|
| hexagonal (aka ports and adapters)                               |               |
| MVC Layered (aka middleware, controller, repository and service) |     5         |

AI can easily understand how MVC architecture works, but he couldn't understand the MVC Layered pattern. He proposed me automatically the solution with interfaces (for the tests), constructors and the right behavior of MVC pattern. Due to he used MVC pattern instead of MVC Layered he couldn't recognize the repository layer and used model for that. It's correct for MVC, but not for MVC Layered.

# Testing (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| creating thorough test cases |      8       |
| integration tests            |      8       |

The tests were automatically created with little issues which he was able to fix by himself.

# Documentation (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| create readme for devs    |       -       |
| create components diagram |       -       |

Tabnine has limited amount of prompts for all models and unfortunately we weren't able to finish up the competition.
But overall the Tabnine is easier to use than Amazon Q, it self-fixes his code without any issues, but if when you're using free version, the amount of prompts are limited.
