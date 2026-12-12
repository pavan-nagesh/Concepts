# Git & GitHub – Complete Notes

A complete guide to understanding Version Control Systems, Git, GitHub, and professional project management — from beginner to advanced.

---

# 1. Introduction to Version Control

## 1.1 What is Version Control?

Version Control is a system that tracks changes made to files over time.

It helps developers:
- Track changes in source code.
- Restore previous versions.
- Work with multiple developers.
- Identify who changed what and when.
- Maintain different versions of a project.
- Collaborate without overwriting each other's work.

**Example:**

Suppose you are developing a college canteen application.

You make these changes:

```text
Version 1 – Create login page
Version 2 – Add student registration
Version 3 – Add food menu
Version 4 – Add shopping cart
Version 5 – Add payment functionality
```

If the payment functionality breaks the application, version control helps you inspect changes and return to a working version.

## 1.2 Why Do We Need Version Control?

Without version control:

- Multiple copies of project files.
- Difficult to identify changes.
- No proper collaboration.
- Accidental deletion of important code.
- Difficult to maintain project history.

With version control:

- Organized development.
- Complete change history.
- Easy collaboration.
- Branch-based development.
- Backup and recovery.
- Better project management.

## 1.3 Types of Version Control Systems

```text
VERSION CONTROL SYSTEM
|
+-- 1. Local Version Control System
|
+-- 2. Centralized Version Control System (CVCS)
|
+-- 3. Distributed Version Control System (DVCS)
```

### A. Local Version Control System

Stores different versions of files on a local computer.

Example: A simple local version-tracking database.

Limitation: Collaboration and centralized sharing are difficult.

### B. Centralized Version Control System (CVCS)

Uses a central server to store project versions.

Examples:
- Apache Subversion (SVN)
- Perforce (Helix Core)

Developers connect to the central server to access and update files.

### C. Distributed Version Control System (DVCS)

Every developer has a complete local copy of the repository and its history.

Examples:
- Git
- Mercurial

Advantages:
- Work offline.
- Faster local operations.
- Multiple branches.
- Better collaboration.
- No single central server is required for local version history.

**Important:** Git is a distributed version control system.

---

# 2. Introduction to Git

## 2.1 What is Git?

Git is a free, open-source, distributed version control system used to track changes in source code and manage software development.

It was originally created by Linus Torvalds in 2005.

Git helps developers manage project history, collaborate, create branches, and maintain different versions of software.

## 2.2 Features of Git

- Distributed version control.
- Fast performance.
- Branching and merging.
- Offline development.
- Change tracking.
- Data integrity.
- Collaboration support.
- Commit history.
- Multiple development workflows.

## 2.3 Git vs GitHub

| Git | GitHub |
|---|---|
| Version control system | Cloud-based development platform |
| Installed locally | Accessed through the internet |
| Tracks file changes | Hosts Git repositories |
| Works offline | Online collaboration platform |
| Manages branches and commits | Provides Pull Requests and Issues |
| Command-line tool | Web interface and development tools |

**Remember:** Git and GitHub are not the same thing. Git manages versions; GitHub provides hosting and collaboration features built around Git.

## 2.4 Git Architecture

```text
                 GIT ARCHITECTURE
                        |
          +-------------+-------------+
          |             |             |
       Working       Staging        Local
       Directory      Area        Repository
          |             |             |
       Edit files    git add      git commit
          |             |             |
          +-------------+-------------+
                        |
                  Remote Repository
                        |
                      GitHub
```

### Main Components

**1. Working Directory**

The folder where you create, edit, and delete project files.

**2. Staging Area**

A temporary preparation area where you select changes to include in the next commit.

**3. Local Repository**

Stores committed changes and project history on your computer.

**4. Remote Repository**

A repository hosted on a remote server, such as GitHub.

---

# 3. Git Installation and Configuration

## 3.1 Install Git

Download Git from:

https://git-scm.com/

For Windows:
1. Download Git for Windows.
2. Run the installer.
3. Follow the installation steps.
4. Open Git Bash or VS Code terminal.
5. Verify the installation.

```bash
git --version
```

## 3.2 Configure Git Identity

Set your username:

```bash
git config --global user.name "Your Name"
```

Set your email:

```bash
git config --global user.email "your@email.com"
```

Check configuration:

```bash
git config --list
```

Open Git configuration:

```bash
git config --global --edit
```

### Configuration Levels

