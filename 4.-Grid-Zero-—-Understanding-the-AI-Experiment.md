STRATUM-83 learning guide · Game 01 · Java 21 · Offline**  
> **Topic:** Classical artificial intelligence, Minimax, alpha-beta pruning, random play, and reproducible experiments.

## What will you learn?

After reading this page, you should be able to explain:

- Why Tic-Tac-Toe is a useful introduction to game-playing AI.
- What a **perfect Minimax** player does and why it cannot be defeated at Tic-Tac-Toe.
- How a **random-move** opponent differs from a strategic opponent.
- Why **alpha-beta pruning** can make a search faster without changing its result.
- How STRATUM-83 runs **200 reproducible games** and what the reported results mean.

**No generative AI or cloud services are involved.** These algorithms run locally in ordinary Java code.

## 1. Grid Zero: the rules

Grid Zero is the familiar three-by-three game of Tic-Tac-Toe:

- Two players, **X** and **O**, take turns placing marks in empty squares.
- **X moves first**.
- Three matching marks in a row, column, or diagonal win.
- If the board fills without a winner, the game is a **draw**.

A simple game is ideal for learning because a computer can examine all relevant continuations rather than guessing the next move.

## 2. What does “perfect Minimax” mean?

**Minimax** is a classical search algorithm for two-player, turn-based, adversarial games. It assumes that the opponent will make the best available response and chooses a move that secures the best possible outcome against that response.

For each candidate move, the algorithm:

1. Makes the move on a **copy** of the board.
2. Explores what the opponent could do next.
3. Continues through the possible moves until the game reaches a win, loss, or draw.
4. Scores those finished positions.
5. Works backward through the game tree: the computer chooses the best score on its turn; the opponent is assumed to choose the worst score for the computer on their turn.
6. Plays the move with the strongest guaranteed result.

### Example: win immediately

Here X can win on the top row:

```text
 X | X | .
---+---+---
 O | O | .
---+---+---
 . | . | .
```

Placing **X in the top-right square** immediately wins. Minimax recognizes this outcome when it examines the available moves.

### How STRATUM-83 scores completed games

The current Java implementation uses these scores, where `depth` is the search depth:

| Result from the computer's viewpoint | Score |
| --- | --- |
| Computer wins | `10 - depth` |
| Draw | `0` |
| Computer loses | `depth - 10` |

This favors **faster victories** and, when defeat cannot be avoided, **later defeats**. A correctly implemented full-search Minimax player cannot lose at Tic-Tac-Toe. Against another perfect player, the game ends in a draw.

“Perfect” does **not** mean that the program learns, has human-like intelligence, or always wins. It means the strategy is **optimal for the known game rules**.

## 3. What is alpha-beta pruning?

Searching every continuation is manageable for Tic-Tac-Toe, but many games have enormous game trees.

**Alpha-beta pruning** improves Minimax by skipping branches that cannot change the chosen move. As the algorithm searches, it tracks bounds on how good or bad an alternative could be. If a branch is already guaranteed to be irrelevant, it stops exploring that branch.

The important point is that alpha-beta pruning changes **how much work** is necessary, not **which game outcome** is optimal.

