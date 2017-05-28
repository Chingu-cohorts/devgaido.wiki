# How to not f- up you local files with Git

## Scope of this article

Using Git should not take half your coding time so let's get down some basic rules of Git and Github etiquette so you can spend your time coding instead of cloning the repo another time.

## Tools

[Git client](https://git-scm.com/downloads) this is all the Git we need, just the default client.

[Visual Studio Code](https://code.visualstudio.com/?wt.mc_id=vscom_downloads) or any other editor with Git integration, it will make your life so much easier.

## Basics

First of all let's start with the basics of Github etiquette (we can adapt and build on these, they are not set in stone but a good starting point).

`master branch` you will never touch it, this is production and should be updated _rarely_ when everything is tested and works.

`development branch` this is our development branch, you *do not* code here, you send pull requests here to be checked and merged, if you pair a lot and the dev team is ok with it you can skip the checked part and merge the pull request yourself but still, don't push you code here.

_So where should I code if I can't do anything!_ Hold your guns cowboy, let's get into that in the next paragraph.

### What you should do when you want to work on something

`git clone git@github.com:Chingu-cohorts/devgaido.git` <- this is the beginning, you do it once and never again.

From there we will work on branches. By default you will be on the master branch. *GET OUT OF THERE.*

`git checkout development` this is better isn't it? This is the branch you should always refer to, she's the love of your life and you will treat her with the respect she deserves.

_How?_

`git checkout -b myNewBranch` this will create a new local branch called `myNewBranch` and open it for you. Running `git branch` you will see that you are actually inside this new branch. This is only on your machine, say hi to your new working branch.

### Naming branches

myNewBranch is not a clear name for your fellow devs, and it doesn't solve our problems, we need a naming convention:

`bug/fixed-all-caps` <-- this tells us the branch fixes a bug, and the name of the bug.

`feature/giant-duck-modal` <-- this tells us that a new feature was introduced and the name of the feature.

`refactor/add-prop-types` <-- this is an update that preserve the functionality but improves the code.

`style/everything-is-black` <-- this changes the style.

There are 4 basic types of branches: `bug`, `feature`, `refactor` and `style`, after the type comes the name, it should specify on top of the branch type.

`git checkout -b style/pink-buttons` this tells everything you are going to code for you and your friends, they will thank you for this.

_F-! I forgot to create a new branch before starting to mess around and I'm still in development!_

Don't worry Tim, we can solve this. There are 2 ways we can use to recover from this disaster:

First if you have not committed anything: 

`git stash` <-- saves all your changes (NOT COMMITTED) _somewhere_ and removes them from your branch.

Now your `development` branch is clean so just run `git checkout -b feature/rubber-duck-cta`

And now `git stash pop` to paste here all your changes. Remember the stash is like copy pasting, tremendously useful yet at the same time _definitive_ if you `git stash` once more you can say goodbye to your first stash. Rip.

Second way, If you have already committed your changes:

You can run `git push origin development:fix/your-smart-fix` to save your code into the newly materialized `fix/your-smart-fix` branch of your Github project (assuming you were working on the `development` branch).

Now delete `development` and get it back again pure as it should be.

`git checkout master` <-- switch to a safe branch

`git branch -D development` <-- delete your mistakes

`git fetch` <-- grab the branches from Github (don't worry you won't see them with `git branch`)

`git checkout development` it's clean again!

`git checkout fix/your-smart-fix` and this is the code you were working on!

## Using Visual Studio to look smart~ish

Visual Studio is more than an editor, it's like a banana for a monkey, you should not live without it. Let's see what it can do for us.

Are you bored of using `git add .`, you want to commit only 3 files cause all the rest is a mess and you know you'll get punched if you try to poison the Github repository with that filth? Here comes VSCode!

I went into a coding rage and modified too many files without committing even once, but I don't want my fellow devs to suffer with me, I just want to split my code into multiple commits so it will be easier to read.
[Look at this mess.](https://raw.githubusercontent.com/Kornil/How-to-use-git/master/changes-mess.png)

First of all, what are those letters on the right?

(M) <-- the file was modified after the last commit.

(D) <-- the file was deleted after the last commit.

(U) <-- this is a brand new file.

Does this help? A bit, but still, let's get to work! Hovering on the file I want to add shows 2 more icons, let's see what they do: [our icons](https://drive.google.com/open?id=0B_5Z8mZcClbtVHJnbS12TjAxNUk).

First one is an arrow, this one reverts all your changes to the last commit(my favourite button!).

Second one is a plus symbol, this one is what we were looking for, clicking it is like running `git add .gitignore` it adds our files for the next commit, we can use this handy function to add only the files we want for this commit and keep the rest there.

[after clicking on the plus icon we see this.](https://drive.google.com/open?id=0B_5Z8mZcClbtbjExZ2VlQ0t5ZkU)

Now there are 2 distinct rows, the usual one called "changes" and a new one for the file we added called "staged changes". Staged means file that will be committed with the next `git commit` but as you can see we have a new icon, a minus sign! This can be really handy too as it "unstage" our changes putting the file back to "changes" where we can decide if we're just playing stage/unstage or if we want to restore the previous saved version of the file.

## How a normal human being should write commit messages

Fist of all, we're not animals, capitalize that fist word, John.

Your commit messages should be imperative, look how smart the are at [facebook](https://github.com/facebook/react/commits/master) everything is imperative and capitalized.

Your commit messages should be short but efficient.

`removed algolia in favour of our own api + ajax call, faster, ligher and easier to read` this is a bullshit commit and you know it, it uses a ton of words to say the same thing(as I usually do myself).

`Remove Algolia, add custom GET request` same thing, if it's not clear enough Github has an handy button to inspect the changes in every commit, use that.

This takes us to the last point, since you will read commits from other people and they will read yours, make their job easier: shorter and more frequent commits, split your changes into multiple ones:

* style changes in one commit
* new logic in another commit
* build bundle in another one

This will boast your contribution history and your fellow devs will even thank you.