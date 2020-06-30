# Git Convention

## General
In general, there are certain things that you have to keep in mind doing version control.
Here are a few general rules when it comes to git

- **Make short and meaningful note**
Try to have brief summary of what your commits or pull request have differ from the main branch

- **Do your task on designated branch**
Provide enhancement to the repo by giving it improvement. With every improvement you have to do it on its designated branch.

- **Try not to do destructive operation**
If it is not required to, try to avoid doing destructive operation such as force command and also deleting commits.

- **Comments**
Feel free to add comments for issues or pull request as you may like to provide feedbacks and information regarding certain task or issues.

## Branch
Branches will follow certain pattern based on their issues and also code assigned to it.
Here are the list of prefixes that are and will be used in this repo.

- feature/
This branch is used for doing task that require a new set of feature.
- component/
This branch is used for doing components that can be reusable.
- documentation/
This branch is used for creating documentation in the repo or the codebase itself.
- bugfix/
This branch is used for doing bugfixing that are assigned to it.

There also will be code for each type assigned to it so that it can be tracked easily.

- Feature
    **PFSP(X)-0000** every feature will have the code PFSP(X) where X will be the sprint that are currently ongoing.
- Component
    **PFCMP-0000** every component will have the code PFCMP for it.
- Documentation
    **PFDOC-0000** every documentation will have the code PFDOC for it.
- Bugfix
    **PFBF(X)-0000** every bugfix will have the code PFBF(X) where X will be the sprint that are currently ongoing. 

## Commits
For the commits, we'll be having two main subject which are the heading and the description.

- Heading
Here are the format that you need to follow for the commit heading.
every commits should start with one of these prefixes:
    - **add**
        this will be used mainly for adding new file or snippets of code.
    - **update**
        this will be used mainly for updating existing file or snippets of code.
    - **fix**
        this will be used mainly for fixing existing bugs that are documented.
    - **refactor**
        this will be used mainly for refactoring task such as renaming file, moving function, etc.
    - **remove**
        this will be used mainly for deletion process. Please do provide the reason behind the deletion as well.
    - **feat**
        this will be used mainly for adding certain feature in a bulk that have the same content or component.
    - **doc**
        this will be used mainly for adding documentation code and its kinds.

after every prefix, we'll be following it up with the changes that we've made.
for example:
` add HomeViewModel ... `

' update Coordinator ... '

' doc CircularView ... '

' add gestureDetection ... '

Then, you will have the option to extend the heading by providing it with detail attribute such as.

' add gestureDetection *to* **< files >** '

' update complexity *in* **< function name >** '

' feat Shipping *with* **< some extension >** '

There are no fix format that will be used for the detail attributes, so feel free to spice it up with your own meaningful and short message.

- Description (Optional)
If you want to add a optional description, make sure to give a line break after the heading so that it can be differentiate between one another.
In the description you can add more detailed information about what you have done and also provide link corresponding to the commits ( the reason behind the changes) and also, you can 

## Issue
If you want to create new issue, please follow the template that have been set in the repo and make sure to assign it to proper label and also project board so that it can be tracked properly. The title should be as follow:
[<Branch Code> - <Branch Number>] <Title>
ex:
[PFCMP-0001] Circular View

## Pull Request
Pull request will be done from corresponding task branches to the develop branch. Please use the existing format that is provided for the description. The title should be as follow:

[<Branch Code> - <Branch Number>] <Title>
ex:
[PFCMP-0001] Circular View

For every pull request, you can add these initial in the begining of the title to indicate your progress on the task
- [W]orking
it will inform the reviewers that the PR is being worked on.
- [B]locked
it will inform the reviewers that the PR is being blocked by something( you can comment on the PR for further detail).
- [T]ests
it will inform the reviewers that the PR is in testing state for Unit Testing (UT).

ex:
[W][PFCMP-0001] Circular View

It will be assumed that if you don't have any initial on the beginning of the title that your work has been done.

## Merge Requirement
For every pull request, you need to make sure that the code have been reviewed by the people assigned to it. 

And also you have to make sure that the build and test run correctly ( you can check whether it run successfully or not by looking at Github Action). 

And last but not least, make sure that the pull request is using the newest commits from develop ( if it's not, you can pull from develop to your branch and fix any conflict accordingly).