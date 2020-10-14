Everything you need to know to contribute
## Table of Contents
* [Project Boards](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Contributor-Guidelines#project-boards)
* [Issues & Issue Tags](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Contributor-Guidelines#issues--issue-tags)
* [How to work on a feature](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Contributor-Guidelines#how-to-work-on-a-feature)
* [Pull Request Guidelines](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Contributor-Guidelines#pull-request-guidelines)
* [Coding Conventions](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Contributor-Guidelines#coding-conventions)

## [Project Boards](https://github.com/ThetaTauSBU/OT_mascot_robot/projects)
There are project boards for every corresponding milestone. Each project board is populated with issue cards that relates to the milestone. Issues will be created and assigned by Joey. 
### Contributor's Responsibilities
* When you have started a task, drag and drop the issue card from the "To do" column to the "In progress" column.
* When you are creating a PR, link the PR to the relevant project and relevant issue, click on where the red circles are in the image below:

![](https://github.com/ThetaTauSBU/OT_mascot_robot/blob/main/wiki_images/projects_issues.png)

## [Issues & Issue Tags](https://github.com/ThetaTauSBU/OT_mascot_robot/issues)
Issues will provide a high level description of what needs to be accomplished for a given task. The contributor has freedom to implement their solution however they want. Issues can be tagged to provide some smaller details. For instance, an issue tagged with `Python` is obviously an issue that will require knowledge and implementation in python. Certain issues are reserved for certain team members so that difficulty of a task is proportional to one's experience and everyone can contribute to the project.

## How to work on a feature
After you have been assigned a task, create a new branch with the designated tag ID. For instance, you are assigned an issue tagged [DB-123]. Create a new branch by running `$ git checkout -b DB-123` and happy coding! Make sure to keep your local main and in-progress feature branches up to date with the repo's main branch.

## Pull Request Guidelines
When you create a PR, there will be a template already there for you to fill out. Make sure you have these items on your PR, else it will be auto-rejected.

* [Task ID] Verb-ify title (ex. "[DB-123] Implemented DB schema)"
* Description: 1-3 sentences description of the feature
* Test Plan: List out steps that the reviewer can mimic
* Test Data: The test data you used to test your code (if appropriate)
Here is an example:

![](https://github.com/ThetaTauSBU/OT_mascot_robot/blob/main/wiki_images/mockpr.png)

In order for a PR to be merged these two conditions must be met:
* Approval from at least one code reviewer
* Approval from Joey

## Coding Conventions
TL;DR
1. Variables and function names are snake_case
2. CONSTANTS are also SNAKE_CASE
3. There are comments documenting what a function does
4. One tab = 4 spaces
5. Variables should be descriptive with their singular/plural-ness (ex. color = "red" vs colors = ["red", "blue"])
6. (For C) Check for memory leaks

You should adhere to these coding standards based on the language you are using. This project is primarily python/C/C++.

C/C++: https://google.github.io/styleguide/cppguide.html

Python: https://www.python.org/dev/peps/pep-0008/

It's a lot of content, don't worry code reviewers have a chunk of the responsibility of enforcing coding conventions to make sure the contributor is not overwhelmed.