| Level | Scope |
|---|---|
| `--system` | Entire computer |
| `--global` | Current operating system user |
| `--local` | Current repository |

Local configuration overrides global configuration, which overrides system configuration.

---

# 4. Creating a Git Repository

## 4.1 What is a Repository?

A repository (repo) is a storage location that contains project files and their version history.

Types:

- Local repository.
- Remote repository.

## 4.2 Initialize a Repository

Navigate to your project folder:

```bash
cd my-project
```

Initialize Git:

```bash
git init
```

This creates a hidden `.git` directory that stores repository metadata and history.

Check repository status:

```bash
git status
```

## 4.3 Clone an Existing Repository

Cloning downloads a remote repository to your computer.

```bash
git clone https://github.com/username/project.git
```

Clone into a specific folder:

```bash
git clone https://github.com/username/project.git my-folder
```

## 4.4 Git Status

```bash
git status
```

Shows:
- Modified files.
- Untracked files.
- Staged files.
- Current branch.
- Pending changes.

---

# 5. Git File Lifecycle

Understanding the file lifecycle is one of the most important Git concepts.

```text
             UNTRACKED
                 |
              git add
                 |
              STAGED
                 |
             git commit
                 |
              COMMITTED
                 |
             git modify
                 |
              MODIFIED
                 |
              git add
                 |
              STAGED
                 |
             git commit
                 |
              COMMITTED
```

### File States

**1. Untracked**

A new file that Git is not tracking.

**2. Modified**

A tracked file has been changed after its last commit.

**3. Staged**

Changes have been selected for the next commit.

**4. Committed**

Changes have been saved as a commit in the local repository.

---

# 6. Basic Git Commands

## 6.1 Add Files

Add a particular file:

```bash
git add index.html
```

Add multiple files:

```bash
git add index.html style.css
```

Add all changes:

```bash
git add .
```

## 6.2 Commit Changes

A commit records staged changes in repository history.

```bash
git commit -m "Add login page"
```

A good commit message should describe what changed.

Examples:

```bash
git commit -m "Add student registration"
git commit -m "Fix login validation"
git commit -m "Update canteen menu UI"
git commit -m "Improve API error handling"
```

## 6.3 View Commit History

```bash
git log
```

Compact history:

```bash
git log --oneline
```

Graphical history:

```bash
git log --oneline --graph --all
```

## 6.4 Compare Changes

```bash
git diff
```

Compare staged changes:

```bash
git diff --staged
```

Compare two commits:

```bash
git diff commit1 commit2
```

## 6.5 Remove Files

Remove a tracked file:

```bash
git rm filename
```

Remove a file from Git tracking but keep it locally:

```bash
git rm --cached filename
```

## 6.6 Rename Files

```bash
git mv old-name.txt new-name.txt
```

## 6.7 Undo Changes

Discard unstaged changes to a file:

```bash
git restore filename
```

Unstage a file:

```bash
git restore --staged filename
```

Restore all unstaged changes:

```bash
git restore .
```

**Warning:** Restoring changes can permanently discard uncommitted work.

---

# 7. Understanding Git Commits

## 7.1 What is a Commit?

A commit is a saved snapshot of the tracked project content at a particular point in time.

Each commit contains:
- Commit hash.
- Author information.
- Commit date.
- Commit message.
- Parent commit reference.
- Project snapshot.

## 7.2 Commit Hash

Every commit has a unique SHA-1 identifier.

Example:

```text
a8f31c7d92...
```

Git uses commit hashes to identify individual commits.

## 7.3 Good Commit Practices

Use meaningful commit messages.

Recommended format:

```text
<type>: <description>
```

Examples:

```text
feat: add student login
fix: resolve cart calculation issue
docs: update project README
refactor: simplify order service
test: add login integration tests
style: improve navigation layout
chore: update dependencies
```

Avoid:

```text
update
changes
final
new
done
```

## 7.4 Amend a Commit

Modify the most recent commit:

```bash
git commit --amend
```

Change the last commit message:

```bash
git commit --amend -m "Improve student login"
```

Only amend commits that have not been shared with others, unless you understand the consequences of rewriting shared history.

---

# 8. Git Branching

## 8.1 What is a Branch?

A branch is an independent development line that allows developers to work on features or fixes without directly changing another branch.

Example:

```text
                  main
                    |
                 Commit A
                    |
                 Commit B
                    |
          +---------+---------+
          |                   |
       feature-login       feature-cart
          |                   |
       Commit C             Commit D
          |                   |
       Commit E             Commit F
          |                   |
          +---------+---------+
                    |
                   Merge
                    |
                   main
```

