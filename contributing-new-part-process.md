Here is a start for documentation on the process for contributing to the fritzing/fritzing-parts repository on github.  This shows how (one way) to get new and changed files to where they *can* be added to the main parts library used by Fritzing.  I suggest reading it all through (at least) once, then come back to beginning to start doing it.  For the rules, and how to create and modify those files, see other documentation.

Here are a few places to look to learn more about part creation.  A lot of it is outdated, but at least it is a place to start.

* [creating custom parts — providing part graphics](http://fritzing.org/learning/tutorials/creating-custom-parts/)
* [make your own Fritzing parts](https://learn.sparkfun.com/tutorials/make-your-own-fritzing-parts)
* [making a part in Fritzing 0.8.7b](http://jacobfenwick.com/making-a-part-in-fritzing-0-8-7b/)
* [2.1 part file format](https://github.com/fritzing/fritzing-app/wiki/2.1-Part-file-format)
* [Part Creation Howto: Part 1, Breadboard and PCB](https://forum.fritzing.org/t/part-creation-howto-part-1-breadboard-and-pcb/7692)
* search [the forum](https://forum.fritzing.org) posts (magnifying glass icon) for `parts howto`

Now for the process around getting the part information where it can be used.  At a high level, the steps are:

* create your own copy (fork) of the [fritzing/fritzing-parts repository](fritzing/fritzing-parts repository) where the parts live, that Fritzing expects to use.
* get a copy (clone) of the fork onto your local machine
* create and modify parts in that local copy
* send the updates back to your fork
* send a request to the repository maintainers to add your updates to fritzing/fritzing-parts, where the Fritzing application can find and get access to them.

In the following details, many of the command steps can be shortened, or entirely skipped, **if you know the current environment state**, and the git commands well enough.  I have tried to use commands that avoid assumptions about the current state.

## Need a [github](https://github.com/) account

Breaking that down, creating the fork starts with having a github account.  Running the Fritzing application does not needed an account.  The parts database can be read and downloaded from github without an account.  But to create a fork, or send the request to add your updates, needs an account.  Start at the [github home page](https://github.com/) and sign up.  There are other tutorials for working with github.  I am not going to try to duplicate or replace them here.  But here is a [link that does a web search](https://duckduckgo.com/?q=getting+started+with+github&t=ffnt&ia=web) that provides places to start.  If all you are using github for is sending updates to the fritzing parts library, you can skip most of that.  The minimal details needed will be provided here.

## Fork the [Fritzing parts library] repository

With a github github account, [login](https://github.com/login), then go to the [Fritzing Parts library](https://github.com/fritzing/fritzing-parts) [repository](https://en.wikipedia.org/wiki/Software_repository).

Github has tools to help locate repos you might be interested in.  Putting "fritzing parts" in the search requester currently returns 181 repository results.  The link I provided above is the same as (currently) the first one in those results, which is the one of interest here.  That is [fritzing/fritzing-parts](https://github.com/fritzing/fritzing-parts) the rest are libraries and parts collections created by other people ([Adafruit](https://www.adafruit.com/), [Sparkfun](https://www.sparkfun.com/)), and (most of) the rest are forks of one of those libraries.

At the top of the [fritzing/fritzing-parts](https://github.com/fritzing/fritzing-parts) page, just below the github control and navigation bar, is a line that starts on the left with

[fritzing](https://github.com/fritzing) / **[fritzing-parts](https://github.com/fritzing/fritzing-parts)**

The right end of that line has a button with a "Y" ish looking symbol labelled "Fork", and a number after it.  The number is a count of the number of forks of the repository that currently exist (on github).  We are going to make that number one bigger.  Click the Fork button.  In the normal case, that should show a page saying that forking is in progress, then go the page for your fresh fork of that repository.  The top line will now show "«yourUserName» / fritzing-parts".

That is all that really needs to be done on github.  You could log out and close the browser page.  The next steps are done from your local machine.  You *will* need the user account and password later, to send your awesome parts back to github.  It is *convenient* to have the browser page open to the forked repository, because it provides a quick way to get the url string needed when cloning.

## install git client

You will need a [git](https://git-scm.com/) client on your machine, to access the content on github, and send changes back.  There are multiple options, and variations for different operating systems.  This is not about installing git, so I am not going to try to provide details here.  This documentation assumes you are working with a basic command line version of git.  The link above points to the main git page as a place to start.  Web searches for "install git" plus your operating system (windows, mac, linux) should provide the details you need.  If you are unsure, this is probably the place to start.  Get git installed before bothering to create a github account.

You also need to do a little configuration, so that git knows how to present you for some commands, and how to ask for information when needed.  [Getting Started - First-Time Git Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup) has the general commands and descriptions needed.  You do not actually need to set the editor, if you always use the one line commit command described here.  But if you want to have multiple lines in the commit message, the editor is needed too.  The last configuration in the list, for push.default, is not included on the reference page.  I use it because it makes my documented push workflow simpler.  The setting is actually the default, but this *makes sure* that the git commands only work on one branch at a time.

```sh
git config --global user.name "The Name You Want to be Known By"
git config --global user.email aValidLooking@email.address
git config --global core.editor «yourEditorPreference --andStartupParameters»
git config --global push.default simple
```

## clone forked repository

With git installed, open a command line (cli) window, and change the directory to where you want to put the project folder (or folders) for you Fritzing parts.  As a quick check, type

```sh
git --version
```

to make sure that git is installed and running from your cli window.  Mine currently shows `git version 2.24.1`  Some installations (on windows) need to have the cli windows opened a special way before git can be used.  I am not going to get into all of the git version differences and problems over time.  This assumes you have a sufficiently recent version.

Type "git clone " followed by the url for your forked fritzing-parts repository on github, followed by "--branch develop".  This is where the browser window comes in handy.  A few lines down, on the right hand side, is a green drop down button that says "Clone or download".  Clicking that opens a widget that should say "Clone with HTTPS".  Clicking the clipboard icon copies the path to the repository into your operating system clipboard buffer.  So the **easy** way to do this is:

* type 'git clone ` «including the space at the end»
* click "Clone or download", then click the clipboard icon
* paste into the cli window
* type ' --branch develop'
* press enter (or return)

The method to paste to a cli windows varies depending on operating system, and a few other variations, but in most cases, right click (cmd click on mac) in the window brings up a context menu with a paste option.

You can also just type the whole thing in manually.  It looks like:

```sh
git clone https://github.com/«yourUserName»/fritzing-parts.git --branch develop
```

That will create a folder named "fritzing-parts" within the current folder for the cli window, and copy the parts information from the develop branch on github into it.  It shows progress information as it goes, but within a minute or 2 (depending or your Internet speed) should end up with something like:

```log
Cloning into 'fritzing-parts'...
remote: Enumerating objects: 94, done.
remote: Counting objects: 100% (94/94), done.
remote: Compressing objects: 100% (59/59), done.
remote: Total 18416 (delta 53), reused 52 (delta 35), pack-reused 18322
Receiving objects: 100% (18416/18416), 138.62 MiB | 3.39 MiB/s, done.
Resolving deltas: 100% (12770/12770), done.
```

The actual numbers will change, depending on what changes have already been done to the repository since I created the example.  It could also vary some depending on the version of git being used.

The "--branch develop" at the end is not part of the default clone command.  But it makes the branch that is needed for parts creation immediately available locally.

Move into the fritzing-parts folder with the cli (cd fritzing-parts).  This is where you will do most (probably all) of the git commands to manage your created part files, and get updates from (synchronize with) the fritzing/fritzing-parts repository.  That is needed, because at various times, you are going to want to get the latest information that has been added by other people.  This folder is where you can point the Fritzing app, to reference the parts stored here.  Your own, the ones initially forked and cloned, and any added (or changed) that have been synchronized.  Telling Fritzing to use this folder as the parts library is the usual (easy) way to test your creations.  This documentation is not about that process, so I'll just say that with recent versions of Fritzing, starting the application from the command line, with something like

```sh
fritzing --parts "/path/to/your/fritzing-parts"
```

gets started.  Probably also need to regenerate the parts database to get it to properly see either your or the synchronized changes.  Fritzing is going to see the parts that are in the currently active branch.  The one that has been checked out, which is what `git status` will report.

## access to upstream fritzing/fritzing-parts

When initially cloned, the local git repository only knows about its own content, and its "origin", which is your forked repository on github.  It does not know anything about where the fork was created from.  That means it has no way to synchronize with changes done there.  The forked repository and github can not do it directly either.  To change that, we can tell git where an additional repository exists, which means git commands can use it.  Move into the fritzing-parts folder in a cli window.

```sh
git remote -v
```

Should currently show 2 lines.  Both of them for "origin" with the url that that the local repo was cloned from.  Your forked repo on github.  To tell the local repo about fritzing/fritzing-parts, typically called "upstream" (the parent of the origin), enter

```sh
git remote add upstream https://github.com/fritzing/fritzing-parts
```

Now `git remote -v` should show an extra 2 lines

```log
upstream        https://github.com/fritzing/fritzing-parts (fetch)
upstream        https://github.com/fritzing/fritzing-parts (push)
```

and git commands can reference the content using "upstream".

To gather a bit of extra information locally, also do

```sh
git fetch upstream
git fetch upstream --tags
```

That is the end of the one time preparation.  Following command sequences are used each time a new parts project is started.

## synchronizing with fritzing/fritzing-parts

Each time a new branch is created, for a new part creation project, it is a good idea to first synchronize the local develop branch with upstream.  That can avoid extra work, by you or the maintainers, when it is time to create the pull request.

```sh
git checkout develop
git merge upstream/develop
```

If there are no changes to the develop branch in fritzing/frizting-parts, since the fork and clone, or since the previous synchronize, the merge will just report "Already up to date."  When there is something that can be merged (synchronized), the command will provide some details.  If a merge is not "Already up to date.", then optionally

```sh
git push
```

can be run.  That sends the synchronized branch to your forked copy of the repo.  This is optional, because the new branch creation is going to be based on the local develop branch.  It does not *hurt* to push, and can be useful if you are going to clone the forked repo some place else.  It will keep the branch on the forked repo synchronized with upstream, in addition to the local branch.

## a new part creation project

With the local develop branch synchronized with upstream, it can be used to create a clean new working branch for the planned project.

```sh
git checkout -b «projectBranchName» develop
```

That creates a local "«projectBranchName»" branch based on the current contents of the local develop branch.  The environment is now ready to accept your new parts.  Content can be moved or copied into the appropriate sub folders, or created and edited there directly.  Once (supposedly) ready, Fritzing can be run using the repository folder as the parts library folder for testing.  Other tools, like the [FritzingCheckPart](https://github.com/vanepp/FritzingCheckPart), can be used to help testing as well, but that (at least the current version) really needs to be done outside of the fritzing-parts folder.  The standard edit, test, loop process.

## update forked repo with changes

So the parts are perfect now. Testing is done, and no problems found.  We hope.  Now it is time to get those changes on the way to where everyone can use them.  The first step in that, is to get the changed files added and committed to the local working git project branch.  But are they really the files you expect?

```sh
git status
```

Shows information about the currently active branch.  The name of the branch, whether it is up to date with the (linked) remote repos, which files are waiting to be committed, which have been create but not yet added to the branch, which have been modified or moved.  If you are doing **just** what is being described here, there should (only) be "untracked" files for all of your new fzp and svg files, plus renamed svg files moved to obsolete, plus modified files for the fzp files there were moved to obsolete.  Anything else is cause for having a close look, and possible clean-up before proceeding.  Once `git status` shows all, and only, the files you expect for the project:

```sh
git add --all
git commit --message "description of what changes are added by this commit"
git push
```

That adds all of the changes that `git status` showed to the "staging area" of the branch, then "commits" (saves) them (permanently) to the branch, and finally sends the updated branch to your forked repository on github.  That is going to need your github account user name and password.

## pull request

Your creation is now sitting in a branch on your forked repo on github.  But fritzing/fritzing-parts does not know anything about it yet.  You need to tell upstream to look at it, and ask to have it added to the fritzing/fritzing-parts repo.  That is done using a pull request.

Login to github, and go to the page for your forked fritzing-parts repository.  That will be a url like "https://github.com/«YourUserName»/fritzing-parts".  A few lines down from the top is line with "Branch: «some_name»" "New pull request".  Click the branch drop down, and select «projectBranchName».  Then click the "New Pull request" button.  The `git push` command also probably reported the url to the pull quest page, so you could have just copied and pasted that after logging in to github.

All of the fields should already be filled in correctly here, but make sure.  The "base repository" should be "fritzing/fritzing-parts".  The base is "develop".  The head repository is your fork, "«YourUserName»/fritzing-parts", and compare is «projectBranchName».  Fill in some description information, so the maintainers have some idea about what you are asking to add, and why, then send it off.  And wait.  The maintainers need to get the request, review it, decide if it can be accepted as is, maybe do some of their own testing, or request more information or changes first.  Unless you have disabled a lot of things, you should get email notifications about what is happening.  You get the notifications faster if you stay logged in to github.

Depending what they ask, you might need to use more git commands.  I am not (at least yet) going to try to anticipate what that might be.  Do some reading, and ask for help when that happens.  That is not part of the main flow I am documenting here.

## clean-up

Your pull request has been accepted and implemented.  Your parts are now in the "develop" branch of "fritzing/fritzing-parts"  Users of the Fritzing app can not see them yet.  That has to wait until the maintainers merge develop changes into master.  But that is out of your hands now.  A synchronization with the upstream develop branch brings your parts, and possibly others, into your local develop branch.  That can be a final check before you delete the working project branch, and create a new one of for the next project.

```sh
git checkout develop
git merge upstream/develop
git log --oneline
```

The "log" command shows a little information about the recent commits to the branch.  Since that was just merged with upstream, it has all of the latest changes.  You should be able to find the message for your commit in the top few lines.  If there were a lot of commits at the same time, the message might be further down.  If you can't see it, try again without the "--oneline" option.  That shows more information, including the Author (hey, that's you, the name and email address you configured for git), and date.  That is in date order by when the commit was done, not when the pull request was created, or accepted.  So scan through it, until you get to a date before you did the commit.  If you still can find it, ask if the PR actually got merged.

Everything can be found where it belongs.  In upstream.  The «projectBranchName» branch, both locally and in the forked repo are now redundant.  All of the information they contain is now in upstream/develop.  To clean-up, those should be deleted.

```sh
git checkout develop
git push origin --delete «projectBranchName»
git branch -d «projectBranchName»
```

The local clone is now "clean" again.  Ready to start your next part creation (ad)venture.  You do not **need** to wait until here to start another project.  Once the commit is done for one branch, another working branch can be created and used in the same repository clone.  It does become more of a hassle though to switch back to that branch once edits have been done in the new one.  You can not checkout a different branch while there are uncommitted edits in the current one.  Which means committing the work in progress, stashing it, or cloning a new copy of the repo to get access to the other branch.  All of which is outside of the scope of the current document.

## summary

Once you have a feel for the process, this section provides a summary showing the commands needed at each stage.  Use it as a quick reference, so see the commands need for the current stage of your project.

One time only steps

* create github account
* fork fritzing/fritzing-parts repository
* install git cli client
* `git clone https://github.com/«yourUserName»/fritzing-parts.git --branch develop`

```sh
git config --global user.name "The Name You Want to be Known By"
git config --global user.email aValidLooking@email.address
git config --global core.editor «yourEditorPreference --andStartupParameters»
git config --global push.default simple
git remote add upstream https://github.com/fritzing/fritzing-parts
git fetch upstream
git fetch upstream --tags
```

For each new project

```sh
git checkout develop
git merge upstream/develop
git checkout -b «projectBranchName» develop
```

do some work, do some testing

```sh
git status
git add -all
git commit --message "description of what changes are added by this commit"
git push
```

Create the pull request, and follow through on that

```sh
git checkout develop
git merge upstream/develop
git log --oneline
git push origin --delete «projectBranchName»
git branch --delete «projectBranchName»
```

## Going further

Here are a couple of web search links to learn more about using git and github

* [getting started with github](https://duckduckgo.com/?t=ffnt&q=getting+started+with+github&ia=web)
* [getting started with git](https://duckduckgo.com/?q=getting+started+with+git&t=ffnt&ia=web)

The [git scm](https://git-scm.com/) web site as a [documentation section](https://git-scm.com/doc) with resources for more in depth and focused learning.

Since this is a Fritzing specific reference area, I'll mention that [Sparkfun](https://www.sparkfun.com/) has a [Using github](https://learn.sparkfun.com/tutorials/using-github) tutorial.

Post questions or suggestions to the issues section of fritzing-parts repository, or to the [Fritzing forum](https://forum.fritzing.org/).  You can get to the issues through the "Issues" link at the top of this (or any other fritzing-parts wiki) page.  Posting to issues needs a [github](https://github.com/) account, the forum needs a [Fritzing site](https://fritzing.org/) account.


