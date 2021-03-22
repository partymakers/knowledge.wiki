# Git

## Table of contents

<!-- for markdown-toc script -->
<!-- toc -->

- [Useful links](#useful-links)
  * [On undoing, fixing, or removing commits in git](#on-undoing-fixing-or-removing-commits-in-git)
  * [Pro Git](#pro-git)
- [Working with Git](#working-with-git)
  * [Conventions](#conventions)
  * [Get help](#get-help)
  * [Basic workflow](#basic-workflow)
  * [Tricks](#tricks)
- [To do](#to-do)

<!-- tocstop -->

## Useful links

### On undoing, fixing, or removing commits in git

> [web](https://sethrobertson.github.io/GitFixUm/fixup.html)

It can come in handy if you screw something up. Remember to contact your team before doing something drastic, such as rewriting history.

### Pro Git

> by Scott Chacon and Ben Straub and published by Apress \
> Creative Commons Attribution Non Commercial Share Alike 3.0 license \
> [pdf](https://github.com/progit/progit2/releases/download/2.1.299/progit.pdf), [epub](https://github.com/progit/progit2/releases/download/2.1.299/progit.epub), [web](https://git-scm.com/book/en/v2)

A whole book about Git.

## Working with Git

### Environment

#### Git Bash for Windows

* To access the drives using Git Bash, you'll have to use
```sh
cd /<drive letter>/<remaining path>
```

### Conventions

* Parameters inside `<angle>` brackets are mandatory.
* Parameters inside `[square]` brackets are optional.
* Three dots `...` mean that several parameters of the given type can be given.

### Get help

#### Options overview

```sh
git <command> -h
```

#### Manual

```sh
man git-<command>
```

or

```sh
git <command> --help
```

#### Glossary

```sh
man [7] gitglossary
```

### Basic workflow

#### Setup repository

##### New

```sh
git init [directory]
```

##### Existing

```sh
git clone <url> [directory]
cd <directory>
git pull
```

##### Already cloned

```sh
git pull
```

#### Write your code

You know how to do it! 🙂

#### Add new or changed files to the staging area

```sh
git add <path...>
```

##### Add a whole directory and its contents

```sh
git add <dir...>
```

##### Interactively add each detected change in files, optionally limiting scope to the given directory

```sh
git add -i [dir]
```

##### Shell shortcuts

```sh
git add . #current working directory and its contents
git add .. # parent working directory and its contents
git add - # previous working directory and its contents
```

#### Commit

Try to commit regularly. Ideally, each commit should describe a single change in the project.

##### Always check what you are committing

```sh
git status 
```

##### And if everything is OK

```sh
git commit [-m <message>]
```

##### If you haven't added your changes already

```sh
git commit -a [-m <message>]
```

##### If you've forgoten to add something after commit

```sh
git add <path...>
git commit --amend
```

Don't do it after pushing to the remote.

#### Push to the remote

```sh
git push <repository> <branch>
```

##### If you want Git to remember the remote branch

```sh
git push -u <repository> <branch>
```

Then you can just run `git push` for this branch.

### Tricks

#### Run as if git was started in `<path>`

```sh
git -C <path>
```

## To do

* best practices
* ssh authentication
* `git diff`
* `git log`
* `git restore`
* `git reset`
* working with branches
* merge
* rebase
* remotes
* tags
