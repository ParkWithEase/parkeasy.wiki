This is a quick guide on how to write a good MR/commit description/title

## Title

A title should be short and concise, preferably no more than 52 characters, but this is not a hard limit. If it exceeds 80 characters, you might want to reword the title so it become shorter.

A title SHOULD express:

- The overall goal of the MR/commit
- The scope of the change
- The action being done

For scope, consider following [Conventional Commits][1], which uses `<type>(<scope>):` prefix, for example: `fix(ui)` or `feat(goal)`.

For the goal of a MR/commit, this does require a bit of practice, but the overall format is: `{action} {subject}`, for example:

- "use typesafe navigation and separate screen":
  - Action: "use", "separate"
  - Subject: "typesafe navigation", "screen"
  - What is done here at a glance?
    - "typesafe navigation" is being employed
    - "screen" are "separated"
    - Details on how this is done is in the description
- "Implement Goal UI and Navigation":
  - Action: "Implement"
  - Subject: "Goal UI and Navigation"
  - What is done here at a glance?
    - Goal UI and navigation is implemented
- "fixed scrolling bug":
  - Action: "fixed"
  - Subject: "scrolling bug"
  - What is done here at a glance?
    - Scrolling bug is fixed

Why does this matter?

When you perform a line-by-line blame, you can see which commit changed which line, for example: https://code.cs.umanitoba.ca/comp3350-winter2024/timeline-a02-9/-/blob/21ced16d179b350f5df458026b0e1cfc7c0fa137/app/src/main/java/ca/umanitoba/cs/timeline/ui/timer/TimerViewModel.kt?blame=1#L105

By having descriptive commit messages, you can now understand what was the context and change that caused a bug that you found.

## Description

The description can be as short or as long as you want, but there are some recommendations for different types of changes

### Fixes

Fixes SHOULD have these details in the description:

- What was the bug?
- Why does the bug happen?
- What did you change to fix the bug?
- If there are issues open, link it using the `#<issue number>` syntax

#### Examples

- fix(ui): don't remember delete state after item has been deleted: 8464562113d02a9e750ead4bc0f46a64329442fa

#### Why do this?

- Makes it easy to understand the bug
- Understand why the change does what it does

This makes reviewing a lot simpler since we won't have to dig up the same info that you found when writing the fix.

### Features

Features SHOULD have these details in the description:

- What is the feature? How does it work?
- If the feature adds a new data model, how should the new fields be interpreted? Ideally the same data should be written as comment in code.
- If it's incomplete, what are the plans to continue? Reference issues or todo items for those.

#### Examples

- feat(database): Implements persistent database using SQLDelight: 20de7932d18108aa1d8dd8f473ae19f54ab462b7
- feat(data): implements Goal to Task relation: 5dd6d0ca6fac178bc79bf48f8f6f302d088a6f60
- feat(timer tracker): Implemented basic timer tracker: 8d5ba40d92ca6fb319936b2eb3c172a0414a21b9

#### Why do this?

- Makes it easy to understand the idea of the new feature. This will also help people who do the UI portions.
- If the feature involves changes to the model, it lets others know how to interpret them, especially during merge of conflicting branches.
- If the feature is incomplete, having todo tasks allow other team members to pick up and continue development.

### Refactoring

Refactorings SHOULD have these details in the description:

- Motivation for the refactoring
- What does the refactoring do that makes it better than how it was previously?

#### Examples

- refactor(ui, task): move task name constraints to model and implement a length-limited text field: ac1d3293a3159fd64ad47940368973193a6c74ca
- refactor: move TaskRepository to domain layer: d86bbcf0b02a24a125332fa1ab777c4d1a1b6ca1
- refactor(ui): access Typography via MaterialTheme object: a869e9465c4f2950549699378c845b6b54b6e719

#### Why do this?

Refactorings usually touches multiple files and move many functions around. As such it creates issues during merges of multiple changes. Having these details allow:

- Understanding how and why the change was made, so that you can also apply it to the conflicting branch
- Understand the scope of what is being done, so that reviews can focus on those areas

## Further readings

- [How to Write Better Git Commit Messages – A Step-By-Step Guide](https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/)
- [How to Write a Git Commit Message](https://cbea.ms/git-commit/)

[1]: https://www.conventionalcommits.org/en/v1.0.0/