## 8.2 Why Use Branches?

- Develop new features separately.
- Fix bugs without disturbing stable code.
- Support multiple developers.
- Review code before merging.
- Test new functionality.
- Maintain production stability.

## 8.3 Branch Commands

View branches:

```bash
git branch
```

Create a branch:

```bash
git branch feature-login
```

Switch branches:

```bash
git switch feature-login
```

Create and switch:

```bash
git switch -c feature-payment
```

Delete a merged branch:

```bash
git branch -d feature-login
```

Force-delete a branch:

```bash
git branch -D feature-login
```

Rename a branch:

```bash
git branch -m old-name new-name
```

## 8.4 Main and Development Branches

Common branches:

| Branch | Purpose |
|---|---|
| `main` | Stable production-ready code |
| `develop` | Integration of upcoming changes |
| `feature/*` | New features |
| `bugfix/*` | Bug fixes |
| `hotfix/*` | Urgent production fixes |
| `release/*` | Release preparation |

Not every project needs all these branches. Small projects can work with `main` and short-lived feature branches.

## 8.5 Branch Naming Convention

```text
feature/student-login
feature/payment-integration
bugfix/cart-total
hotfix/security-patch
release/v1.0.0
docs/update-readme
```

---

# 9. Git Merging

## 9.1 What is Merge?

Merging combines changes from one branch into another.

Example:

```bash
git switch main
git merge feature-login
```

This merges the feature branch into main.

## 9.2 Types of Merge

### A. Fast-Forward Merge

Occurs when the target branch has not moved forward since the feature branch was created.

### B. Three-Way Merge

Combines changes using the common ancestor of two branches.

### C. Squash Merge

Combines all changes from a branch into one commit.

Example:

```bash
git merge --squash feature-login
git commit -m "Add student login"
```

## 9.3 Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes.

Example:

Two developers modify the same lines of a file.

Git may show:

```text
<<<<<<< HEAD
Student Login
=======
User Login
>>>>>>> feature-login
```

Resolution:

1. Open the conflicting file.
2. Understand both changes.
3. Select or combine the correct code.
4. Remove conflict markers.
5. Save the file.
6. Stage the resolved file.
7. Complete the merge.

```bash
git add .
git commit
```

For a merge that is still in progress, Git opens or uses the merge commit message.

Abort a merge:

```bash
git merge --abort
```

---

# 10. Working with Remote Repositories

## 10.1 What is a Remote?

A remote is a reference to a repository hosted somewhere else.

Example: A GitHub repository.

## 10.2 Connect Local Repository to GitHub

Add remote:

```bash
git remote add origin https://github.com/username/project.git
```

View remotes:

```bash
git remote -v
```

Change remote URL:

```bash
git remote set-url origin https://github.com/username/project.git
```

Remove remote:

```bash
git remote remove origin
```

## 10.3 Push

Push sends local commits to a remote repository.

```bash
git push origin main
```

Set upstream for the first push:

```bash
git push -u origin main
```

After setting upstream:

```bash
git push
```

## 10.4 Pull

Pull fetches remote changes and integrates them into the current branch.

```bash
git pull origin main
```

## 10.5 Fetch

Fetch downloads remote updates without merging them into your current branch.

```bash
git fetch origin
```

Compare remote changes:

```bash
git log HEAD..origin/main --oneline
```

## 10.6 Fetch vs Pull

| Fetch | Pull |
|---|---|
| Downloads remote updates | Downloads and integrates updates |
| Does not change current branch content | Can change current branch content |
| Useful for reviewing changes | Useful for updating your branch |

---

# 11. GitHub Fundamentals

## 11.1 What is GitHub?

GitHub is an online platform built around Git that allows developers to host repositories, collaborate, review code, track issues, and manage software projects.

Website:

https://github.com/

## 11.2 Important GitHub Concepts

### Repository

A project storage location containing source code, documentation, and version history.

### README.md

The main documentation file of a repository.

It commonly contains:
- Project introduction.
- Features.
- Technologies.
- Installation.
- Usage.
- Screenshots.
- Contribution guidelines.

### .gitignore

Specifies files and folders that Git should ignore when they are untracked.

Example for Java:

```gitignore
target/
*.class
.env
.idea/
.vscode/
*.log
```

Remember: `.gitignore` does not automatically stop tracking files already committed.

### LICENSE

Defines how other people can use, modify, and distribute your project.

