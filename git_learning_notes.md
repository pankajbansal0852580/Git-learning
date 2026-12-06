# Git Learning Notes

Git is a distributed **Version Control Tool** used to track changes in source code during software development.

* **Course Source:** Edureka
* **Reference Video:** [Git and All About DevOps (YouTube)](https://www.youtube.com/watch?v=hQcFE0RD0cQ&t=3654s)

---

## Step 0: Prerequisites

* Installed Git on the system.

---

## Step 1: Create a Local Repository

1. Created a folder for the local Git repository on the `D:` drive.
2. Right-clicked inside the folder and opened **Git Bash**.
3. Initialized an empty Git repository:
   ```bash
   git init
   ```

---

## Step 2: Syncing Local and Remote Repositories

1. Added the remote repository as `origin`:
   ```bash
   git remote add origin <link_of_remote_repo>
   ```
2. Pulled existing files from the remote repository:
   ```bash
   git pull origin main
   ```

---

## Step 3: Making Changes

The **Index** (staging area) is the intermediate layer between the local project folder and the local repository. Files must be added to the index before committing them to the repository.

* **View files currently in the index and working directory:**
  ```bash
  git status
  ```
* **Add a specific file to the index:**
  ```bash
  git add <file-name>
  ```
  *(Use the `-A` flag — `git add -A` — to add all files at once.)*
* **Commit staged changes to the local repository:**
  ```bash
  git commit -m "commit message"
  ```
  *(Use the `-a` flag — `git commit -a -m "commit message"` — to commit all tracked files at once without explicitly running `git add`.)*
* **View all previous commit information:**
  ```bash
  git log
  ```

---

## Step 4: Parallel Processing Through Branches

A **branch** is a lightweight, movable pointer to a specific commit.

1. Create a new branch:
   ```bash
   git branch <branch-name>
   ```
2. Navigate to that branch:
   ```bash
   git checkout <branch-name>
   ```
3. Created a file in that branch, added it (`git add`), and committed it (`git commit`).
4. Moved back to the `main` branch (`git checkout main`) and observed that the local folder no longer shows those files since they exist in another branch.
5. Merged the other branch into `main` (while on the `main` branch) so those files show up again in the local folder:
   ```bash
   git merge <branch-name>
   ```

---

## Step 5: Pushing to a Remote Repository

### SSH Authentication Setup
1. Created an SSH key:
   ```bash
   ssh-keygen -t ed25519 -C <email-address>
   ```
2. Uploaded the generated public key to GitHub.
3. Added the private key to the SSH agent:
   ```bash
   ssh-add ~/.ssh/id_ed25519
   ```
4. Authenticated to GitHub:
   ```bash
   ssh -T git@github.com
   ```

### Pushing Branches
* **Push the first branch to the central repository** (this also creates a new branch on the central repository):
  ```bash
  git push origin firstbranch
  ```
* **Push the `main` branch:**
  1. Pull and merge unrelated histories:
     ```bash
     git pull origin main --allow-unrelated-histories
     ```
  2. Exit the Vim editor: press `ESC`, type `:wq`, and press `ENTER`.
  3. Push to `main`:
     ```bash
     git push origin main
     ```

---

## Step 6: Reverting Back to a Previous Commit

1. Copied the target `<commit-hash>` from the `git log` details.
2. Reverted back to the previous version of the file:
   ```bash
   git checkout <commit-hash> <file-name>
   ```
3. **Note:** Checking out an older version of a file does not automatically commit that change; pushing without committing would still upload the previously updated version rather than the reverted one.
4. To push the reverted version, commit it first:
   ```bash
   git commit -m "Revert <file-name> to previous version"
   git push origin main
   ```

> **And that's it! Congrats on learning to use Git!**

---

## Some Useful Git Commands

| Command | Description |
| :--- | :--- |
| `git init` | Initialize a new Git repository |
| `git clone URL` | Copy an existing remote repository locally |
| `git status` | Show working-tree and staging status |
| `git add file` | Stage a specific file |
| `git add .` | Stage changes in the current directory |
| `git commit -m "message"` | Save staged changes as a commit |
| `git log` | View commit history |
| `git log --oneline` | Compact commit history |
| `git diff` | View unstaged changes |
| `git diff --staged` | View staged changes |
| `git branch` | List local branches |
| `git switch branch` | Switch branches |
| `git switch -c branch` | Create and switch to a branch |
| `git merge branch` | Merge a branch into the current branch |
| `git fetch` | Download remote updates without integrating them |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Upload local commits to a remote |
| `git remote -v` | Display configured remote repositories |
| `git stash` | Temporarily save uncommitted changes |
| `git stash pop` | Reapply stashed changes and remove the stash entry |
| `git restore file` | Discard unstaged changes in a file |
| `git reset` | Move `HEAD` and optionally change staging |
| `git revert COMMIT` | Create a new commit that reverses an earlier commit |
| `git cherry-pick COMMIT` | Apply a particular commit onto the current branch |