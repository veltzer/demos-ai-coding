# Spec-Driven Development with Kiro: Tic Tac Toe

## Learning Objective

Learn to build software from a written specification instead of from a chat. You will use Kiro to turn a one-line idea into requirements, a design and a task list, review each of them before any code exists, and only then let the agent implement. By the end you will have changed the game twice by changing the spec, never by asking for code directly.

The game is deliberately small. Tic tac toe has rules everybody knows, so all your attention goes to the method: what a good requirement looks like, what to check in a design, and how to keep the spec and the code telling the same story.

## What is Spec-Driven Development?

In "vibe coding" you describe what you want in chat, the agent writes code, and you correct it in more chat. The decisions that shaped the program are scattered through a conversation nobody will read again.

In spec-driven development the decisions are written down first, in files that live in the repository:

| File              | Answers               | You review it for                                       |
| ----------------- | --------------------- | ------------------------------------------------------- |
| `requirements.md` | What must it do?      | Missing behavior, ambiguity, things you did not ask for |
| `design.md`       | How will it be built? | Structure, data model, testability                      |
| `tasks.md`        | In what order?        | Small steps, each one verifiable                        |

Kiro keeps the three files of a feature together under `.kiro/specs/`, and walks through them in phases:

```txt
 idea --> requirements.md --> design.md --> tasks.md --> code
              ^  review         ^  review      ^  review     ^  review
              |                 |              |             |
              +---- you approve each phase before the next is generated
```

The rule of this exercise: **when the code is wrong, fix the spec first.** If you find yourself typing "no, make it do X instead" into chat, stop and ask which requirement says X.

## Prerequisites