Common licenses:
- MIT
- Apache 2.0
- GPL-3.0

### Releases

Releases represent packaged versions of your software.

Example:

```text
v1.0.0 – Initial release
v1.1.0 – Added payment functionality
v1.1.1 – Fixed cart bug
```

### Tags

Tags identify specific points in repository history.

```bash
git tag v1.0.0
git push origin v1.0.0
```

---

# 12. GitHub Authentication

GitHub supports multiple authentication methods.

## 12.1 HTTPS Authentication

HTTPS uses a remote URL such as:

```text
https://github.com/username/project.git
```

For Git operations requiring authentication, GitHub supports Personal Access Tokens (PATs) instead of account passwords.

## 12.2 SSH Authentication

SSH allows secure authentication using a public and private key pair.

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "your@email.com"
```

Start the SSH agent in Git Bash:

```bash
eval "$(ssh-agent -s)"
```

Add your private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the public key and add it to:

GitHub → Settings → SSH and GPG keys → New SSH key.

Test connection:

```bash
ssh -T git@github.com
```

SSH remote URL:

```bash
git remote set-url origin git@github.com:username/project.git
```

**Security:** Never share your private SSH key (`id_ed25519`). Only upload the public key (`id_ed25519.pub`) to GitHub.

---

# 13. GitHub Collaboration

## 13.1 Fork

A fork is your own GitHub copy of another user's repository.

Used when:
- Contributing to open-source projects.
- Making changes without direct write access.
- Preparing contributions through pull requests.

## 13.2 Pull Request (PR)

A Pull Request proposes changes from one branch or repository into another.

Typical workflow:

```text
Original Repository
        |
       Fork
        |
  Clone Your Fork
        |
 Create Feature Branch
        |
   Make Changes
        |
      Commit
        |
      Push
        |
 Create Pull Request
        |
   Code Review
        |
      Approval
        |
      Merge
```

## 13.3 Pull Request Process

1. Create a feature branch.
2. Make changes.
3. Test the changes.
4. Commit and push.
5. Open GitHub.
6. Select Compare & Pull Request.
7. Write a meaningful title and description.
8. Request reviewers.
9. Resolve review comments.
10. Merge after approval and required checks.

## 13.4 Code Review

Code review is the process of checking another developer's code before integrating it.

Reviewers examine:
- Code quality.
- Correctness.
- Security.
- Performance.
- Naming conventions.
- Test coverage.
- Maintainability.

## 13.5 Collaborators

Repository owners can invite other developers as collaborators and assign appropriate repository permissions.

Common permission levels include:
- Read
- Triage
- Write
- Maintain
- Admin

Use the minimum permissions necessary.

---

# 14. GitHub Project Management

GitHub is not just for storing code. It also provides tools to plan, organize, track, and manage software development.

## 14.1 Issues

An Issue is used to track tasks, bugs, feature requests, and discussions.

Examples:

```text
Issue #1 – Create student login
Issue #2 – Fix payment failure
Issue #3 – Improve dashboard UI
Issue #4 – Add canteen owner registration
```

An Issue can contain:
- Title.
- Description.
- Labels.
- Assignees.
- Milestones.
- Linked pull requests.
- Comments.
- Due dates through project fields or other planning tools.

## 14.2 Labels

Labels categorize issues and pull requests.

Examples:

```text
bug
enhancement
documentation
good first issue
help wanted
priority: high
priority: low
frontend
backend
```

## 14.3 Milestones

Milestones group related issues and pull requests toward a goal.

Example:

```text
Milestone: Version 1.0

Issues:
- Student registration
- Login system
- Menu management
- Cart functionality
- Order placement
```

## 14.4 GitHub Projects

GitHub Projects is a project-management tool that organizes issues and pull requests into tables, boards, and roadmaps.

It supports custom fields, filtering, grouping, and automation.

### Common Project Views

**A. Board View**

```text
TODO          IN PROGRESS       DONE
------------------------------------------------
Login         Cart UI            README
Payment       Menu API           Setup
Dashboard     Order system       Testing
```

**B. Table View**

| Task | Status | Priority |
|---|---|---|
| Login | Done | High |
| Payment | In Progress | High |
| Dashboard | Todo | Medium |

**C. Roadmap View**

Shows planned work along a timeline.

## 14.5 Agile Project Management

Agile is an iterative approach to software development where work is completed in smaller cycles.

### Scrum

Scrum is an Agile framework that organizes development into time-boxed sprints.

Important terms:

- Product Backlog: All planned work.
- Sprint: A fixed development period.
- Sprint Planning: Selecting work for a sprint.
- Daily Scrum: Short team synchronization.
- Sprint Review: Demonstrating completed work.
- Sprint Retrospective: Discussing improvements.

### Kanban

Kanban visualizes work using columns representing different stages.

```text
BACKLOG
   |
   v
