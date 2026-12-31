# Collab

*Capstone for CS50's Web Programming with Python and JavaScript*

Collab is a web app for writing notes, sorting them into folders and sharing them. It is for students and small groups who want something simpler than Google Docs, the app that inspired it: plain text notes, folders inside folders, and sharing by email address.

- **Notes save themselves** a second after you stop typing.
- **Folders nest** as deep as you like.
- **Share** a note or folder with anyone who has an account.

![A folder holding a sub-folder and a note](../../docs/images/collab-folder.png)

## Using Collab

1. **Register** with a username, email and password. Others share with you through that email.
2. The home page shows the 10 most recently edited notes under **Personal** (yours) and **Collabs** (shared with you). Choose either heading to see everything in it.
3. In **Personal**, use **+ Folder** and **+ Note**. New ones start as "Untitled", so **Rename** them.
4. Open a note and type. The line above the text says when changes are saved. **View Mode** locks the note against accidental edits.
5. To share, choose **Share** on the note or folder in the list and enter the other person's email. They find it under **Collabs** and can edit shared notes. Only the owner can rename or delete from the list, or share.

![Editing a note](../../docs/images/collab-note.png)

### Known limits

- Notes and folders inside a shared folder are listed for the other person but don't open. Share those notes one by one for now.
- A shared note that sits in a folder appears on the other person's home page, but not in their **Collabs** list.
- **Share** on the page of an open note shows an error. Use **Share** in the list instead.
- Sharing with an email that has no account does nothing, without a message.

## Project Structure (Simplified)
```
root/
├── Capstone/
├── Collab/             # Core Django app
│   ├── migrations/
│   ├── static/Collab
│   │   ├── script/
│   │   └── style/
│   ├── templates/Collab
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── views.py
│   ├── tests.py
│   ├── models.py
│   └── urls.py
├── db.sqlite3
├── dockerfile
├── manage.py
├── README.md
└── requirements.txt
```

## Getting Started and Running the Application
You can run this app in two ways, with Docker or with pip. Run the commands in this `Capstone` folder.

### Running with Docker + uv
1. Install Docker or Docker Desktop
2. Start Docker Desktop
3. Build the container: 
```
docker build -t capstone .
```
4. Run the container: 
```
docker run -p 8000:8000 capstone
```
5. Visit the app at: http://localhost:8000

### Running with pip (manual setup)
1. With Python 3.10 or newer, create a virtual environment (optional but recommended):
```
python -m venv .venv
```
   Turn it on with `.venv\Scripts\activate` on Windows, or `source .venv/bin/activate` on macOS and Linux.
2. Install dependencies: 
```
pip install -r requirements.txt
```
3. Set up the database and start the server: 
```
python manage.py migrate
python manage.py runserver
```
4. Visit: http://localhost:8000

## Endpoints
Below are the key routes exposed by the application:

### Authentication
- `login/` - Log in
- `logout/` - Log out
- `register/` - Create a new account

### Folder & Notes Navigation
- `/` - Index, the home page, with the 10 most recently edited notes from Personal and from Collabs
- `notes/` - Personal Notes, notes that are owned by the user
- `collabs/` - Collab Notes, notes that are shared with the user
- `add_note/` - Create a new note in the current folder
- `notes/<int:note_id>/` - View and Edit a note
- `notes/<int:note_id>/autosave/` - Save the title and content. Called 1 second after the user stops typing
- `notes/<int:note_id>/delete/` - Delete note
- `notes/<int:note_id>/rename/` - Rename note
- `notes/<int:note_id>/share/` - Share note via email
- `add_folder/` - Create a new folder in the current folder
- `folders/<int:folder_id>/` - View the notes and folders in a folder
- `folders/<int:folder_id>/delete/` - Delete folder
- `folders/<int:folder_id>/rename/` - Rename folder
- `folders/<int:folder_id>/share/` - Share folder via email

## Data model

```mermaid
erDiagram
    User ||--o{ Folder : owns
    User ||--o{ Note : owns
    Folder |o--o{ Folder : contains
    Folder |o--o{ Note : contains
    Folder ||--o{ Shared_Folder : "is shared by"
    Note ||--o{ Shared_Note : "is shared by"
    Shared_Folder }o--|| User : with
    Shared_Note }o--|| User : with
```

A folder's `parent` is another folder, or empty at the top level. Deleting a folder deletes everything inside it. Each share is one row linking a note or folder to one person.

## Templates
Below are the HTML files and their contents

- `layout.html` - Basic structure for all the other pages
- `login.html` - Login and register page (login.css, login.js)
- `index.html` - The home page, which displays the 10 most recently edited notes from Personal and Collabs (index.css)
- `folder.html` - The folder view, containing all the notes and nested folders in that specific folder. (folder.css, folder.js)
- `note.html` - The note view, containing the content and note title of the note (note.css, note.js)


## Distinctiveness and Complexity

Apart from having a different concept from the rest (neither a social network nor an e-commerce site), here is what sets it apart:

#### Nested Folder/File Structure
- Users can create folders inside folders, and notes inside any folder, creating a full tree structure. This proved to be a greater challenge while creating the models.

#### Shareable Notes and Folders
- You can share individual notes or entire folders.
- Each share is stored separately, so an owner can share one note without the rest of its folder.

#### Docker + uv Integration
- Docker allows you to containerize the entire application, ensuring it runs identically in any environment.
- `uv` is a next-gen Python package manager that installs faster and resolves dependencies more reliably than `pip`.
- Retained `requirements.txt` (instead of `pyproject.toml`) to comply with course requirements, though `uv` natively supports TOML.

## Future Improvements
Here are features planned for the next iteration:

- **Whole-folder Sharing**: Give access to everything inside a shared folder.
- **Move Notes and Folders**: Relocate notes and folders with drag-and-drop or context menus.
- **Permission Types**: Share as view-only, comment-only, or full edit.
- **RAG (Retrieval-Augmented Generation) Summarizer**: A planned AI assistant to help summarize or explain notes using NLP. 

### Why Docker and uv?

This project was first going to be a notes co-pilot. Docker and `uv` were chosen to handle large dependencies such as `transformers`, but running a model on local hardware was impractical. Hosting the model and app on a cloud server would make the assistant possible later.
