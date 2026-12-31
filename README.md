# CS50 projects

My project work for two Harvard CS50 courses:

- **[Web Programming with Python and JavaScript](https://cs50.harvard.edu/web/)**: five Django web apps and a search page, ending with **Collab**, a note-taking app of my own design.
- **[Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/)**: twelve small programs, from puzzle solvers to neural networks.

Browse it to see how each idea works in a small, complete program, or run any project on your own computer.

![A folder in Collab, holding a sub-folder and a note](docs/images/collab-folder.png)

## Web projects

Setup and a short guide to each app are in the **[WebDev guide](WebDev/README.md)**.

| Project | What it is | What it shows |
| --- | --- | --- |
| [Collab](WebDev/Capstone/README.md) (capstone) | Notes in nested folders, saved as you type and shared by email | My own data model, autosave, Docker |
| [Network](WebDev/README.md#network) | A small social network | Follows, likes, editing and paging without reloading |
| [Mail](WebDev/README.md#mail) | An email client in one page | JavaScript talking to a JSON API |
| [Commerce](WebDev/README.md#commerce) | An auction site | Related database tables, forms, sign-in |
| [Wiki](WebDev/README.md#wiki) | An encyclopedia written in Markdown | Django views, templates and file storage |
| [Search](WebDev/README.md#search) | A front page for Google Search | HTML and CSS only |

## AI projects

What each program does and how to run it is in the **[AI guide](AI/README.md)**.

| Topic | Projects |
| --- | --- |
| Search | Maze solver, Tic-Tac-Toe |
| Logic | Knights and Knaves, Minesweeper |
| Probability | PageRank, Heredity |
| Optimisation | Crossword |
| Learning | Shopping, Nim |
| Neural networks | Traffic signs |
| Language | Sentence parser, BERT attention |

## Quick start

You need [Python](https://www.python.org/downloads/) 3.10 or newer and Git. This starts Collab:

```
git clone https://github.com/LittleLittleLittleR/CS50.git
cd CS50/WebDev/Capstone
python -m venv .venv
```

Turn on the virtual environment with `.venv\Scripts\activate` on Windows, or `source .venv/bin/activate` on macOS and Linux. Then:

```
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open http://localhost:8000 and choose **Register** to make an account.

These are learning projects with development settings, so run them on your own computer rather than on a public server.

## Credits

The project briefs, starter code and sample data come from the CS50 courses. Collab is my own idea. If you are taking either course, follow its [academic honesty](https://cs50.harvard.edu/web/honesty/) rules before reading the solutions.