TODO
   |
   v
IN PROGRESS
   |
   v
IN REVIEW
   |
   v
DONE
```

Kanban focuses on continuous flow and limiting work in progress.

---

# 15. Advanced Git Commands

## 15.1 Git Stash

Stash temporarily saves uncommitted changes so you can work on something else.

```bash
git stash
```

List stashes:

```bash
git stash list
```

Apply latest stash:

```bash
git stash apply
```

Apply and remove latest stash:

```bash
git stash pop
```

Save with a message:

```bash
git stash push -m "Work on payment page"
```

Delete a stash:

```bash
git stash drop
```

## 15.2 Git Rebase

Rebase moves or replays commits onto another base commit.

```bash
git switch feature-login
git rebase main
```

It can create a cleaner, more linear history.

**Merge vs Rebase**

| Merge | Rebase |
|---|---|
| Combines branch histories | Replays commits onto another base |
| Can create merge commits | Usually creates linear history |
| Preserves existing commit identities | Creates new commit identities |
| Suitable for shared integration | Useful for cleaning up local feature branches |

Avoid rebasing commits that other people are already depending on unless the team has agreed on the workflow.

## 15.3 Interactive Rebase

Edit recent commits:

```bash
git rebase -i HEAD~3
```

Options:

- pick – Keep commit.
- reword – Change commit message.
- edit – Modify commit.
- squash – Combine commits.
- fixup – Combine without keeping the message.
- drop – Remove commit.

## 15.4 Cherry-Pick

Apply a specific commit from another branch.

```bash
git cherry-pick commit-hash
```

Useful when you need one particular fix without merging the entire branch.

## 15.5 Reset

Reset moves the current branch reference and can also change the staging area and working directory.

### Soft Reset

```bash
git reset --soft HEAD~1
```

Removes the last commit while keeping its changes staged.

### Mixed Reset

```bash
git reset HEAD~1
```

Removes the last commit and unstages its changes while keeping them in the working directory.

### Hard Reset

```bash
git reset --hard HEAD~1
```

Removes the last commit and discards corresponding working-tree changes.

**Warning:** Hard reset can permanently destroy uncommitted work and should be used carefully.

## 15.6 Revert

Creates a new commit that reverses the changes introduced by an earlier commit.

```bash
git revert commit-hash
```

Prefer revert when undoing changes already shared with others.

## 15.7 Reflog

Shows where HEAD and branch references have moved.

```bash
git reflog
```

Useful for recovering from certain accidental resets or branch changes.

## 15.8 Bisect

Helps identify which commit introduced a bug using binary search.

```bash
git bisect start
git bisect bad
git bisect good commit-hash
```

Test the selected commits and mark them:

```bash
git bisect good
git bisect bad
```

Finish:

```bash
git bisect reset
```

## 15.9 Worktree

Allows multiple working directories connected to one repository.

```bash
git worktree add ../feature-folder feature-login
```

List worktrees:

```bash
git worktree list
```

Remove a worktree:

```bash
git worktree remove ../feature-folder
```

---

# 16. GitHub Actions and CI/CD

## 16.1 What is GitHub Actions?

GitHub Actions is an automation and CI/CD platform built into GitHub.

It can automatically:
- Run tests.
- Build applications.
- Check code quality.
- Deploy websites.
- Run scheduled workflows.
- Automate repository tasks.

## 16.2 CI – Continuous Integration

CI automatically builds and tests code when developers push changes or create pull requests.

## 16.3 CD – Continuous Delivery / Deployment

Continuous Delivery keeps software ready for release.

Continuous Deployment automatically releases successfully validated changes to production.

## 16.4 GitHub Actions Workflow

Workflow files are stored inside:

```text
.github/workflows/
```

Example:

```yaml
name: Java CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Build project
        run: mvn -B clean verify
