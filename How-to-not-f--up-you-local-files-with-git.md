# How to not f- up you local files with git

## Scope of this article

Using git should not take half your coding time so let's get down some basic rules of git and github etiquette so you can spend your time coding instead of downloading the repo another time.

## Tools

[Git client](https://git-scm.com/downloads) this is all the git we need, just the default client.
[Visual Studio Code](https://code.visualstudio.com/?wt.mc_id=vscom_downloads) or any other editor with git integration, it will make your life so much easier.

## Basics

First of all let's start with the basics of github etiquette(we can adapt and build on these, they are not set in stone but a good starting point).

`master branch` you will never touch it, this is production and should be updated _rarely_ when everything is tested and works.

`development branch` this is our development branch, you *do not* code here, you send pull requests here to be checked and merged(since we pair a lot we can skip the checked if we worked together on something, still don't push you code here).

_So where should I code if I can't do anything!_ hold your guns cowboy, let's get into that in the next paragraph.

### What you should do when you want to work on something

`git clone git@github.com:Chingu-cohorts/devgaido.git` <- this is the beginning, you do it once and never again.

from there we will work on branches. By default you will be on the master branch. *GET OUT OF THERE*

`git checkout development` this is better isn't it? this is the branch you should always refer to, she's the love of your life and you will treat her with the respect she deserves.

_How?_

`git checkout -b myNewBranch` this will create a new local branch called `myNewBranch` and open it for you. Running `git branch` you will see that you are actually inside this new branch. This is only on your machine, say hi to your new working branch.

### Naming branches

myNewBranch is not a clear name for your fellow devs, and it doesn't solve our problems, we need a naming convension:

`bug/fixed-all-caps` <-- this tells us the branch fixes a bug, and the name of the bug.

`feature/giant-duck-modal` <-- this tells us that a new feature was introduced and the name of the feature.

`refactor/add-prop-types` <-- this is an update that preserve the functionality but improves the code.

`style/everything-is-black` <-- this changes the style.

There are 4 basic types of branches: `bug`, `feature`, `refactor` and `style`, after the type comes the name, it should specify on top of the branch type.

`git checkout -b style/pink-buttons` this tells everything you are going to code for you and your friends, they will thank you for this.

_F-! I forgot to create a new branch before starting to mess around and I'm still in development!_

Don't worry Tim, we can solve this. after your `git add .` and `git commit -m "A meaningful commit message"`.

You can run `git push origin development:fix/your-smart-fix` to save your code into another branch of your github project.

Now delete development and get it back again pure as it should be.
`git checkout master` <-- switch to a safe branch

`git branch -D development` <-- delete your mistakes

`git fetch` <-- grab the branches from github (don't worry you won't see them with `git branch`)

`git checkout development` it's clean again!

`git checkout fix/your-smart-fix` and this is the code you were working on!

## Using Visual Studio to look smart~ish



