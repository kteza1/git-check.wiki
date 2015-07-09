### COMMIT

Commit can be thought of like a simple linked list. If you know any commit number, you can traverse full path downward till the bottom most node. **Check the arrow direction in the below diagrams**

### BRANCH

(In git) Branch is just a name pointing to a commit.

![branch](https://github.com/kteza1/git-check/blob/master/images/git-branching-commits-abstract-2.png)

### HEAD

Head just points to either a **branch or commit**. When you **checkout**, you are just moving the **HEAD**

1. **git checkout feature**
![branch head](https://github.com/kteza1/git-check/blob/master/images/git-branching-head-pointer-3.png)

2. **git checkout 339aa3**
![commit head](https://github.com/kteza1/git-check/blob/master/images/git-detached-head-2.png)

### WHAT HAPPENS WHEN YOU COMMIT

A new commit will be inserted above **current commit** in the path of **HEAD**. This essentially means you are adding a new commit to the current checkout. **REMEMBER THIS AS HEADPATH OR CHECKOUT PATH**

Let's say you did checkout to **feature** branch. **HEAD** will now point to **feature**. **a5c3eb** is the current commit.

######Before commit
![before commit](https://github.com/kteza1/git-check/blob/master/images/git-branching-head-pointer-2.png)

######After commit
![after commit](https://github.com/kteza1/git-check/blob/master/images/git-branching-head-pointer-3.png)

###CREATING NEW BRANCH

**git branch [branchname]** will create new branch from current commit(**name pointer to current commit**)

checkout to this branch and creating new commits will just insert new commit above current commit in the current checkout path (i.e path from the HEAD)

Let's say you have only master branch as of now.

![single branch](https://github.com/kteza1/git-check/blob/master/images/one_branch.png)


**git branch feature**. Creates new branch **feature** pointing to current commit **a5c3eb**
![new branch](https://github.com/kteza1/git-check/blob/master/images/git-branching-head-pointer.png)


**git checkout feature**
![checkout to new branch](https://github.com/kteza1/git-check/blob/master/images/git-branching-head-pointer-2.png)

**git commit** after making changes. Inserts new commit (**c57e22**) over current commit(**a5c3eb**) in current **CHECKOUT PATH**
![new commit](https://github.com/kteza1/git-check/blob/master/images/git-branching-head-pointer-3.png)