```

This example assumes a Maven project with a `pom.xml` at the repository root.

## 16.5 Important GitHub Actions Concepts

- Workflow: Complete automation definition.
- Event: Trigger for a workflow.
- Job: A group of steps.
- Step: Individual operation.
- Runner: Machine that executes jobs.
- Action: Reusable automation component.
- Secret: Protected value used by a workflow.

## 16.6 GitHub Secrets

Store sensitive information in:

Repository → Settings → Secrets and variables → Actions.

Examples:
- API keys.
- Deployment tokens.
- Cloud credentials.

Never hardcode secrets in source code or commit them to Git.

---

# 17. Git Security and Best Practices

## 17.1 Protect Sensitive Files

Never commit:
- Passwords.
- API keys.
- Private SSH keys.
- Database credentials.
- `.env` files containing secrets.
- Personal access tokens.

Example `.gitignore`:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
secrets/
```

## 17.2 Branch Protection

GitHub branch protection rules can require:
- Pull request reviews.
- Status checks.
- Successful CI workflows.
- Restrictions on direct pushes.
- Linear history, where appropriate.

## 17.3 Signed Commits

Signed commits help verify the identity associated with a commit.

Git supports signing using GPG or SSH keys.

## 17.4 Good Git Practices

1. Commit frequently.
2. Write meaningful messages.
3. Use feature branches.
4. Pull or fetch before starting work.
5. Review changes before committing.
6. Keep commits focused.
7. Never commit secrets.
8. Use `.gitignore`.
9. Write proper documentation.
10. Review pull requests.
11. Test before merging.
12. Protect important branches.

---

# 18. Git Workflow in Real Projects

## 18.1 Basic Individual Developer Workflow

```text
1. Create project
       |
2. git init
       |
3. Create files
       |
4. git add .
       |
5. git commit
       |
6. Create GitHub repository
       |
7. Connect remote
       |
8. git push
       |
9. Continue development
       |
10. Commit and push updates
```

## 18.2 Professional Team Workflow

```text
             GitHub Repository
                     |
                   main
                     |
              Create Feature
                  Branch
                     |
               Developer Work
                     |
                 git add
                     |
                git commit
                     |
                 git push
                     |
              Pull Request
                     |
                Code Review
                     |
              Automated Tests
                     |
             Approval and Merge
                     |
                   main
                     |
                  Release
                     |
                 Deployment
```

## 18.3 Practical Example – College Canteen Project

Suppose a team is developing a college canteen management application.

Repository:

```text
CampusCravings/
|
+-- frontend/
+-- backend/
+-- database/
+-- docs/
+-- README.md
+-- .gitignore
```

Development branches:

```text
main
|
+-- feature/student-login
|
+-- feature/menu-management
|
+-- feature/order-system
|
+-- feature/payment
|
+-- bugfix/cart-calculation
```

Issues:

```text
#1 Create student registration
#2 Develop menu management
#3 Implement cart functionality
#4 Add order tracking
#5 Fix payment validation
```

Milestones:

```text
Version 1.0 – Basic Application
Version 1.1 – Order Management
Version 1.2 – Payment Integration
Version 2.0 – Production Release
```

A feature is developed on its own branch, tested, reviewed through a pull request, and then merged into the main development line.

---

# 19. GitHub Repository Management

## 19.1 Repository Visibility

**Public Repository**

Anyone can view the repository.

**Private Repository**

Only authorized people can access it.

## 19.2 Repository Settings

Important settings:

- General.
- Collaborators and teams.
- Branches.
- Rulesets.
- Actions.
- Secrets and variables.
- Webhooks.
- Deploy keys.
- Security.

## 19.3 GitHub Templates

GitHub supports templates for consistent project management.

Common templates:

```text
.github/
|
+-- ISSUE_TEMPLATE/
|   +-- bug_report.md
|   +-- feature_request.md
|
+-- PULL_REQUEST_TEMPLATE.md
|
+-- workflows/
    +-- ci.yml
```

## 19.4 Contribution Guidelines

`CONTRIBUTING.md` explains:
- How to set up the project.
- How to create branches.
- Commit conventions.
- How to submit pull requests.
- Coding standards.
- Testing requirements.

## 19.5 Code of Conduct

`CODE_OF_CONDUCT.md` defines expected behavior for contributors and community members.

---

# 20. Git and GitHub Troubleshooting

| Problem | Solution |
|---|---|
| Git not recognized | Install Git and check PATH |
| Authentication failed | Configure PAT or SSH |
| Remote origin already exists | Update URL using `git remote set-url` |
| Merge conflict | Resolve conflicting files |
| Nothing to commit | Check `git status` |
| Push rejected | Fetch and integrate remote changes |
| Wrong branch | Use `git switch` |
| Accidentally deleted changes | Check reflog and recovery options |
| Large file rejected | Use Git LFS where appropriate |
| Secret committed | Revoke or rotate it immediately, then remove it from history if necessary |

