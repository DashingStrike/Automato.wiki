## General prerequisites
* GitHub account
* Appropriate Git tools installed - [TortoiseGit](https://code.google.com/p/tortoisegit/) is pretty good for a relatively friendly UI, though using [GitHub for Windows](https://help.github.com/articles/set-up-git/) might be simpler and easier to follow online Git-related tutorials/information.

## Automato Specific
* Install [Automato](http://www.dashingstrike.com/Automato/)
* Fork the appropriate repository from [DashingStrike](https://github.com/DashingStrike) (e.g. [ATITD](https://github.com/DashingStrike/Automato-ATITD/fork))
* In the `Automato/games` folder (default installation location of `C:\Games\Automato\games`), clone your forked repository.
  * To differentiate it from the one that is automatically updated, you probably want to name it like `<game>.git` such as `ATITD.git`.
  * If you are forking the `common` repository, you must first delete the installed `common` folder and place your fork under the same name (Automato currently only automatically looks for a folder named `common`).
* Now, make your changes in your forked repo, push them, submit a pull request, and once they're merged, you'll see them show up in the base folder for that game.