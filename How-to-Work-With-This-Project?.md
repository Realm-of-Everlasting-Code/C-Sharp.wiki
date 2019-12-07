# How to Work With This Project?       
## New ideas and suggestions
We have a few sources for discussion and managing work:
- [Gist](invalidqqwdddd.com)
- [Discord- C# only](discord)
- [Slack- all langauges](slack)
- [Kanban Board](link). 

## Changes and Flow
We use Kanban Board and Gitflow to manage our work.

### New issue
New issue needs to have a problem name as a title and problem description in the issue. More about issue template can be found [here](ink).

### Gitflow
For introducing a new chachange that you would like to be merged to master branch, you will need to create a new branch. Branch names should follow this structure:
- problem/[Name] - new problems
- bug/[Name]- bug fixes
- suggestion/[Name]- improvements on existing problems
- docs/[Name]- documentation improvements for repository or existing problems
[More about gitflow](liml)

### Pull requests
After you created a new branch, implemented the problem and solution, create a new pull request. PR should be named after your branch name after / and with normal english. For example: branch "/problem/TooManyIfStatements" should have PR name "Too many if staments". In description write the problem description from the issue card. PR needs 3 approvals to be completed.   
[How to create a new PR](link)

### Code Reviews
Every PR requires a code review. We want only relevant problems and good examples. Reviewer should pay attention to:
- Problem definiton
- Enough and accurate theory given to define solution 
- Problem definition matches example
- Does solution solve the problem defined? Does it fit the theory that describes it?
- Unit tested (and all teste pass)
- Documentation
- Coding style

### Kanban Board
Kanban is a style to manage flow of work using columns and issues.  
New problem ideas will be created as a new issue. New issues go to "To Do". When issue is being worked on, it goes to "In Progress". When you think you are done implementing the problem solution, create a PR and your task will appear in "In Review". After review is done the task will be merged and placed in " Closed".
### Example
1) Came up with a new problem
2) Created an issue for it. Issue auto ends up in To Do.
3) Starting working on it. I dragged the issue from To Do to In Progress.
4) Implemented an issue, created a PR. Issue auto ends up in In Review.
5) Review complete, task merged. Issue auto ends up in Closed.

## Theory-Problem-Solution
Every issue needs to pass the following flow:
1) Problem definition
2) Theoretical solution
3) Example:  
3.1) Problematic code  
3.2) Cleaned up code 

## Standards
We should not introduce unnecessary dependencies in code unless it's absolutely needed and bebeficial. We should pick our frameworks
### Frameworks
- Class lib should be standard
- WPF should be .Net 4.7.2
- Testing framework: xUnit with FluentAssertions and Autofixture
- WebApi- .Net Core 3.0
### Web
- RESTful WebApi
- For UI refer to (Javascript repository)[invalidqqwdddd.com]
- Do not discuss different language here
### Desktop
- WPF with MVVM
- No WinForms
### Project layout
- Solution name is 
Every project have the following sructure structure:
- Project by category Rec.[Scope].[ProjectName]
- Test project name Rec.[Scope].[ProjectName].Tests
- Solution file is at the root of repository. Called RealmOfCode.sln
- Source code goes to /Source
- Tests go to /Tests

#System Requirements
- .Net Core 3.0+ Sdk
- .Net Core 4.7.2+ Sdk
- Visual Studio 2019
- Desktop workload
- Web workload