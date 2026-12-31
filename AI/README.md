# AI projects

Projects for [CS50's Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/). Each folder is one program that shows one idea. The course supplied the starter code and data; the solutions are mine, except for the maze solver, which is a course example.

## Set up

You need Python 3.10 or newer. In this `AI` folder:

```
python -m venv .venv
```

Turn it on with `.venv\Scripts\activate` on Windows, or `source .venv/bin/activate` on macOS and Linux. Then:

```
pip install pygame pillow scikit-learn nltk
```

The two TensorFlow projects need [more packages](#tensorflow-projects). **Run each program from inside its own folder**, because it looks for its data and fonts there.

## Projects

| Folder | What it does | Idea | Run |
| --- | --- | --- | --- |
| `P0/src0/src0` | Finds a way through a text maze and draws it as `maze.png` | Depth-first search | `python maze.py maze2.txt` |
| `P0/tictactoe` | Plays Tic-Tac-Toe without ever losing | Minimax | `python runner.py` |
| `P1/knights` | Works out who lies and who tells the truth | Propositional logic | `python puzzle.py` |
| `P1/minesweeper` | Plays Minesweeper, or lets you play | Inference from known facts | `python runner.py` |
| `P2/pagerank` | Ranks linked web pages, by sampling and by formula | Markov chains | `python pagerank.py corpus0` |
| `P2/heredity` | Estimates who in a family carries a gene | Bayesian networks | `python heredity.py data/family0.csv` |
| `P3/crossword` | Fills a crossword grid from a word list ([not working yet](#known-problems)) | Constraint satisfaction | `python generate.py data/structure1.txt data/words1.txt` |
| `P4/shopping` | Predicts whether a visitor will buy | Nearest neighbour | `python shopping.py shopping.csv` |
| `P4/nim` | Learns Nim by playing itself ([not working yet](#known-problems)) | Q-learning | `python play.py` |
| `P5/traffic` | Recognises 43 kinds of traffic sign | Convolutional neural network | [See below](#tensorflow-projects) |
| `P6/parser` | Breaks a sentence into its grammar and noun phrases | Context-free grammar | `python parser.py sentences/1.txt` |
| `P6/attention` | Guesses a hidden word and draws what the model looked at | BERT, attention | [See below](#tensorflow-projects) |

Other inputs to try are in the same folders: `maze1.txt` to `maze3.txt`, `corpus0` to `corpus2`, `family0.csv` to `family2.csv`, and `sentences/1.txt` to `10.txt`.

The parser needs one download first:

```
python -m nltk.downloader punkt_tab
```

### Reading the results

- **Shopping** splits the data at random, so results vary. One run got 4,059 of 4,932 visits right. It spotted 39% of the buyers and 90% of the visitors who didn't buy.
- **PageRank** prints two sets of ranks that should be close to each other.
- **Heredity** prints, for each person, the chance of having 0, 1 or 2 copies of the gene, and of showing the trait.

## TensorFlow projects

These use Python 3.12 and a separate virtual environment, because they need particular versions:

```
pip install tensorflow tf-keras "transformers<5" "numpy<2.4" opencv-python scikit-learn pillow
```

**Traffic** needs the course's sign pictures, which are too large to keep here. Download `gtsrb.zip` from the [project page](https://cs50.harvard.edu/ai/projects/5/traffic/) and unzip it in `P5/traffic`. The second argument is optional and saves the trained model:

```
python traffic.py gtsrb model.keras
```

**Attention** downloads the `bert-base-uncased` model on its first run. Start it with `python mask.py`, then type a sentence containing `[MASK]`, such as `We turned down a narrow lane and passed through a small [MASK].` It prints three guesses and saves 144 pictures, one for each attention head. The written analysis in `analysis.md` isn't done yet.

## Known problems

- **Crossword** always prints "No solution.", even when there is one.
- **Nim** stops with an error during training.
- **Degrees**, the first course project, isn't in this repository. `P0/degrees` holds only an empty link.
