Code reviewers! You have been selected due to high confidence in your technical maturity and time commitment for this project.
Code reviewing is a sacred task that you have been entrusted with to ensure:
1. PRs are formatted correctly to guarantee standardization
2. Coding conventions are followed
3. Code is robust and optimized
4. At least 1 reviewer and Joey approves of a PR before merging

Table of Contents
* [PR Formatting](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Code-Reviewer-Guidelines#pr-formatting)
* [Coding Conventions](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Code-Reviewer-Guidelines#coding-conventions)
* [Robust and Optimized Code](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Code-Reviewer-Guidelines#robust-and-optimized-code)
* [When does a PR get merged?](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Code-Reviewer-Guidelines#when-does-a-pr-get-merged)

## PR Formatting
When reviewing a PR the first thing you must look for is formatting:
1. Is the PR tagged with its corresponding task ID?
2. Is the PR title verb-ified? 
3. Is there a summary?
4. Is there a test plan and is it clear enough for you to follow?
5. Is there test data for you to use? (If appropriate)

If the answers to any of these is a no (except for 5) please reject the PR and ask the contributor to fix their formatting. As a note for point 5, sometimes it may not be appropriate for a PR to have test data. For instance, if the PR is just initializing project directory (just blank files, no code) there isn't really any test data that can be used to make sure the PR is working, we can only check for correctness by compiling the project.

## Coding Conventions
TL;DR On surface level, check for these items:
1. Variables and function names are snake_case
2. CONSTANTS are also SNAKE_CASE
3. **There are comments documenting what a function does**
4. One tab = 4 spaces
5. Variables should be descriptive with their singular/plural-ness (ex. `color = "red"` vs `colors = ["red", "blue"]`)
6. **(For people who know C) Check for memory leaks**

Familiarize yourself with the corresponding guidelines for the programming language in the PR you are about to review.

C/C++: https://google.github.io/styleguide/cppguide.html

Python: https://www.python.org/dev/peps/pep-0008/

## Robust and Optimized Code
This one is tough. Don't stress so much over this point because it's hard to know whether code is "robust" or "optimized". 

Generally for robustness look for these things:
1. Is there error handling?
2. Does the code clean up resources and provide an error msg as to what went wrong?
3. Would the function be better if it returned status codes?
4. Are status codes for that function documented?

Generally for optimization look for these things:
1. O(n^2), O(n^3), O(n^4)... algo? See if an optimization can be made with dictionaries or trees
2. (For people who know C) If a syscall is being used, is it really necessary? Would a libcall be more appropriate?
3. **(For people who know C) Check for memory leaks**
4. (For people who know C) Would using heap memory or stack memory be more appropriate for the data structure?

## When does a PR get merged?
Anyone may review and approve/reject any PR. You will be added to **all** PRs automatically.
In order for a PR to be merge ready these conditions must be satisfied:
1. You may not review your own PR 
2. Approval from any reviewer
3. Approval from Joey

The contributor doesn't have merging privileges (unless they are a reviewer) so it is the responsibility of the **last** reviewer (either Joey or yourself whoever reviews last) to merge the PR.