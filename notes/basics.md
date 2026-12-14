# Command Line Basics

- To learn about any command, just write **command name --help** or **man command name** in the shell.
- **".."** refers to the previous directory and **"."** refers to current directory.


- **$** indicates that terminal is ready to recieve a command 
- **mkdir** is used to create folders
- **ls** is used to list all the contents in the folder
    - **ls -F** returns the list of content with a  /(for directory), @(for links) and *(for exe files).
- **cd** returns into home directory from wherever you're.
    - **cd -** takes you to the prebviously visited directory.
- **pwd** prints the current directory.
- **nano <file_name>** can be used to create and read text files from shell, iot opens the contents in the shell\
- **touch** creates the file but doesn't open it
- **rm** is used to delete files **rm -r** can delete empty directories, **rmdir** can delete any directory.
    - use **rm -i** when you want the shell to prompt for confirmation before deletion, cause it does not have a bin.
- **mv <thesis/draft.txt> <thesis/quotes.txt>** renames draft.txt to quotes.txt
    - **mv draft.txt ../content** moves draft.txt to the directory content which is in the parent directory of thesis.txt
- **cp draft.txt thesis/quotatio.txt** copies contents of draft.txt to quotatio.txt file in the thesis directory.
    - **cp -r thesis thesis-backup** copies all the content of thesis to thesis-backup.
    - **cp quotes.txt thesis** creates a copy of quotes.txt in the thesis directory.

# GIT and GIThub Basics
- For more idea baout GIT's working: [GIT Official Book](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

This is a reference list of the most commonly used Git commands:

- Commands related to a remote repository:
  - `git clone git@github.com:USER-NAME/REPOSITORY-NAME.git`
  - `git push` or `git push origin main` (Both accomplish the same goal in this context)
- Commands related to the workflow:
  - `git add .`
  - `git commit -m "A message describing what you have done to make this snapshot different"`
- Commands related to checking status or log history
  - `git status`
  - `git log`

The basic Git syntax is `program | action | destination`.

For example,

- `git add .` is read as `git | add | .`, where the period represents everything in the current directory;
- `git commit -m "message"` is read as `git | commit -m | "message"`; and
- `git status` is read as `git | status | (no destination)`.

Flow to edit your repo:
    add --> commit --> push