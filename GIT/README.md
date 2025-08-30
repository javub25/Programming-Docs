# GIT
<br/>

## 1) Create a new branch

```bash

1) git checkout -b "branch-name"

2) git switch -c "branch-name"

```

- **-c**  → create and switch to a new branch.

<br/>

## 2) Change to another branch

```bash
git switch "branch-name"
```

<br/>

## 3) See my branch, I’m working with

```bash
git branch
```

<br/>

## 4) How could I get the last commit?

```bash
git clone "repository-name" --depth 1
```

 The above command is very useful, because if our repository has 100 commits, we are only downloading the most recent commit with **depth 1 parameter.**

 <br/>

## 5) Move existed file to new directory

```bash
git mv fileExisted /path/newDirectory
```

This tells Git that the file was **moved** , not deleted and re-added.

<br/>

## 6) Delete remote branch

```bash
git push origin --delete <branch-name>
```

<br/>

## 7) Undo last commit

```bash
git reset --soft HEAD~1

```

<br/>

## 8) Rename local branch

```bash
git branch -m "new name"

```

- I’ll use the **m** parameter to modify an existing branch name to a new one

<br/>

## 9) Delete local branch

```bash
git branch -d "current_branch"
```

- I’ll use the d parameter to delete an existing branch

<br/>

## 10) Push a commit

```bash
git push origin <branch>
```

<br/>

## 11) Get the latest changes from remote to local

```bash
(local_branch): git pull origin <remote_branch>
```

<br/>

## 12) Get remote branch to add it to origin

```bash
(local_branch): git remote add origin <remote_branch>
```

<br/>

## 13) Naming Conventions

It’s a good practice to describe the purpose for which a branch or commit is created.

- **1) feature:** Adds a new project feature
- **2) fix:** Fixes an existing feature
- **3) refactor: Smaller code or clean unnecessary code.**
- **4) docs:** Updates [**README](http://README.md) markdown** file
- **5) style:** Style changes
- **6) test:** software test
- **7) chore:**  For maintenance work (Delete or update dependencies)

<br/>

*Example how to create a branch with feature*


Always we need to take care about the following clean syntax to create branch name:

***type / description***

```bash
git checkout -b "feature/form-validation"
```

1. **feature** —> branch type
2. **form-validation —>** what’s gonna do my branch

<br/>

*Example how to create a commit with feature*

```bash
git commit -m "feat: add form validation"
```

1. **feat** —> commit type
2. **add form validation** —> what’s gonna do my commit with present verb added.