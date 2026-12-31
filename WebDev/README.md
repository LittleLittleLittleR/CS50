# Web projects

Projects for [CS50's Web Programming with Python and JavaScript](https://cs50.harvard.edu/web/). Each folder is a separate app with its own database, so you can run any one without the others.

| Folder | App | Built with |
| --- | --- | --- |
| `P0/search` | [Search](#search) | HTML, CSS |
| `P1/wiki` | [Wiki](#wiki) | Django, Markdown files |
| `P2/commerce` | [Commerce](#commerce) | Django, SQLite |
| `P3/mail` | [Mail](#mail) | Django JSON API, JavaScript |
| `P4/network` | [Network](#network) | Django, JavaScript |
| `Capstone` | [Collab](Capstone/README.md) | Django, JavaScript, Docker |

## Run an app

You need Python 3.10 or newer. One virtual environment, made in this `WebDev` folder, works for every app:

```
python -m venv .venv
```

Turn it on with `.venv\Scripts\activate` on Windows, or `source .venv/bin/activate` on macOS and Linux. Then install the two packages the apps need:

```
pip install "Django>=5.2,<5.3" markdown2
```

Go into the app's folder (the one holding `manage.py`) and start it:

```
cd P4/network
python manage.py migrate
python manage.py runserver
```

Open http://localhost:8000. Stop the server with Ctrl+C before starting another app.

- **Search** needs none of this. Open `P0/search/index.html` in a browser.
- **To start with an empty database**, delete `db.sqlite3` in the app's folder and run `python manage.py migrate` again.
- **To use the admin site**, run `python manage.py createsuperuser`, then sign in at http://localhost:8000/admin/.
- **Git lists `db.sqlite3` as changed** once you use an app. Leave it out of your commits.
- **Warnings about `DEFAULT_AUTO_FIELD`** in Commerce and Mail are harmless.

## How the apps are laid out

They all follow the usual Django structure:

| File | Job |
| --- | --- |
| `<project>/settings.py` | Settings, including the database |
| `<app>/urls.py` | Which address runs which view |
| `<app>/views.py` | What each page or request does |
| `<app>/models.py` | The database tables |
| `<app>/templates/`, `<app>/static/` | HTML pages, and CSS and JavaScript |

To follow a feature, start at its line in `urls.py`, open that view, then the template it renders. There are no automated tests yet: check a change by running `python manage.py check` and trying the feature in the browser.

## Search

A front page for Google Search with three pages: web search, image search and advanced search. Each one is a plain HTML form that sends its fields to Google, with no code of its own.

## Wiki

An encyclopedia that anyone using the site can add to. Entries are Markdown files in `P1/wiki/entries`, not database rows, and `markdown2` turns them into web pages.

- **Read:** choose an entry on the home page, or go to `/wiki/<title>`.
- **Search:** an exact title opens that entry. Part of a title lists every match.
- **Write:** use **Create New Page**, or **Edit Page** at the bottom of an entry. A title that already exists is refused. The edit box drops blank lines and indentation, so put them back before saving.
- **Random Page** opens any entry.

![A wiki entry, with search and links in the sidebar](../docs/images/wiki.png)

## Commerce

An auction site. Anyone can browse; you need an account to sell, bid, comment or keep a watchlist.

1. **Sell:** choose **Create Listings** and enter a title, description and starting price. A picture link and category are optional.
2. **Bid:** open a listing and enter an amount. The first bid must be at least the starting price, and later ones can't be below the highest bid.
3. **Finish:** the seller chooses **Close Auction**, and the highest bidder sees that they won.

Categories come from the admin site: add them there under **Categorys**, and they appear in the listing form.

![An auction listing with its price, bid box and comments](../docs/images/commerce.png)

```mermaid
erDiagram
    User ||--o{ Auction : lists
    User ||--o{ Bid : places
    User ||--o{ Comment : writes
    User ||--o{ Watchlist : keeps
    Category |o--o{ Auction : groups
    Auction ||--o{ Bid : receives
    Auction ||--o{ Comment : has
    Auction ||--o{ Watchlist : "is on"
```

## Mail

An email client where the page never reloads to move between mailboxes. Mail stays inside the app: it goes only to people registered on the same server, and no real email is sent.

To try it, register two accounts with made-up addresses, such as `alice@example.com` and `ben@example.com`. Send from one, then sign in as the other to read, reply and archive. Unread mail is white and read mail is grey. Separate several recipients with commas.

![The inbox, with one read and two unread emails](../docs/images/mail.png)

`mail/static/mail/inbox.js` draws every view from this API:

| Request | What it does |
| --- | --- |
| `GET /emails/<mailbox>` | Lists `inbox`, `sent` or `archive`, newest first |
| `GET /emails/<id>` | Returns one email |
| `POST /emails` | Sends an email (`recipients`, `subject`, `body`) |
| `PUT /emails/<id>` | Changes `read` or `archived` |

Sending saves one copy for the sender and one for each recipient, so each person can read and archive their own.

If an address isn't registered, the email isn't sent, but the page doesn't say so yet. Check the **Sent** mailbox.

## Network

A small social network for short text posts. Anyone can read; you need an account to take part.

- **All Posts** shows everyone's posts, newest first, ten to a page.
- **New Post** publishes a post. **edit** changes one of yours in place.
- **like** adds or removes your like.
- Choose a name to open that **profile**, with its posts, follower counts and a **Follow** button.
- **Following** shows posts from the people you follow. If you follow nobody, it shows everyone's.

![The feed, with a liked post and an editable one](../docs/images/network.png)

Editing, likes, follows and page changes use `fetch` in `network/static/network/js`, so the page doesn't reload. Comments have a database table but no screen yet.

## Collab

The capstone, a notes app with folders and sharing. It has [its own README](Capstone/README.md).
