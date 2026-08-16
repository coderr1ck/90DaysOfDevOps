# Week 4 Challenge - Git and GitHub

## Task 1: Fork and Clone the Repository

I forked the `90DaysOfDevOps` repository to my GitHub account and cloned my fork locally using HTTPS.

```bash
git clone https://github.com/<your-username>/90DaysOfDevOps.git
cd 90DaysOfDevOps
cd 2025/git/01_Git_and_Github_Basics
```

I created the challenge directory:

```bash
mkdir week-4-challenge
cd week-4-challenge
```

---

## Task 2: Initialize a Local Repository and Create a File

I initialized the directory as a new Git repository:

```bash
git init
```

I created an `info.txt` file containing my name and introduction.

Example content:

```text
Name: <Your Name>
Introduction: I am a student learning Git, GitHub, and DevOps as part of the 90 Days of DevOps challenge.
```

I checked the repository status:

```bash
git status
```

Then I staged the file:

```bash
git add info.txt
```

Finally, I committed the file:

```bash
git commit -m "Initial commit: Add info.txt with introductory content"
```

---

## Task 3: Configure Remote URL with PAT and Push/Pull

I configured the GitHub repository as the remote repository.

```bash
git remote add origin https://<your-username>:<your-PAT>@github.com/<your-username>/90DaysOfDevOps.git
```

If the `origin` remote already existed, I updated it using:

```bash
git remote set-url origin https://<your-username>:<your-PAT>@github.com/<your-username>/90DaysOfDevOps.git
```

I verified the remote:

```bash
git remote -v
```

I renamed the branch to `main` if required:

```bash
git branch -M main
```

Then I pushed the commit:

```bash
git push -u origin main
```

I also verified that pulling from the remote worked:

```bash
git pull origin main
```

> **Security Note:** I did not include my actual Personal Access Token in this file because committing a PAT to a repository can expose the credential. The PAT was used only for authentication.

---

## Task 4: Explore Commit History

I viewed the commit history using:

```bash
git log
```

I also used the compact version:

```bash
git log --oneline
```

This allowed me to see the commit hash, author, date, and commit message.

Example:

```text
a1b2c3d Initial commit: Add info.txt with introductory content
```

The actual commit hash in my repository is different.

---

## Task 5: Advanced Branching and Switching

I created a new branch named `feature-update`:

```bash
git branch feature-update
```

I switched to the new branch:

```bash
git switch feature-update
```

Alternatively, the branch can be switched using:

```bash
git checkout feature-update
```

I verified the active branch:

```bash
git branch
```

I then modified `info.txt` and added additional information.

After making the changes, I staged them:

```bash
git add info.txt
```

I committed the changes:

```bash
git commit -m "Feature update: Enhance info.txt with additional details"
```

Finally, I pushed the feature branch:

```bash
git push -u origin feature-update
```

I then created a Pull Request on GitHub from `feature-update` to `main`.

---

## Task 6: Why Branching Strategies Are Important

Branching is an important part of collaborative software development because it allows developers to work independently without directly affecting the stable `main` branch.

### 1. Isolating Features and Bug Fixes

Each feature or bug fix can be developed in its own branch.

For example:

```text
main
 ├── feature-login
 ├── feature-payment
 └── bugfix-cart
```

This keeps changes isolated and makes development easier to manage.

### 2. Facilitating Parallel Development

Multiple developers can work on different features at the same time.

For example, one developer can work on authentication while another works on the payment system. Their changes can later be reviewed and merged into the main branch.

### 3. Reducing Merge Conflicts

Working on separate branches reduces the chances of developers interfering with each other's work.

Although merge conflicts can still occur, smaller and focused branches make conflicts easier to identify and resolve.

### 4. Enabling Code Reviews

Feature branches allow developers to create Pull Requests.

Other developers can review the code, suggest changes, and approve it before it is merged into `main`.

### 5. Protecting the Main Branch

The `main` branch can be kept stable and production-ready while new features and bug fixes are developed separately.

A typical workflow is:

```text
Create Branch
     ↓
Develop Feature
     ↓
Commit Changes
     ↓
Push Branch
     ↓
Create Pull Request
     ↓
Code Review
     ↓
Merge into Main
```

---

# Bonus Task: SSH Authentication

I generated an SSH key pair using:

```bash
ssh-keygen -t ed25519
```

The public key is typically stored at:

```text
~/.ssh/id_ed25519.pub
```

I added the public key to my GitHub account under:

**GitHub → Settings → SSH and GPG keys**

I tested the SSH connection using:

```bash
ssh -T git@github.com
```

I then changed the repository remote from HTTPS to SSH:

```bash
git remote set-url origin git@github.com:<your-username>/90DaysOfDevOps.git
```

I verified the remote:

```bash
git remote -v
```

Finally, I pushed the feature branch using SSH:

```bash
git push origin feature-update
```

---

# Git Commands Practiced

During this challenge, I practiced the following Git commands:

```bash
git clone
git init
git status
git add
git commit
git remote
git remote -v
git remote add
git remote set-url
git branch
git branch -M
git switch
git checkout
git log
git log --oneline
git push
git pull
ssh-keygen
ssh -T
```

---

# What I Learned

Through this challenge, I learned how Git manages changes locally and how GitHub can be used as a remote repository for collaboration.

I practiced initializing repositories, creating commits, viewing commit history, creating and switching branches, pushing and pulling changes, and creating Pull Requests.

I also learned why branching strategies are important in collaborative development. Branches allow developers to work on features and bug fixes independently, support parallel development, reduce conflicts, enable code reviews, and keep the main branch stable.

The SSH authentication task also helped me understand how public-key authentication can be used to securely authenticate with GitHub without repeatedly entering HTTPS credentials.

