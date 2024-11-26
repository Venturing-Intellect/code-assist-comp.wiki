# Evaluation

To calculate total score, sum the two high level scores and take their average.
1. Integration with human workflow
2. AI coding score

## Integration with human workflow.
This evaluates the ease of integrating the given AI tool to human developer typical workflow. By typical we mean using developer machine with the tools developer is used to. As every developer is different, then this is quite subjective score. So higher scores are for more flexible integrations.

## AI coding score:
* 4 code editing score (Sub scores are averaged: quality and ease of use)
* 2 Technology
* 1 Pattern
* 2 Testing
* 2 Documentation 

Sum all scores and divide by number of scores (11).

# Code Editing (Quality, Ease of Use)

| Item                                           | Quality Score | Ease of Use Score |
|------------------------------------------------|---------------|-------------------|
| adding code into new files                     |               |                   |
| making changes in multiple files.              |               |                   |
| making changes to one file                     |               |                   |
| debugging errors                               |               |                   |


# Technology (Quality)

| Item                                        | Quality Score |
|---------------------------------------------|---------------|
| General code quality                        |               |
| Dependency management                       |               |

# Patterns (Quality)

| Item                               | Quality Score |
|------------------------------------|---------------|
| hexagonal (aka ports and adapters) |               |

# Testing (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| creating thorough test cases |             |
| integration tests            |             |

# Documentation (Quality, Ease of Use)

| Item                      | Quality Score |
|---------------------------|---------------|
| create readme for devs    |               |
| create components diagram |               |