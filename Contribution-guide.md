# How to contribute to the repository

There are a few steps to contribute new code to the project.
In broad strokes, they are:

0. Figure out the feature you need to add. This is the tinkering stage. Go wild, write crappy code. Push it to GitHub once you have it somewhat structured. Do not push "testing" files that won't be in the actual flight or ground code.
1. Create a new branch.
2. Contribute to the branch, add small commits with messages.
3. **Write tests!** These can be during your initial coding or afterwards. We use [pytest](https://docs.pytest.org/en/stable/) for Python testing. There is a wiki page on how to use `pytest`. Testing other things like `systemd` units is more difficult. Those can be validated by testing on the actual hardware.
4. Format the code in a standard way. For Python code, we run [`ruff`](https://docs.astral.sh/ruff/). You need to use the `check` and `format` arguments.
5. Once you are happy with your branch, and it includes...
    - tests
    - descriptive commits
    - formatted code

    ... then, [submit a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).

Before merging the pull request, you need at least one reviewer.
The reviewer will check the code, run the required tests, and mark it good to merge.
The reviewer can merge the pull request or wait for the submitter to do that.

## Bonus: cleaning up commit history
Sometimes, pull requests can get full of commits and look really ugly.
You can use the `git rebase` command to go through the commits, squash some together, and/or reword commit messages.
This is best done at the end of the development cycle because it requires a force push to update.