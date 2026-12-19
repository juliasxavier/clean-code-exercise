# My view on clean code: *a title of your own*

<!--
The template for your report in Assignment 3: copy it to report.md in the root of your repo and write there, never
in this file. Keep the headings. Replace each comment with your text.

You write the report as you go: most exercises end with a step "Your findings on ..." that tells you which chapter
to add a few lines to. Bullets are fine while you work; rewrite them into prose before you hand in.

Every claim about your own work needs evidence that only you have: a commit (its SHA, linked), a line of code, a
number you measured, a mistake you made. A general definition without an example of your own does not count.

doc/writing-the-report.md explains what each part should contain, and how it is graded.
-->

- **Name:** *Julia da Silva Xavier*
- **Email:** *julia.da_silva_xavier0027@stud.hkr.se*
- **Education program:** *Bachelor Programme in Software Development*
- **Group in Assignment 2:** Group 15 - [GitHub repository](https://github.com/Jardimjose/tdd-assignment-2)
- **Video:** *link to your video, 5 to 7 minutes*

## 1 What I think clean code is, version 1

<!--
Replace this comment with one to three paragraphs: what makes code easy or hard to read, test and change, in your
own words, from the code you have met so far.

Written at the end of exercise 03, before the course has said much about clean code, and committed then. Do not
change the text afterwards: chapter 11 compares with it, and the commit shows when it was written.
-->
From what I met so far, writing clean code requires some insights from the developer. Taking into account that a code is often shared in order to be developed in teams, the variables and methods should have meaningful names that explains their purpose. Excessive nesting is also something that makes the code confusing and difficult to understand. Therefore, a clean code should contain methods that usually perform a single task and can be reused to reduce nesting and avoid repetition. 

A clean code is also easier to test and maintain, since parts of the code that perform sigle tasks can be tested in isolation, especially when they have few dependencies (low coupling) on others part of the code. This also helps to promote a code that is modular and tolerates new features without affecting the functionality.
## 2 The project and its tools

<!--
How a Python project is set up in the course, and the tools that keep it in order: uv, poe, ruff, pytest, coverage.
Which helped you, which got in your way, and which would you keep in your next project?
-->

### What I did

### An open question

### What I think now

## 3 Unit tests

<!-- Writing tests: what to test, arrange-act-assert, fixtures, parametrize, coverage and what it does not show. -->

### What I did
In this exercise, I learned about writing unit tests for the Pig game. I already had some knowledge of the Arrange-Act-Assert pattern from previous courses, but fixtures, parametrization and coverage were new topics for me. 
Fixtures were very useful to learn about, since we often need the same game setup to test different parts of the code. Another userful feature for testing is parametrization, which allow us to test the same behaviour in multiple scenarios. 
The Coverage tools show which lines and branches of the progream have been execured during testing but it raises the question weather a program with 100% coverage means a program without bugs. A test can still pass, even when part of the code contains a bug because it depends on how the test is being written. 

At the end of this exercise, we could see that 100% coverage was achieved and all tests were passing, but none of the existing tests checked what happened when a player reached exactly 20 points needed to win the game. Adding the following test reveiled the bug:

```python
def test_a_score_exactly_at_the_goal_wins(game):
    game.die = FakeDie(6, 6, 4, 4)
    for _ in range(4):
        game.roll()

    game.hold()

    assert game.winner == "Ada"
```

The operator used to check if the player has reached the necessary points was wrong (`>` instead of `>=`). This example shows how the coverage do not garantee that all scenarios were properly tested.


### An open question
What does 100 % coverage tell you, and what does it not? Is a low coverage more or less informative than a high?

In my perception, low coverage can be more informative since it clearly indicates which parts of the code have not been executed during testing, making the developer to investigate and think towards this result. High coverage requires the developer to be more analytical, achieving high coverage may give the impression that the tests created were sufficient. But this is exactly the point of my question: How do I know how many tests are necessary, when we know that a 100% coverage does not garantee that the program is free bugs. 

### What I think now
Writing tests requires more than just covering all areas of the program. I also understand the importance of  writing tests before fixing code, especially a failing test, as this allow us to identify problems that might go unnoticed and to verify if the changes actually solved the problem.

## 4 TDD

<!-- Test-driven development: red, green, refactor, and what it did to your code and the way you worked. -->

### What I did

### An open question

### What I think now

## 5 Code that is hard to test

<!--
Code that was not written to be tested: what made it hard (input, output, randomness, time, globals),
characterisation tests, seams, test doubles and monkeypatch.
-->

### What I did

### An open question

### What I think now

## 6 Clean code

<!-- Names, functions, structure, smells and refactorings: the code you made cleaner, and the rules you broke. -->

### What I did

### An open question

### What I think now

## 7 Metrics

<!-- The numbers from ruff, radon, complexipy and coverage: what they showed, and what they did not. -->

### What I did

### An open question

### What I think now

## 8 Teamwork in Assignment 2

<!--
What you saw of your own and your group's work: what was hard or a challenge, in the code and between you, and a
part of your own work you are pleased with. From your diary and the group's history.
-->

## 9 My own refactoring

<!--
A small refactoring of your own, in this repo: the code before, the tests you put around it first, the steps, and
the code after, measured before and after. Link the commits, and the tags before and after.
-->

## 10 The whole quiz

<!--
For grade 4 and 5: the rest of the quiz after chapter 9, under test and refactored, both bugs fixed test first,
measured before and after. If you aim for grade 3, write "Not done." here.
-->

## 11 What I think clean code is, version 2

<!--
Written last. What you think clean code is now, set next to version 1: what changed, what did not, and why. Point to
the chapters that changed your mind.
-->

## 12 References

<!-- The sources you refer to in the text: at least one from the course and one from outside it. -->