- Kiro installed and signed in (download it from <https://kiro.dev>)
- Python 3.10 or newer
- git
- About two hours

Kiro's panels and buttons move between releases. Where this exercise names a control and yours looks different, look for the nearest equivalent - the phases and the files are what matter.

---

## Part 1: The Vibe Baseline

Before doing it properly, do it the fast way once, so you have something to compare against.

### Exercise 1.1: Build it in one prompt

Create a scratch folder, open it in Kiro, start a **Vibe** chat session and send:

```txt
Write a tic tac toe game in Python.
```

Run what you get and play one game. Do not improve it.

### Exercise 1.2: Find the decisions you did not make

The agent had to decide many things you never mentioned. Read the code and fill in this table:

| Question                                                       | What the agent decided |
| -------------------------------------------------------------- | ---------------------- |
| How does a player name a cell? (1-9, row and column, a1?)      |                        |
| What happens when a player picks an occupied cell?             |                        |
| What happens on input like `abc`, `0`, `10`, or an empty line? |                        |
| Who moves first? Is it always the same player?                 |                        |
| Is a full board with a winning last move a win or a draw?      |                        |
| Can you play again without restarting the program?             |                        |
| Are there any tests? What do they cover?                       |                        |
| Is the game logic separate from the printing and the input?    |                        |

Compare your table with a neighbor's. You sent the same prompt and got different games. Each difference is a requirement that nobody wrote. Keep the table - it is the raw material for Part 3.

---

## Part 2: Project Setup and Steering

### Exercise 2.1: Create the real project

```bash
$ mkdir tictactoe
$ cd tictactoe
$ git init
```

Open the folder in Kiro. From now on, commit after every phase you approve, so that the history shows the spec arriving before the code.

### Exercise 2.2: Write the steering files

Steering files hold what is true for the whole project, whatever feature is being built. They live in `.kiro/steering/` and Kiro includes them in every session. A spec says what *this feature* does. Steering says how *this project* is built.

In the Kiro pane, use the **Steering** section to generate the foundation steering files. You get three:

- `product.md` - what the product is and who it is for
- `tech.md` - languages, tools and constraints
- `structure.md` - how the files are laid out

The project is empty, so the generated files have little to say. Replace their content with your own decisions. A starting point for `tech.md`:

```markdown
# Technology

- Python 3.10+, standard library only. No third-party runtime dependencies.
- Tests use pytest.
- All functions and methods have type hints.
- Game rules live in a module with no input() and no print() calls.
  The command-line interface is a separate module that calls it.
- Every acceptance criterion has at least one test.
```

Write `product.md` (two or three sentences are enough) and `structure.md` (name the source and test folders) yourself.

**Question to answer:** the rule "game rules live in a module with no `input()` and no `print()`" is in steering, not in the requirements. Why is that the right place for it?

Commit the steering files.

---

## Part 3: Requirements

### Exercise 3.1: Start the spec

In the Kiro pane click **+** next to **Specs** (or choose **Spec** in the chat pane). Choose **Feature**, then the **Requirements-First** workflow, and describe the feature:

```txt
A tic tac toe game for two human players sharing one terminal.
Players take turns placing X and O on a 3x3 board. The game announces
a winner or a draw and then offers another game.
```

Kiro writes `requirements.md` in a new folder under `.kiro/specs/`. Do not approve it yet.

### Exercise 3.2: Read the EARS notation

Kiro writes acceptance criteria in EARS (Easy Approach to Requirements Syntax). The basic pattern is:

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

The exact layout Kiro produces (user stories, numbering, headings) depends on your version. The pattern is what to look for: one trigger, one observable result, and the word SHALL.

A criterion is good when a tester could turn it into a test without asking you anything. Compare:

| Weak                                         | Why it is weak                          | Better                                                                                                         |
| -------------------------------------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| The system shall handle bad input.           | "Handle" how? Which input?              | WHEN the player enters a number outside 1-9 THE SYSTEM SHALL display "Choose a cell from 1 to 9" and ask again |
| The game shall be user friendly.             | Nothing to test                         | WHEN a move is accepted THE SYSTEM SHALL display the updated board before asking for the next move             |
| The system shall detect the end of the game. | Two different endings, no result stated | One criterion for a win, one for a draw, each saying what is displayed                                         |

### Exercise 3.3: Review the requirements

Go through the generated `requirements.md` with the table from Exercise 1.2 beside you. For every row of that table there must be a criterion that settles it. Then check these as well:

1. Is there a criterion for each of the three ways to win (row, column, diagonal), or one that clearly covers all eight lines?
1. When the ninth move completes a line, is the result a win? Is that stated, or left to chance?
1. After the game ends, can a player still place a mark? What does the spec say?
1. Who moves first in the second game?
1. Is there anything in the document you did not ask for (scores, player names, colors, a computer opponent)? Decide for each one: keep it or delete it. A requirement nobody asked for becomes code nobody asked for.

Fix what you find. There are two ways, and you should use both at least once:

- **Edit the file.** It is Markdown. Write one acceptance criterion in EARS yourself.
- **Ask Kiro in the spec session,** for example:

```txt
The requirements do not say what happens when the ninth move completes
a line. Add a criterion: that is a win, not a draw.
Remove the requirement about keeping score - it is out of scope.
```

If your Kiro offers **Analyze Requirements**, run it now. It looks for gaps and contradictions before the design is built on them. Note what it found that you had missed.

### Exercise 3.4: Approve

When every question from this part has an answer in the document, approve the requirements and commit:

```bash
$ git add .kiro
$ git commit -m "tic tac toe: requirements"
```

---

## Part 4: Design

Kiro now generates `design.md` from the approved requirements. It describes components, data structures, interfaces, error handling and the testing approach.

### Exercise 4.1: Review the design

Read the whole document. Do not skim: an hour of implementation follows whatever it says. Check:

1. **Separation.** Is there a rules component that can be used without a terminal? Could a web page use it unchanged? Your `tech.md` asked for this - did the design follow the steering?
1. **Board representation.** A list of nine cells? Three lists of three? What marks an empty cell? Is it a choice you can explain?
1. **Win detection.** Does the design list the eight winning lines as data, or describe three separate loops? Which is easier to test?
1. **State.** What does the game know: the board, whose turn it is, whether it is over? Where is that kept?
1. **Errors.** How does an illegal move come back to the caller: an exception, a return value? Is it the same everywhere?
1. **Traceability.** Pick three acceptance criteria and find the part of the design that satisfies each. If you cannot find one, the design is incomplete.

### Exercise 4.2: Correctness properties

The design may contain a section of correctness properties: statements that must hold for *every* game, not just for one example. They are what property-based tests check, by playing thousands of random games.

Whether Kiro generated them or not, write down three properties of tic tac toe yourself before reading Kiro's. For instance:

```txt
For any sequence of legal moves, the number of X marks equals the
number of O marks, or exceeds it by exactly one.
```

Then compare with Kiro's list. Typical ones you may have missed: a mark never changes once placed, there is never more than one winner, a game never lasts more than nine moves, no move is accepted after the game is over.

Ask Kiro to add to the design any property of yours that it did not have.

### Exercise 4.3: Push back once

Find one thing in the design you would do differently and say so in the spec session, with a reason. For example:

```txt
The design has the Game class print the board. That breaks the rule in
tech.md. Move rendering to the CLI module; Game only exposes the cells.
```

Check that Kiro changed `design.md` and did not just agree in chat. Approve and commit.

---

## Part 5: Tasks and Implementation

Kiro generates `tasks.md`: a checklist of implementation steps, each tied back to the requirements it satisfies. Some tasks, usually the property-based tests, are marked optional.

### Exercise 5.1: Review the task list

1. Is the first task small enough to review in five minutes?
1. Do tests arrive together with the code they test, or all at the end? Ask for the first.
1. Is the rules module built and tested before the command-line interface?
1. Does every requirement appear in at least one task?
1. Make the property-based test tasks required, not optional. They are the cheapest tests you will ever get for this game.

Commit `tasks.md` when you are satisfied.

### Exercise 5.2: Execute one task at a time

Kiro can run all tasks at once. Do not do that yet. Start the first task only, from `tasks.md` or by asking in the spec session:

```txt
Execute task 1 and stop.
```

When it finishes:

1. Read the diff. Is anything there that the task did not ask for?
1. Run the tests yourself:

    ```bash
    $ python -m pytest -q
    ```

1. Commit, naming the task in the message.
1. Go on to the next task.

Do this for at least the first three tasks. Once you trust the rhythm, let Kiro run the rest, and review the result task by task in the git history.

### Exercise 5.3: When a task goes wrong

At some point a task will produce something you do not want. Before you type a correction, decide which of these it is:

| What happened                                            | Where the fix goes                       |
| -------------------------------------------------------- | ---------------------------------------- |
| The code does not do what a criterion says               | Code: ask Kiro to redo the task          |
| The code does what the criterion says, and that is wrong | `requirements.md`, then design and tasks |
| The code works but is structured badly                   | `design.md`, then tasks                  |
| The code breaks a rule that applies to every feature     | Steering                                 |

Write down each case you hit and which row it was.

---

## Part 6: Verify Against the Spec

The tasks are all checked off. That says the agent finished, not that the game is right.

### Exercise 6.1: Play the acceptance criteria

Open `requirements.md` and the game side by side. Go through every acceptance criterion and try it by hand. Build a table:

| Criterion                 | Tested by hand | Automated test that covers it | Result |
| ------------------------- | -------------- | ----------------------------- | ------ |
| Occupied cell is rejected | yes            | `test_occupied_cell_rejected` | pass   |
|                           |                |                               |        |

Every criterion needs a named test. Where one is missing, do not write the test yourself - tell Kiro which criterion has no test and let it add one.

### Exercise 6.2: Compare with the vibe version

Open the scratch project from Part 1 and answer:

1. Which version would you rather hand to a colleague who has to add a feature next month? Why?
1. How long did each take? What did the extra time buy?
1. Which of the decisions in your Exercise 1.2 table can a newcomer now find without reading code?

---

## Part 7: Change the Spec, Not the Code

A spec earns its keep on the second change, not the first. The product owner now wants a computer opponent.

### Exercise 7.1: Add a requirement

Do **not** ask for code. Open the existing spec and ask in the spec session:

```txt
Add a requirement: at the start of a game the player chooses between
two human players and playing against the computer. The computer plays O
and never loses.
```

Review the new acceptance criteria the same way as in Part 3. Things to settle:

1. "Never loses" - is that testable as written? How would a test prove it?
1. Does the computer move immediately, or after a prompt?
1. If several moves are equally good, must the choice be the same every time? (Think about what your tests need.)

### Exercise 7.2: Follow the change through

After you approve the changed requirements, have Kiro update the design and the tasks. Then look at what changed:

```bash
$ git diff .kiro/specs
```

1. Did the design gain a new component, or was the opponent pushed into an existing one?
1. Did the rules module need to change at all? If the separation from Part 4 was real, it should hardly have moved.
1. Are the new tasks added to the list, with the finished ones left checked?
1. Is there a new correctness property? "For any sequence of human moves, the computer does not lose" is one - and a property-based test can check it against every possible game.

Run the new tasks, one at a time, and commit.

### Exercise 7.3: A change that is only words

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

Try hard to break your game first: paste a long line of input, press Ctrl-D at the prompt, enter ` 5 ` with spaces around it, enter `5.0`, choose to play again twenty times. If you find a real defect, use it.

If the game survives, plant one. Have a neighbor edit your code so that the anti-diagonal (cells 3, 5, 7) no longer counts as a win, without telling you which line they changed.

### Exercise 8.2: Write the bugfix spec

Start a new spec, choose **Bug** and describe only what you observe:

```txt
X has marks on cells 3, 5 and 7 and the game continues instead of
announcing that X won.
```

Review `bugfix.md`:

1. Is the current behavior stated precisely enough to reproduce?
1. Does the unchanged-behavior section list the other seven winning lines, the draw, and the rejection of occupied cells?
1. Does the design name a root cause, and not only a symptom?

Run the tasks. Check that a test now fails without the fix and passes with it.

**Question to answer:** a test for the anti-diagonal should have existed since Part 5. Did it? If the planted bug passed your test suite, which acceptance criterion or property was too weak to catch it? Fix that in the feature spec too.

---

## Part 9: Going Further (Optional)

1. **Quick Spec.** Start a third scratch project and build the same game with the Quick Spec workflow, which writes all three files in one pass without approval gates. Compare its `requirements.md` with the one you reviewed by hand. What did your reviews add?
1. **Design-First.** Start a spec with the Design-First workflow and give it a design decision as the input: "the board is a single integer bitmask per player". Look at how the requirements are derived from the design.
1. **A hook.** Add an agent hook under `.kiro/hooks/` that runs `python -m pytest -q` after every spec task. Now a task cannot finish quietly with red tests.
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
1. A `NOTES.md` with your tables from Exercises 1.2, 5.3 and 6.1 and your answers to the reflection questions
