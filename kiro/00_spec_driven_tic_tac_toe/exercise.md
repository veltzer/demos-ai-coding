# Spec-Driven Development with Kiro: Tic Tac Toe

## Learning Objective

Learn to build software from a written specification. You will use Kiro to turn a one-line idea into requirements, a design and a task list, review each of them before any code exists, and only then let the agent implement. By the end you will have changed the game twice by changing the spec, never by asking for code directly.

The game is deliberately small. Tic tac toe has rules everybody knows, so all your attention goes to the method: what a good requirement looks like, what to check in a design, and how to keep the spec and the code telling the same story.

## What is Spec-Driven Development?

In spec-driven development the decisions that shape a program are written down before the program is, in files that live in the repository next to the code:

| File              | Answers               | You review it for                                       |
| ----------------- | --------------------- | ------------------------------------------------------- |
| `requirements.md` | What must it do?      | Missing behavior, ambiguity, things you did not ask for |
| `design.md`       | How will it be built? | Structure, data model, testability                      |
| `tasks.md`        | In what order?        | Small steps, each one verifiable                        |

Kiro keeps the three files of a feature together under `.kiro/specs/<feature-name>/`, and walks through them in phases:

```txt
 idea --> requirements.md --> design.md --> tasks.md --> code
              ^  review         ^  review      ^  review     ^  review
              |                 |              |             |
              +---- you approve each phase before the next is generated
```

Each phase has the same shape, and the exercise follows it four times:

1. **Kiro generates** a document (or, in the last phase, code) from what was approved before it.
1. **You review** it against a checklist. This is where your time goes.
1. **You correct** it, by editing the file or by asking Kiro in the spec session.
1. **You approve** it and commit. Only then does the next phase start.

| Phase             | Input                             | Output            | Your main job                                  |
| ----------------- | --------------------------------- | ----------------- | ---------------------------------------------- |
| 1. Requirements   | A few sentences about the feature | `requirements.md` | Settle every behavior, remove what is extra    |
| 2. Design         | Approved requirements + steering  | `design.md`       | Check structure, data model and testability    |
| 3. Tasks          | Approved design                   | `tasks.md`        | Check order, size and coverage of the steps    |
| 4. Implementation | Approved tasks                    | Code and tests    | Review each task's diff, run the tests, commit |

The rule of this exercise: **when the code is wrong, fix the spec first.** If you find yourself typing "no, make it do X instead" into chat, stop and ask which requirement says X.

## Prerequisites