In STRATUM-83, this logic is implemented by the `alpha`, `beta`, and `if (beta <= alpha) break;` statements in [`MinimaxPlayer.java`](https://github.com/elisseosmav/stratum-83/blob/main/src/main/java/org/stratum83/game/MinimaxPlayer.java).

## 4. What are random moves?

The random opponent **does not evaluate positions** or attempt to predict the computer's move. On each turn it:

1. Gets the list of currently **legal, empty squares**.
2. Draws a random index from that list.
3. Plays the selected move.

All legal options have equal selection probability at that turn. A random player can still make a strong move by coincidence, but it does not consistently block threats or exploit winning opportunities.

In Java, the key expression is:

```java
List<Move> options = game.availableMoves();
Move move = options.get(random.nextInt(options.size()));
```

The actual code is in [`ExperimentRunner.java`](https://github.com/elisseosmav/stratum-83/blob/main/src/main/java/org/stratum83/research/ExperimentRunner.java).

## 5. How the STRATUM-83 AI Experiment works

From the terminal, select **AI EXPERIMENT** (or enter `EXPERIMENT`) and run the experiment.

The current version:

| Setting | Value |
| --- | --- |
| Game | Grid Zero (Tic-Tac-Toe) |
| Computer strategy | Perfect Minimax with alpha-beta pruning |
| Opponent strategy | Uniformly random legal move |
| Number of games | **200** |
| Random seed | **1983** |
| Who starts | X always starts; Minimax plays X in even-indexed games and O in odd-indexed games |
| Execution | Entirely local Java, no Internet or LLM |

This gives **100 games with Minimax moving first** and **100 with the random opponent moving first**.

The program creates a new board for each game, lets the two strategies alternate moves until the result is final, and counts **Minimax wins, draws, and losses**.

### Understanding the report

```text
GAMES:            200
MINIMAX WINS:     ...
DRAWS:            ...
MINIMAX LOSSES:   0
SEED:             1983
```

The dots above are placeholders, **not measured results**. The number of wins and draws must be read from the program's actual output.

The three outcome counts must add up to 200. Minimax should record **zero losses** if its implementation and game rules are correct. A draw is not a failure: when the opponent happens to choose moves consistent with perfect play, even Minimax cannot force a win.

## 6. Why use a random seed?

A **seed** initializes a pseudorandom number generator. STRATUM-83 uses Java's `Random` with seed `1983`.

Running the same version of the program with the same seed, number of games, and algorithm should reproduce the same sequence of random choices and the same result counts. This is important for **repeatable experiments and debugging**.

A seed does not make the random opponent intelligent. It simply makes its behavior reproducible.

## 7. Classical AI versus generative AI

| Minimax in STRATUM-83 | A large language model (LLM) |
| --- | --- |
| Explores game states using exact game rules | Generates responses from learned statistical patterns |
| Needs no training for this game | Requires a trained model |
| Can guarantee optimal Tic-Tac-Toe play when implemented correctly | Does not inherently guarantee optimal moves |
| Runs locally with minimal resources | May require substantial computation or cloud services |
| Decisions can be traced through its search | Explanations may not reveal the full decision process |

Both fall under the broad umbrella of AI, but they solve problems in very different ways.

## 8. Try it yourself

1. Play `PLAY` against Minimax. Can you win?
2. Play `DUEL` with another human. Can you identify a move that immediately blocks a win?
3. Run `EXPERIMENT` twice. Are the counts identical?
4. Inspect `MinimaxPlayer.java`. What happens when a position is a draw?
5. Inspect `ExperimentRunner.java`. Why does it alternate Minimax between X and O?

### Suggested future research

- Compare Minimax against a **heuristic opponent** that blocks immediate threats but does not search the full tree.
- Measure **nodes visited** by Minimax with and without alpha-beta pruning.
- Compare results across multiple random seeds rather than drawing conclusions from one experiment.
- Record runtime carefully; short runs are sensitive to JVM warm-up and measurement noise.

These are **ideas for future work**, not features already implemented in v0.1. See [Issue #7 — Minimax experiments](https://github.com/elisseosmav/stratum-83/issues/7).

## 9. Explore the source code

- [`GridZeroGame.java`](https://github.com/elisseosmav/stratum-83/blob/main/src/main/java/org/stratum83/game/GridZeroGame.java) — board state and rules.
- [`MinimaxPlayer.java`](https://github.com/elisseosmav/stratum-83/blob/main/src/main/java/org/stratum83/game/MinimaxPlayer.java) — search and alpha-beta pruning.
- [`ExperimentRunner.java`](https://github.com/elisseosmav/stratum-83/blob/main/src/main/java/org/stratum83/research/ExperimentRunner.java) — automatic competition and result counting.
- [`ExperimentResult.java`](https://github.com/elisseosmav/stratum-83/blob/main/src/main/java/org/stratum83/research/ExperimentResult.java) — result record.

---

**Educational note:** STRATUM-83 is a non-commercial software engineering R&D project. Its purpose is to make the algorithms behind games and experiments observable, understandable, and reproducible. No AWS account or external AI API is required.