### Common Errors

**Error: Failed to push some refs**

Possible reason: The remote branch contains commits that your local branch does not have.

Solution:

```bash
git pull --rebase origin main
git push origin main
```

Resolve any conflicts before continuing.

**Error: Remote origin already exists**

Check:

```bash
git remote -v
```

Update:

```bash
git remote set-url origin https://github.com/username/project.git
```

**Error: Unrelated histories**

This can occur when independently initialized repositories are connected.

Only if you intentionally want to combine their histories:

```bash
git pull origin main --allow-unrelated-histories
```

Resolve conflicts if necessary.

---

# 21. Git Command Cheat Sheet

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git clone` | Clone repository |
| `git status` | Check changes |
| `git add .` | Stage changes |
| `git commit -m` | Create commit |
| `git log` | View history |
| `git diff` | Compare changes |
| `git branch` | List branches |
| `git switch` | Switch branches |
| `git merge` | Merge branches |
| `git rebase` | Replay commits |
| `git push` | Upload commits |
| `git pull` | Fetch and integrate |
| `git fetch` | Download remote updates |
| `git remote -v` | View remote URLs |
| `git stash` | Temporarily save changes |
| `git cherry-pick` | Apply specific commit |
| `git reset` | Move branch reference |
| `git revert` | Reverse a commit |
| `git reflog` | View reference history |
| `git tag` | Manage tags |
| `git bisect` | Find bug-introducing commit |
| `git worktree` | Manage multiple working directories |
| `git clean` | Remove untracked files |

**Warning:** `git clean` can permanently delete untracked files. Preview first using `git clean -n`.

---

# 22. Practical Git Commands – Complete Example

Create a new project:

```bash
mkdir my-project
cd my-project
```

Initialize Git:

```bash
git init
```

Create a README:

```bash
echo "# My Project" > README.md
```

Stage and commit:

```bash
git add .
git commit -m "Initial commit"
```

Create a GitHub repository and connect it:

```bash
git remote add origin https://github.com/username/my-project.git
```

Rename the branch:

```bash
git branch -M main
```

Push:

```bash
git push -u origin main
```

Create a feature branch:

```bash
git switch -c feature/homepage
```

Make changes and commit:

```bash
git add .
git commit -m "Add homepage"
```

Push the feature branch:

```bash
git push -u origin feature/homepage
```

Create a Pull Request on GitHub.

After review and merge, update your local main:

```bash
git switch main
git pull origin main
```

Delete the local feature branch:

```bash
git branch -d feature/homepage
```

---

# 23. Important Differences

## Git vs GitHub vs GitLab vs Bitbucket

| Feature | Git | GitHub | GitLab | Bitbucket |
|---|---|---|---|---|
| Type | VCS | Development platform | DevOps platform | Development platform |
| Version control | Yes | Uses Git | Uses Git | Uses Git |
| Hosting | No built-in hosting service | Yes | Yes | Yes |
| Collaboration | Local Git operations | Yes | Yes | Yes |
| CI/CD | External tools or scripts | GitHub Actions | GitLab CI/CD | Bitbucket Pipelines |

## Git Pull vs Git Fetch

Fetch downloads updates; pull downloads and integrates them.

## Git Reset vs Git Revert

Reset moves a branch reference and may alter local changes; revert creates a new commit that reverses earlier changes.

## Git Merge vs Git Rebase

Merge combines histories; rebase replays commits onto a new base.

## Fork vs Clone

Fork creates a server-side copy under another GitHub account; clone downloads a repository to your computer.

## Commit vs Push

Commit saves changes in local Git history; push sends commits to a remote repository.

---

# 24. Learning Roadmap

```text
GIT & GITHUB LEARNING ROADMAP
|
+-- LEVEL 1: FUNDAMENTALS
|   +-- Version Control
|   +-- Git Introduction
|   +-- Installation
|   +-- Configuration
|   +-- Repository
|
+-- LEVEL 2: BASIC GIT
|   +-- git init
|   +-- git status
|   +-- git add
|   +-- git commit
|   +-- git log
|   +-- git diff
|
+-- LEVEL 3: BRANCHING
|   +-- Branches
|   +-- Switching
|   +-- Merging
|   +-- Merge Conflicts
|
+-- LEVEL 4: GITHUB
|   +-- Remote Repository
|   +-- Clone
|   +-- Push
|   +-- Pull
|   +-- Fetch
|   +-- SSH Authentication
|
+-- LEVEL 5: COLLABORATION
|   +-- Fork
|   +-- Pull Requests
|   +-- Code Reviews
|   +-- Issues
|   +-- Labels
|
+-- LEVEL 6: PROJECT MANAGEMENT
|   +-- GitHub Projects
|   +-- Milestones
|   +-- Kanban
|   +-- Agile
|   +-- Scrum
|
+-- LEVEL 7: ADVANCED GIT
|   +-- Rebase
|   +-- Cherry-Pick
|   +-- Stash
|   +-- Reset
|   +-- Revert
|   +-- Reflog
|   +-- Bisect
|
+-- LEVEL 8: PROFESSIONAL DEVELOPMENT
    +-- CI/CD
    +-- GitHub Actions
    +-- Branch Protection
    +-- Security
    +-- Releases
    +-- Team Workflows