- Kiro installed and signed in (download it from <https://kiro.dev>)
- Python 3.10 or newer
- git
- About two hours

Kiro's panels and buttons move between releases. Where this exercise names a control and yours looks different, look for the nearest equivalent - the phases and the files are what matter.

### Linux, macOS and Windows

The exercise is the same on all three systems. Kiro, its panes, the spec workflow and the files under `.kiro/` do not differ, and neither does any `git` command. What differs is how the tools are installed and a handful of terminal commands.

Install the prerequisites:

- **Linux:** install Kiro from the package on <https://kiro.dev>. Python and git come from your package manager (`sudo apt install python3 python3-venv git` on Debian and Ubuntu).
- **macOS:** download the Kiro `.dmg` that matches your processor (Apple silicon or Intel) and drag Kiro to **Applications**. Install git with `xcode-select --install`. The Python that comes with those tools can be older than 3.10, so check with `python3 --version` and, if it is, install a current one with `brew install python` or from <https://www.python.org>.
- **Windows:** run the Kiro installer (`.exe`). Install Python from <https://www.python.org> and tick **Add python.exe to PATH** in the installer. Install git from <https://git-scm.com> or with `winget install Git.Git`. Open a new terminal afterwards so that it sees both. Git for Windows also installs **Git Bash**, a `bash` shell for Windows, so you have three shells to choose from: PowerShell, the classic Command Prompt (`cmd`) and Git Bash. The exercise gives the commands for all three. Pick one and stay with it.

Type the commands in Kiro's own terminal (**Terminal > New Terminal**). It opens in the project folder, with `bash` or `zsh` on Linux and macOS and PowerShell on Windows. To get another shell there instead, open the menu on the arrow next to the **+** of the terminal panel and choose **Command Prompt** or **Git Bash**. The commands in this exercise are written for a Linux shell. The leading `$` is the prompt, not something you type. Where a command is different on your system, the exercise says so at that step. All of the differences in one place:

- **Create the environment:** `python -m venv .venv` on Linux, `python3 -m venv .venv` on macOS, `py -m venv .venv` in every Windows shell.
- **Activate the environment:**
    - Linux and macOS: `source .venv/bin/activate`
    - Windows, PowerShell: `.venv\Scripts\Activate.ps1`
    - Windows, cmd: `.venv\Scripts\activate.bat`
    - Windows, Git Bash: `source .venv/Scripts/activate`
- **End of input at a prompt:** Ctrl-D on Linux and macOS (not Cmd-D), Ctrl-Z and then Enter in every Windows shell.
- **Search files for a pattern:** `grep -nE` on Linux, on macOS and in Git Bash, `Select-String` in PowerShell, `findstr /n` in cmd.
- **Exit status of the last program:** `echo $?` on Linux, on macOS and in Git Bash, `echo $LASTEXITCODE` in PowerShell, `echo %ERRORLEVEL%` in cmd.
- **Modifier key in Kiro's shortcuts:** Cmd on macOS, Ctrl everywhere else.

Once the environment is activated, `python` and `pytest` mean the same thing on all three systems, which is why every later command in the exercise is written only once.

---

## Part 1: Project Setup and Steering

Nothing is generated in this part. You prepare the ground that every later phase stands on: an empty repository, a Python environment, and the steering files that tell Kiro how this project is built.

### Exercise 1.1: Create the project

On Linux:

```bash
$ mkdir tictactoe
$ cd tictactoe
$ git init
$ python -m venv .venv
$ source .venv/bin/activate
$ pip install pytest hypothesis
```

On macOS the interpreter is called `python3` until the environment is active. After that, `python` works:

```bash
$ mkdir tictactoe
$ cd tictactoe
$ git init
$ python3 -m venv .venv
$ source .venv/bin/activate
$ pip install pytest hypothesis
```

On Windows, in PowerShell:

```powershell
PS> mkdir tictactoe
PS> cd tictactoe
PS> git init
PS> py -m venv .venv
PS> .venv\Scripts\Activate.ps1
PS> pip install pytest hypothesis
```

If PowerShell answers the activation line with "running scripts is disabled on this system", allow scripts for your own user once and activate again:

```powershell
PS> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

On Windows, in the Command Prompt (`cmd`). The prompt there shows the current folder, like `C:\Users\you>`. Only the activation line differs from PowerShell, and it needs no permission to run:

```bat
> mkdir tictactoe
> cd tictactoe
> git init
> py -m venv .venv
> .venv\Scripts\activate.bat
> pip install pytest hypothesis
```

On Windows, in Git Bash. Only two lines differ from Linux: the interpreter is started with `py`, and the activation script is in `Scripts`, not in `bin`:

```bash
$ mkdir tictactoe
$ cd tictactoe
$ git init
$ py -m venv .venv
$ source .venv/Scripts/activate
$ pip install pytest hypothesis
```

From here on, Git Bash users follow the Linux commands as written, with forward slashes in paths. One thing to know for later, when you play the game: in the Git Bash tab of Kiro's terminal an interactive Python program works normally. In the separate Git Bash window from the Start menu it may show no prompt or seem to hang. Start it with `winpty` in front there (`winpty python -m tictactoe`).

On every system the prompt now starts with `(.venv)`. A new terminal does not inherit that: activate the environment again in every terminal you open, including the one inside Kiro, before running `python` or `pytest`.

Create a `.gitignore` so that the environment and the caches stay out of the history:

```txt
.venv/
__pycache__/
.pytest_cache/
.hypothesis/
```

On Windows, `git add` may warn that "LF will be replaced by CRLF". That is git translating line endings for you, and it is harmless here.

Commit it, then open the folder in Kiro (**File > Open Folder**). Check that the Kiro pane shows a **Specs** section and a **Steering** section, both empty.

From now on, commit after every phase you approve, so that the history shows the spec arriving before the code.

### Exercise 1.2: Write the steering files

Steering files hold what is true for the whole project, whatever feature is being built. They live in `.kiro/steering/` and Kiro includes them in every session. A spec says what *this feature* does. Steering says how *this project* is built.

Do this step by step:

1. In the Kiro pane, use the **Steering** section to generate the foundation steering files. You get three:

    - `product.md` - what the product is and who it is for
    - `tech.md` - languages, tools and constraints
    - `structure.md` - how the files are laid out

1. Open each file. The project is empty, so Kiro had nothing to describe and the files are generic. Delete their content - you are going to write your own decisions.

1. Write `tech.md`. A starting point:

    ```markdown
    # Technology

    - Python 3.10+, standard library only. No third-party runtime dependencies.
    - Tests use pytest. Property-based tests use hypothesis.
    - All functions and methods have type hints.
    - Game rules live in a module with no input() and no print() calls.
      The command-line interface is a separate module that calls it.
    - Every acceptance criterion has at least one test.
    ```

   Kiro runs commands on your behalf, and on Windows they have to fit the shell it runs them in, which is PowerShell unless you changed the default. If you see it try `source .venv/bin/activate` or `grep` there, add a line that says so: "Development is on Windows. Commands run in PowerShell, with the environment in `.venv` activated by `.venv\Scripts\Activate.ps1`."

1. Write `product.md`. Two or three sentences are enough: what the program is, who uses it, and what it is not (no network play, no graphics).

1. Write `structure.md`. Name the folder for the source, the folder for the tests, and the command that runs the game. For example: sources in `tictactoe/`, tests in `tests/`, started with `python -m tictactoe`.

1. Read the three files once more and remove anything that describes a *feature*. "The board is 3x3" is a requirement and belongs in the spec. "Tests use pytest" is true for every feature and belongs here.

1. Commit:

    ```bash
    $ git add .kiro .gitignore
    $ git commit -m "steering files"
    ```

**Question to answer:** the rule "game rules live in a module with no `input()` and no `print()`" is in steering, not in the requirements. Why is that the right place for it?

**Done when:** `.kiro/steering/` holds three files that you wrote and could defend line by line, and they are committed.

---

## Part 2: Phase 1 - Requirements

**Goes in:** a few sentences describing the feature. **Comes out:** `requirements.md`, a list of user stories, each with numbered acceptance criteria. **Your job:** make sure every behavior of the game is decided here, in words, and not later by the agent while it writes code.

This is the cheapest phase to change anything in. A sentence edited now costs a minute. The same decision changed after implementation costs a requirement, a design section, a task and a diff.

### Exercise 2.1: Start the spec

1. In the Kiro pane click **+** next to **Specs** (or choose **Spec** in the chat pane).
1. Choose **Feature**.
1. Choose the **Requirements-First** workflow.
1. Describe the feature:

    ```txt
    A tic tac toe game for two human players sharing one terminal.
    Players take turns placing X and O on a 3x3 board. The game announces
    a winner or a draw and then offers another game.
    ```

1. Wait for Kiro to finish. It creates a folder under `.kiro/specs/` (named after the feature, something like `tic-tac-toe-game`) and writes `requirements.md` in it.
1. Kiro asks whether the requirements look good. **Do not answer yet.** Everything in the rest of this part happens before you say yes.

Notice what you did not write in the description: how cells are named, what happens on bad input, who moves first. Kiro had to guess all of those. The review is where you find the guesses.

### Exercise 2.2: Learn to read the document

Open `requirements.md` and look at its structure before judging its content. You will usually find:

- An **introduction** that restates the feature in Kiro's words. Read it first: if the summary is wrong, everything below it is wrong too.
- Sometimes a **glossary** that fixes the terms (Board, Cell, Mark, Player, Turn).
- A numbered list of **requirements**. Each has a **user story** ("As a player, I want ..., so that ...") and a numbered list of **acceptance criteria**.

The acceptance criteria are the part that matters. Kiro writes them in EARS (Easy Approach to Requirements Syntax). The basic pattern is:

```txt
WHEN [condition or event] THE SYSTEM SHALL [expected behavior]
```

For example:

```markdown
### Placing a mark

WHEN the current player chooses an empty cell THE SYSTEM SHALL place that player's mark in the cell
WHEN the current player chooses an occupied cell THE SYSTEM SHALL reject the move and keep the same player's turn
WHEN the current player enters input that is not a cell number from 1 to 9 THE SYSTEM SHALL display an error message and ask again
```

The exact layout Kiro produces (numbering, headings, the name it uses for the system) depends on your version. The pattern is what to look for: one trigger, one observable result, and the word SHALL.

A criterion is good when a tester could turn it into a test without asking you anything. Compare:

| Weak                                         | Why it is weak                          | Better                                                                                                         |
| -------------------------------------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| The system shall handle bad input.           | "Handle" how? Which input?              | WHEN the player enters a number outside 1-9 THE SYSTEM SHALL display "Choose a cell from 1 to 9" and ask again |
| The game shall be user friendly.             | Nothing to test                         | WHEN a move is accepted THE SYSTEM SHALL display the updated board before asking for the next move             |
| The system shall detect the end of the game. | Two different endings, no result stated | One criterion for a win, one for a draw, each saying what is displayed                                         |

Now do a first pass over the whole file: for every acceptance criterion, write a `T` in the margin (or keep a list) if you could write a test for it right now, and a `?` if you would have to ask a question first. Every `?` is a defect in the requirements.

### Exercise 2.3: Check that every decision is made

A game of tic tac toe needs more decisions than its rules suggest. Go through this table and, for every row, find the acceptance criterion that settles it. Write the criterion's number in the second column.

| Question                                                        | Criterion that settles it |
| --------------------------------------------------------------- | ------------------------- |
| How does a player name a cell? (1-9, row and column, a1?)       |                           |
| Is the numbering shown to the player, or must they remember it? |                           |
| What happens when a player picks an occupied cell?              |                           |
| What happens on input like `abc`, `0`, `10`, or an empty line?  |                           |
| What happens on end of input (Ctrl-D) in the middle of a game?  |                           |
| Who moves first? Is it always the same player?                  |                           |
| When is the board displayed: before every move, after, both?    |                           |
| Which lines win? All eight (3 rows, 3 columns, 2 diagonals)?    |                           |
| Is a full board with a winning ninth move a win or a draw?      |                           |
| What exactly is displayed for a win, and what for a draw?       |                           |
| After the game ends, can a player still place a mark?           |                           |
| How is "another game" offered, and which answers count as yes?  |                           |
| Who moves first in the second game?                             |                           |
| How does the program end, and with which exit status?           |                           |

End of input is Ctrl-D on Linux and macOS. On Windows it is Ctrl-Z followed by Enter, in all three Windows shells, because the key is read by Python for Windows and not by the shell. The requirement should speak of "end of input" and not name a key, so that it is true on every system.

An empty cell in the second column means the agent will decide that behavior on its own, during implementation, without telling you. Keep the filled-in table - it goes into your notes.

### Exercise 2.4: Remove what you did not ask for

Read the document once more, this time looking for the opposite problem: requirements that are there and should not be. Common ones are a score counter, player names, colors, a computer opponent, saving the game, a configurable board size.

For each one, decide: keep it or delete it. A requirement nobody asked for becomes code nobody asked for, with tests nobody asked for, that somebody has to maintain. For this exercise, delete everything that is not in the three-sentence description.

### Exercise 2.5: Correct the requirements

You now have a list of gaps (Exercise 2.3), weak criteria (Exercise 2.2) and extras (Exercise 2.4). Fix them. There are two ways, and you should use both at least once:

- **Edit the file.** It is Markdown. Write at least one acceptance criterion in EARS yourself, with your own hands. Keep the numbering consistent with the criteria around it.
- **Ask Kiro in the spec session.** Be specific about what to add and what to remove:

    ```txt
    The requirements do not say what happens when the ninth move completes
    a line. Add a criterion: that is a win, not a draw.
    Remove the requirement about keeping score - it is out of scope.
    ```

After each request, check that `requirements.md` itself changed. An answer in the chat that is not in the file does not exist as far as the next phase is concerned.

If your Kiro offers **Analyze Requirements**, run it now. It looks for gaps and contradictions before the design is built on them. Note what it found that you had missed, and what you had found that it missed.

Repeat Exercise 2.3 on the corrected file. Stop when the second column has no empty cells.

### Exercise 2.6: Approve

1. Read the file one last time from top to bottom, as if you were the programmer who has to build it and may not ask questions.
1. Tell Kiro the requirements are approved (answer its question, or use the button that moves on to the design).
1. Commit before reading the design:

    ```bash
    $ git add .kiro
    $ git commit -m "tic tac toe: requirements"
    ```

**Done when:** every row of the table in Exercise 2.3 points at a criterion, every criterion is testable as written, nothing is in the file that you did not ask for, and the file is committed.

---

## Part 3: Phase 2 - Design

**Goes in:** the approved requirements and the steering files. **Comes out:** `design.md`. **Your job:** check that the structure is one you would be willing to maintain, and that it follows the rules you put in steering.

Requirements say *what*. The design says *how*: which modules exist, what each one knows, how they call each other, and how the result is going to be tested. An hour of implementation follows whatever this document says, so read it, do not skim it.

### Exercise 3.1: Learn to read the document

Open `design.md`. The sections vary between Kiro versions, but you will usually find these. For each, the question to keep in mind:

| Section                   | What it contains                                     | Question to ask                                  |
| ------------------------- | ---------------------------------------------------- | ------------------------------------------------ |
| Overview                  | The approach in a paragraph                          | Does it describe the game you specified?         |
| Architecture              | The components and how they depend on each other     | Which component may be used without the others?  |
| Components and interfaces | Classes, functions and their signatures              | Could you write a test from the signature alone? |
| Data models               | The board, the marks, the game state                 | Can an illegal state be represented at all?      |
| Correctness properties    | Statements that hold for every game                  | Is each one tied to a requirement?               |
| Error handling            | What happens on illegal moves and bad input          | Is it the same mechanism everywhere?             |
| Testing strategy          | Unit tests, property-based tests, what is not tested | Does every acceptance criterion get a test?      |

Before going further, draw the architecture on paper: one box per component, one arrow per "calls". If you cannot draw it from the document, the document is not clear enough - ask Kiro to add a diagram or a component list.

### Exercise 3.2: Review the design

Go through these checks one by one, and write down what you find for each:

1. **Separation.** Is there a rules component that can be used without a terminal? Could a web page use it unchanged? Search the interfaces of that component for `print`, `input` or anything that returns text meant for a human. Your `tech.md` forbade this - did the design follow the steering?
1. **Board representation.** A list of nine cells? Three lists of three? What marks an empty cell: `None`, a space, a marker of its own? Whatever it is, could you explain the choice to a colleague?
1. **Cell naming.** The requirements name cells one way (1-9, say). Does the rules component use the same numbering, or indices from 0? Where exactly is the conversion made, and is it made in one place only?
1. **Win detection.** Does the design list the eight winning lines as data, or describe three separate loops? Which is easier to test, and which is easier to get wrong?
1. **State.** What does the game know: the board, whose turn it is, whether it is over, who won? Is any of it stored twice (a `winner` field and a function that computes the winner)? Stored twice means it can disagree.
1. **Errors.** How does an illegal move come back to the caller: an exception, a return value? Is it the same everywhere? Who turns it into the message the player sees?
1. **Play again.** Where does the loop over several games live? It is terminal behavior, so it should be in the command-line module, not in the rules.
1. **Traceability.** Pick three acceptance criteria - one about a move, one about the end of the game, one about bad input - and find the part of the design that satisfies each. If you cannot find one, the design is incomplete.
1. **Extras.** Is there anything in the design that no requirement asks for (a `Player` class with a name, an undo stack, a configuration file)? Ask for it to be removed.

### Exercise 3.3: Correctness properties

The design may contain a section of correctness properties: statements that must hold for *every* game, not just for one example. They are what property-based tests check, by playing thousands of random games.

Do this in order, and do not peek:

1. Cover Kiro's list. Write down three properties of tic tac toe yourself. For instance:

    ```txt
    For any sequence of legal moves, the number of X marks equals the
    number of O marks, or exceeds it by exactly one.
    ```

1. Now read Kiro's list and compare. Typical ones you may have missed: a mark never changes once placed, there is never more than one winner, a game never lasts more than nine moves, no move is accepted after the game is over.
1. For each property in the design, find the acceptance criterion it comes from. A property with no requirement behind it is either a missing requirement or an invention.
1. Ask Kiro to add to the design any property of yours that it did not have:

    ```txt
    Add a correctness property to the design: for any sequence of legal
    moves, a cell that holds a mark never changes afterwards. Link it to
    the acceptance criterion about occupied cells.
    ```

If your design has no such section at all, ask Kiro to add one and to say in the testing strategy that the properties are checked with hypothesis.

### Exercise 3.4: Push back once

Find one thing in the design you would do differently and say so in the spec session, with a reason. For example:

```txt
The design has the Game class print the board. That breaks the rule in
tech.md. Move rendering to the CLI module; Game only exposes the cells.
```

Then verify the change, because agreeing is easy:

1. Open `design.md` and find the section you objected to. Did the text change, or did Kiro only agree in chat?
1. Did the change reach everything it touches? If rendering moved out of `Game`, the interface of the command-line module must have gained it.
1. Did anything else change that you did not ask for? `git diff .kiro/specs` shows you.

### Exercise 3.5: Approve

1. Check once more that the design does not contradict the requirements. If the review made you change your mind about a *behavior*, go back and change `requirements.md` first - the design must never be the only place a behavior is written.
1. Approve the design in the spec session.
1. Commit:

    ```bash
    $ git add .kiro
    $ git commit -m "tic tac toe: design"
    ```

**Done when:** you can draw the components from memory, the rules component has no terminal code in its interface, every property traces to a requirement, and the file is committed.

---

## Part 4: Phase 3 - Tasks

**Goes in:** the approved design. **Comes out:** `tasks.md`, a numbered checklist of implementation steps. **Your job:** make sure the steps are small, in a sensible order, and together cover every requirement.

The task list is the plan the agent will follow literally. A vague task gets a vague implementation. A task list with all the tests at the end gets code that was never run before it was "finished".

### Exercise 4.1: Learn to read the document

Open `tasks.md`. Look for:

- **Numbered tasks with a box to tick** (`- [ ] 1. ...`), often with sub-tasks (`1.1`, `1.2`).
- **A description under each task** saying what to create or change.
- **A reference to requirements** at the end of each task, something like `_Requirements: 1.2, 3.1_`. This is the traceability from code back to the spec.
- **Optional tasks**, marked in some way (often with a `*`). Kiro usually makes the property-based tests optional.
- **Checkpoint tasks** such as "make sure all tests pass", placed between groups of tasks.

### Exercise 4.2: Review the task list

1. **Size.** Is the first task small enough that you could review its diff in five minutes? If one task says "implement the game", ask for it to be split.
1. **Order.** Is the rules module built and tested before the command-line interface? The bottom of the dependency arrows you drew in Exercise 3.1 comes first.
1. **Tests with code.** Do tests arrive in the same task as the code they test (or the one right after), or all at the end? Ask for the first.
1. **Coverage.** Make a list of the requirement numbers from `requirements.md`. Cross off each one that appears in some task's reference. Anything left over has no task, and will not be built.
1. **The reverse.** Is there a task that references no requirement? Either it is setup (project skeleton, test configuration), which is fine, or it is an extra, which is not.
1. **Properties.** Is there a task for each correctness property from the design? Make those tasks required, not optional. They are the cheapest tests you will ever get for this game.
1. **Verifiable.** For each task, can you say what you will run to see that it is done? "Create the board module and its tests" is verifiable. "Improve the structure" is not.

Ask for the changes in the spec session, for example:

```txt
Task 2 implements move validation, turn switching and win detection
together. Split it into three tasks, each with its own tests.
Make the property-based test tasks required, not optional.
```

Check that `tasks.md` changed, and that the requirement references survived the split.

### Exercise 4.3: Approve

Approve the task list and commit it. No code exists yet, and that is the point: the history now shows three commits of decisions.

```bash
$ git add .kiro
$ git commit -m "tic tac toe: tasks"
```

**Done when:** every requirement number appears in at least one task, no task is larger than a short review, tests travel with their code, the property tasks are required, and the file is committed.

---

## Part 5: Phase 4 - Implementation

**Goes in:** the approved task list. **Comes out:** code and tests, one task at a time. **Your job:** review each task's result against the task and the requirements it references, and stop the line when something is off.

### Exercise 5.1: Execute the first task

Kiro can run all tasks at once. Do not do that yet.

1. Make sure the working tree is clean (`git status`), so that the diff you review afterwards contains this task and nothing else.
1. Start the first task only. Use the **Start task** control above the task in `tasks.md`, or ask in the spec session:

    ```txt
    Execute task 1 and stop.
    ```

1. Watch what Kiro does: which files it creates, which commands it runs. If it asks for permission to run a command, read the command before allowing it.
1. When it finishes, the checkbox of the task in `tasks.md` is ticked. That says the agent is finished - the review is yours.

### Exercise 5.2: Review the task

Do these four checks for the task you just ran:

1. **Read the diff.**

    ```bash
    $ git status
    $ git diff
    ```

   Is every changed file one the task mentions? Is there code that belongs to a later task, or to no task?

1. **Check it against the spec.** Open the acceptance criteria that the task references. For each, find the lines that implement it and the test that checks it. Compare names and signatures with `design.md` - if the design says `Game.place(cell)` and the code says `Game.make_move(row, col)`, one of them is wrong.

1. **Check it against steering.** Type hints on every function? No `print` or `input` in the rules module?

    ```bash
    $ grep -nE "print\(|input\(" tictactoe/*.py
    ```

   Git Bash on Windows runs the same `grep`. In PowerShell:

    ```powershell
    PS> Select-String -Path tictactoe\*.py -Pattern 'print\(|input\('
    ```

   In the Command Prompt, `findstr` does the same job. The two strings are separated by a space, which `findstr` reads as "either of them":

    ```bat
    > findstr /n /l "print( input(" tictactoe\*.py
    ```

   The rules module must not appear in the output. The command-line module will.

1. **Run the tests yourself.** Do not rely on the agent saying they pass:

    ```bash
    $ python -m pytest -q
    ```

When all four are fine, commit, naming the task in the message:

```bash
$ git add -A
$ git commit -m "task 1: board and cell model"
```

### Exercise 5.3: Continue

Repeat Exercises 5.1 and 5.2 for at least the first three tasks, one commit per task.

Once you trust the rhythm, let Kiro run the remaining tasks. Afterwards review them the same way, task by task. When the last task is done:

1. Run the whole test suite once more.
1. Play a full game by hand, to a win. Play another to a draw.
1. Check that every box in `tasks.md` is ticked, and commit.

### Exercise 5.4: When a task goes wrong

At some point a task will produce something you do not want. Before you type a correction, decide which of these it is:

| What happened                                            | Where the fix goes                       |
| -------------------------------------------------------- | ---------------------------------------- |
| The code does not do what a criterion says               | Code: ask Kiro to redo the task          |
| The code does what the criterion says, and that is wrong | `requirements.md`, then design and tasks |
| The code works but is structured badly                   | `design.md`, then tasks                  |
| The code breaks a rule that applies to every feature     | Steering                                 |

Then act on it in that order: discard the bad result (`git restore .` and `git clean -fd` bring you back to the last commit, on every system), change the document where the fix belongs, let Kiro bring the later documents in line, and run the task again.

Write down each case you hit and which row it was.

**Done when:** all tasks are ticked, the tests pass when *you* run them, both a win and a draw have been played by hand, and the history has one commit per task for at least the first three.

---

## Part 6: Verify Against the Spec

The tasks are all checked off. That says the agent finished, not that the game is right.

### Exercise 6.1: Play the acceptance criteria

Open `requirements.md` and the game side by side. Go through every acceptance criterion, in order, and try it by hand. For each one, also find the automated test that covers it (`python -m pytest -v` lists the test names). Build a table:

| Criterion                 | Tested by hand | Automated test that covers it | Result |
| ------------------------- | -------------- | ----------------------------- | ------ |
| Occupied cell is rejected | yes            | `test_occupied_cell_rejected` | pass   |
|                           |                |                               |        |

Every criterion needs a named test. Where one is missing, do not write the test yourself - tell Kiro which criterion has no test and let it add one:

```txt
Acceptance criterion 4.2 (first player of the second game) has no
test. Add one, and add the task for it to tasks.md.
```

### Exercise 6.2: Check the properties

1. Find the property-based tests. There should be one for each correctness property in `design.md`.
1. Break the code on purpose: change one of the eight winning lines in the rules module. Run the tests. Which test fails - an example test, a property test, or none?
1. Undo the change (`git restore .`). If no test failed, you have found a hole: a requirement that says all eight lines win, and a test suite that does not check it. Report it to Kiro as in Exercise 6.1.

### Exercise 6.3: Read the spec as a newcomer

Imagine a colleague who has to add a feature next month and has never seen this code. Using only the files under `.kiro/`, answer:

1. Which of the questions in the table of Exercise 2.3 can they answer without reading code?
1. Can they find out why the rules module does not print anything?
1. Is there a decision you made during implementation that is in the code but in none of the three documents? Put it where it belongs.

---

## Part 7: Change the Spec, Not the Code

A spec earns its keep on the second change, not the first. The product owner now wants a computer opponent. The four phases run again, this time on documents that already exist.

### Exercise 7.1: Requirements again

Do **not** ask for code. Open the existing spec and ask in the spec session:

```txt
Add a requirement: at the start of a game the player chooses between
two human players and playing against the computer. The computer plays O
and never loses.
```

Review the new acceptance criteria the same way as in Part 2. Things to settle:

1. "Never loses" - is that testable as written? How would a test prove it?
1. Does the computer move immediately, or after a prompt? Is its move announced?
1. If several moves are equally good, must the choice be the same every time? (Think about what your tests need.)
1. How is the choice of opponent asked, and what happens on an invalid answer?
1. Is the choice asked again before every game, or once per run?
1. Did any existing criterion change? "Players take turns" may now need a second reading.

Approve and commit the changed `requirements.md` on its own.

### Exercise 7.2: Design and tasks again

Have Kiro update the design, review it, approve it, and do the same for the tasks. Then look at what changed across all three files:

```bash
$ git diff HEAD~1 -- .kiro/specs
```

1. Did the design gain a new component, or was the opponent pushed into an existing one?
1. Did the rules module need to change at all? If the separation from Part 3 was real, it should hardly have moved.
1. Are the new tasks added to the list, with the finished ones left checked?
1. Is there a new correctness property? "For any sequence of human moves, the computer does not lose" is one - and a property-based test can check it against every possible game.

### Exercise 7.3: Implementation again

Run the new tasks, one at a time, reviewing each as in Exercise 5.2, and commit. Then play three games against the computer and try to win.

### Exercise 7.4: A change that is only words

Change the text shown for a draw to `Nobody wins this time.` by editing the acceptance criterion in `requirements.md`, then ask Kiro to bring the code in line with the spec.

Note how small the diff is, and that a test changed with it. Then answer: was going through the spec worth it for a one-line change? When would you skip it, and what does skipping cost the tenth time?

---

## Part 8: A Bugfix Spec

Bugs get specs too. A bugfix spec replaces `requirements.md` with `bugfix.md`, which has three sections:

- **Current behavior** - what the defect does
- **Expected behavior** - what should happen
- **Unchanged behavior** - what must keep working after the fix

The third section is the one people skip, and the one that prevents a fix from breaking something else.

### Exercise 8.1: Find or plant a bug

Try hard to break your game first: paste a long line of input, press Ctrl-D at the prompt (Ctrl-Z and then Enter on Windows), enter ` 5 ` with spaces around it, enter `5.0`, choose to play again twenty times. If you find a real defect, use it.

If the game survives, plant one. Have a neighbor edit your code so that the anti-diagonal (cells 3, 5, 7) no longer counts as a win, without telling you which line they changed.

### Exercise 8.2: Write the bugfix spec

1. Start a new spec with **+** next to **Specs** and choose **Bug**.
1. Describe only what you observe, not what you think the cause is:

    ```txt
    X has marks on cells 3, 5 and 7 and the game continues instead of
    announcing that X won.
    ```

1. Review `bugfix.md`:

    - Is the current behavior stated precisely enough that somebody else could reproduce it, move by move?
    - Is the expected behavior taken from an existing acceptance criterion? It should name it.
    - Does the unchanged-behavior section list the other seven winning lines, the draw, and the rejection of occupied cells?

1. Approve, and review the design: does it name a root cause, and not only a symptom?
1. Review the tasks: is there a task that writes a failing test *before* the task that fixes the code?
1. Run the tasks one at a time. After the test task, run the tests and see the new test fail. After the fix task, see it pass, and see every other test still pass.
1. Commit the bugfix spec and the fix.

**Question to answer:** a test for the anti-diagonal should have existed since Part 5. Did it? If the planted bug passed your test suite, which acceptance criterion or property was too weak to catch it? Fix that in the feature spec too.

---

## Part 9: Going Further (Optional)

1. **Quick Spec.** Start a scratch project and build the same game with the Quick Spec workflow, which writes all three files in one pass without approval gates. Compare its `requirements.md` with the one you reviewed by hand. What did your reviews add?
1. **Design-First.** Start a spec with the Design-First workflow and give it a design decision as the input: "the board is a single integer bitmask per player". Look at how the requirements are derived from the design.
1. **A hook.** Add an agent hook under `.kiro/hooks/` that runs `python -m pytest -q` after every spec task. Now a task cannot finish quietly with red tests. Written like this, with `python -m` and no path into `.venv`, the same hook works on Linux, macOS and Windows.
1. **A bigger board.** Add a requirement for an N x N board where N in a row wins. Before asking for it, predict which parts of `design.md` will change. Then check your prediction against the diff.

## Reflection Questions

1. Which phase gave you the most value per minute spent reviewing: requirements, design or tasks?
1. Which mistakes did you catch in a document that would have been expensive to catch in code?
1. Where did the spec get in the way? Was it the method, or a requirement that was badly written?
1. Steering, requirements, design: give one example of a decision that belongs in each, and say what goes wrong when it is put in the wrong one.
1. After Parts 7 and 8, does the spec still describe the code? How would you find out in a project a hundred times this size?

## Deliverables

Hand in the git repository. Its history should show, in this order:

1. Steering files
1. Requirements, design and tasks of the two-player game, each committed before the code that follows from it
1. The implementation, one commit per task for at least the first three tasks
1. The computer-opponent change, spec first
1. The bugfix spec and its fix
1. A `NOTES.md` with your tables from Exercises 2.3, 5.4 and 6.1 and your answers to the reflection questions
