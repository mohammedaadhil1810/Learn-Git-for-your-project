# Lesson 11: Learn Git for your project

## Installing Git on Windows 11
1. Download Git from the official site: https://git-scm.com/downloads
2. Run the installer and keep the default options unless you have a reason to change them.
3. Open a new terminal (PowerShell or Command Prompt).
4. Check the installation:
   ```
   git --version
   ```
5. Set your name and email:
   ```
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

Git version installed: (add the version number from step 4)

## Screenshot
See `screenshots/` for the output of `git --version`.

## Basic workflow used
- `git init` to start the repo
- `git add .` and `git commit -m "Short message"` to save changes
- `git push` to send commits to GitHub

## .gitignore
A Flutter `.gitignore` is included. The `build/` folder and other generated folders are not committed.

## Problems I faced
(Describe any errors you hit and how you fixed them.)