```

---

# 25. Practice Tasks

Complete these tasks to understand Git practically.

### Beginner

- [ ] Install Git.
- [ ] Configure username and email.
- [ ] Create a local repository.
- [ ] Create a README.md.
- [ ] Stage and commit files.
- [ ] Check commit history.
- [ ] Create a GitHub account.
- [ ] Create a remote repository.
- [ ] Push your first project.

### Intermediate

- [ ] Create multiple branches.
- [ ] Merge two branches.
- [ ] Create a merge conflict and resolve it.
- [ ] Use `.gitignore`.
- [ ] Clone another repository.
- [ ] Practice fetch and pull.
- [ ] Use SSH authentication.
- [ ] Fork an open-source repository.
- [ ] Create a Pull Request.

### Advanced

- [ ] Practice interactive rebase.
- [ ] Use cherry-pick.
- [ ] Recover a commit using reflog.
- [ ] Use stash.
- [ ] Compare reset and revert.
- [ ] Create GitHub Issues.
- [ ] Organize a GitHub Project board.
- [ ] Create milestones.
- [ ] Configure GitHub Actions.
- [ ] Protect the main branch.
- [ ] Create a release.

---

# 26. Revision Questions

1. What is Version Control?
2. Explain the three types of Version Control Systems.
3. What is Git?
4. Why is Git called a distributed version control system?
5. Differentiate Git and GitHub.
6. What is a repository?
7. Explain the Git architecture.
8. What is the staging area?
9. Differentiate tracked and untracked files.
10. What is a commit?
11. What is a commit hash?
12. What is a branch?
13. Why do developers use feature branches?
14. Explain Git merge.
15. What is a merge conflict?
16. Differentiate merge and rebase.
17. What is a remote repository?
18. Differentiate fetch and pull.
19. What is SSH authentication?
20. What is a Pull Request?
21. Differentiate fork and clone.
22. What is code review?
23. What are GitHub Issues?
24. What is GitHub Projects?
25. Explain Agile and Scrum.
26. What is Kanban?
27. What is Git stash?
28. Differentiate reset and revert.
29. What is cherry-pick?
30. What is reflog?
31. What is GitHub Actions?
32. Explain CI/CD.
33. What is branch protection?
34. Why is `.gitignore` important?
35. What are Git tags and releases?
36. How do you resolve a merge conflict?
37. Explain the professional GitHub workflow.
38. How does Git support team collaboration?
39. How do you recover from an accidental commit reset?
40. Explain how GitHub can be used to manage an entire software project.

---

# 27. Useful Learning Resources

1. **Official Git Documentation:** https://git-scm.com/doc
2. **Git Book:** https://git-scm.com/book/en/v2
3. **GitHub Documentation:** https://docs.github.com/
4. **GitHub Skills:** https://skills.github.com/
5. **GitHub Flow:** https://docs.github.com/en/get-started/using-github/github-flow
6. **Pro Git Book:** https://git-scm.com/book/en/v2
7. **Learn Git Branching:** https://learngitbranching.js.org/

---

# Final Understanding

Git is the foundation of version control in modern software development. GitHub extends Git with online hosting, collaboration, code reviews, issue tracking, project planning, automation, and release management.

A developer should understand not only how to push code to GitHub but also how to plan tasks, manage branches, review changes, resolve conflicts, protect code, and collaborate with a development team.

**Remember:** Git manages the history of your code. GitHub helps you manage the development and collaboration around your project.
