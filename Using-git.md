## Working with local wcrs [git](https://en.wikipedia.org/wiki/Git) repositories

Summary.  Follow footnote (and other) links for additional details.

* [clone](https://help.github.com/articles/github-glossary/#clone) repository to work with <sup id="bfn_clone">[1](#fn_clone)</sup> ¦ `git clone «repository-url»`
* change to the repository folder <sup id="bfn_cd">[2](#fn_cd)</sup> ¦ `cd «path-to-repository»`
* [pull](https://help.github.com/articles/github-glossary/#pull) remote updates to your local repository
repository to work with <sup id="bfn_pull">[3](#fn_pull)</sup> ¦ `git pull`
* add and make changes to repository content<sup id="bfn_chng">[4](#fn_chng)</sup>
* add new and modified files to [staging](https://githowto.com/staging_and_committing) <sup id="bfn_stage">[5](#fn_stage)</sup> ¦ `git add [-A|«file-pattern»]`
* save staged changes to local repository <sup id="bfn_cmmt">[6](#fn_cmmt)</sup> ¦ `git commit [-m "one line commit message"]`
* update the github repository with the local changes <sup id="bfn_push">[7](#fn_push)</sup> ¦ `git push`

Learn more about git
* [The git book](https://git-scm.com/book/)
* `man git`
* `man git «command»`
* [try git](https://try.github.io/)
* [codecademy](https://www.codecademy.com/learn/learn-git)

### Setup

Many linux based operating systems come with git already installed.  This document is not going to go through all of the possible ways of making the application available for use.  See the [git home page](https://git-scm.com/) for information.  [This gist](https://gist.github.com/derhuerst/1b15ff4652a867391f03) contains a summary that looks generally correct.  The Red Hat details are a bit old.  Use `sudo dnf` instead of `sudo yum` for recent distros (including Fedora).  The [full online book](https://git-scm.com/book/en/v2) for git [installation instructions](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) in the [Getting Started](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) chapter.

Once the git application has been installed, it needs to be configured.  The Getting Started chapter has a section for [First-Time Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup).  The main thing, when intending to work with github repositories, is to have the `user.name` and `user.email` configuration values set.  That information will be stored in the commits, and is part of the change history.

### Work Flow

Once a [repository](https://help.github.com/articles/github-glossary/#repository) has been [cloned](https://help.github.com/articles/github-glossary/#clone) to a folder on your local machine, the general work flow is as follows:
1. Add new files, and modify existing files, in the local repository.
2. Add new and changed files to staging.
  * Not all files need to be staged.  Only those that are intended to be part of a single commit should be staged.
  * Repeat 1) and 2) until all files that belong to a single (logical) change have been staged.
3. Commit the staged changes to the local repository.
  * Include a description of what changes were included in the commit.  If a single line is not sufficient for a good description, make the first line a summary, leave the second line blank, and include additional description below that.
  * Repeat from 1) or 2) until ready to synchronize the changes with the remote repository
4. synchronize the local and remote repositories (push)
  * Continue from 1) or 2) for the next set of changes
  * This can fail if there are conflicting changes already in the remote repository.  Git tries to help resolve things, to merged the different changes, but sometimes it can not be done automatically.  Ask for help, or learn more about resolving commit conflicts.

If other people are (or have been) working on the same remote repository (and same [branch](https://help.github.com/articles/github-glossary/#branch)), use</br>`git pull`</br>to synchronize their changes into the local repository.  This should always work if there are no changes pending in the current repository.  If there _are_ pending changes, staged or not, the [pull](https://help.github.com/articles/github-glossary/#repository) will fail, if the other changes touched any of the same files.  More work will then be needed to get new changes into the remote repository.

`git status` can be used at any time, to get information about the state of the local repository.  It will show things like the current branch, new and modified files that are not yet staged, file that have been stated but not committed.  It also show when changes have been committed, but have not been pushed.

### Footnotes:

* <a name="fn_clone"></a>[(<sup>1</sup>)](#bfn_clone) Cloning a git repository is done from the location the copy of (folder for) the repository is to be stored.
</br></br>
`git clone «repository-source»`
</br></br>
When the repository to be cloned is on github, `repository-source` is a URL pointing the [repository](https://help.github.com/articles/github-glossary/#repository) on github.  To get that, browse to the repository home page.  You do not need to be logged in to do that.  You can start from the [WCRSyyc](https://github.com/WCRSyyc) organization page, then follow the link to the desired repository.  If using a [fork](https://help.github.com/articles/github-glossary/#fork) of a wcrsyyc repository, start from your own github [dashboard](https://help.github.com/articles/github-glossary/#dashboard) instead.
</br></br>
The clone of a repository is a new repository.  The clone is the _local_ repository.  The original is the [remote](https://help.github.com/articles/github-glossary/#repository) repository
</br></br>
Click the green `Clone of download` button on the `code` tab.  If the popout does not show `Clone with HTTPS`, click `Use HTTPS`.  Finally, click the folder icon at the right of the single line text box.  That will copy the complete repository path into your [clipboard](https://en.wikipedia.org/wiki/Clipboard_(computing)).  In your terminal window, type `git clone `, including a trailing space character, then paste the repository URL and press the `enter` (or `return`) key.  Usually, `right click` (`ctrl click` on Mac) in the terminal window will show a context menu that can be used to paste[↩](#bfn_clone)
</br></br>

* <a name="fn_cd"></a>[(<sup>2</sup>)](#bfn_cd) In your terminal window, changed the current working directory to be the folder that the repository is stored in.
</br></br>
`cd «path-to-local-git-repository»` [↩](#bfn_cd)
</br></br>

* <a name="fn_pull"></a>[(<sup>3</sup>)](#bfn_pull) This updates the local git repository with any changes that have been made to the repository it was cloned from.  This is not needed immediately after cloning.  Its a good idea to do this before starting a new change, to synchronize with any changes that someone else may have [pushed](https://help.github.com/articles/github-glossary/#push).  It is always safe to _attempt_ to do a pull.  If there are any conflicts, the pull will just fail with an error message.  In which case, more work will need to be done to get the content lined up again[↩](#bfn_pull)
</br></br>

* <a name="fn_chng"></a>[(<sup>4</sup>)](#bfn_chng) Use your favourite tools to create, modify, review content for the repository.  That can be text editors, image manipulation programs, and more.  Repository content is just files.  The revision control functionality of git works best with text files (like markdown and source code).  Binary files, like images and spreadsheets will also work, but the change history will be for the whole file, instead of just the lines that actually changed[↩](#bfn_chng)
</br></br>

* <a name="fn_stage"></a>[(<sup>5</sup>)](#bfn_stage) Staging files tells git what changes to include in the next [commit](https://help.github.com/articles/github-glossary/#commit).
</br></br>
`git add «single-file»`</br>
`git add «wild-card-pattern»`</br>
`git add -A`
</br></br>
Added and modified files can be stage individually, by file name patterns, or all at once.  Only files that have been stage will be included in the next commit.  Files that have been staged can still be modified before committing.  To include any changes done after staging, just stage the file(s) again.[↩](#bfn_stage)
</br></br>

* <a name="fn_cmmt"></a>[(<sup>6</sup>)](#bfn_cmmt) Staged files are ready to be added to the local repository.  To actually save the files to the repository, a [commit](https://help.github.com/articles/github-glossary/#commit) is needed</br></br>
`git commit`</br>
`git commit -m "one line description of changes being committed"`</br></br>
The first form will open the configured text editor, to allow entering the change description for the commit.  That allows multiple lines of text.  The second form uses the quoted string as a single line description[↩](#bfn_cmmt)
</br></br>

* <a name="fn_push"></a>[(<sup>7</sup>)](#bfn_push) Changes are committed only to the local repository.  To synchronize those changes with the remote repository, the committed changes need to be [pushed](https://help.github.com/articles/github-glossary/#commit).
</br></br>
`git push`
</br></br>
The push command will ask for authentication information for for the remote repository.  That will be your github username and password[↩](#bfn_push)
