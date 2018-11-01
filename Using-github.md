## Working with wcrsyyc on github

Summary.  Follow footnote (and other) links for additional details.

* web browser
  * login to [github](https://github.com)
  * change [dashboard](https://help.github.com/articles/github-glossary/#dashboard) context to WCRSyyc <sup id="bfn_dshb">[1](#fn_dshb)</sup>
  * choose [repository](https://help.github.com/articles/github-glossary/#repository) to work with <sup id="bfn_repo">[2](#fn_repo)</sup>
    * Browse [issues](https://help.github.com/articles/github-glossary/#issue) ¦ add issues ¦ add comments ¦ browse wiki ¦ add to and change wiki content ¦ [Fork](https://help.github.com/articles/github-glossary/#fork) repository
    * modify repository content <sup id="bfn_mod">[3](#fn_mod)</sup>
  * [Learning more](https://help.github.com/articles/git-and-github-learning-resources/)
    * [github learning lab](https://lab.github.com/)
* local repository <sup id="bfn_lcrp">[4](#fn_lcrp)</sup> ¦ tools <sup id="bfn_gtls">[5](#fn_gtls)</sup>
  * [clone](https://help.github.com/articles/github-glossary/#clone) repository to work with <sup id="bfn_clnrp">[6](#fn_clnrp)</sup>
    * alternately, [fork](https://help.github.com/articles/github-glossary/#fork) a repository, then clone the fork <sup id="bfn_frkrp">[7](#fn_frkrp)</sup>
  * [[working with a local repository|Using-git]]

### Footnotes:

* <a name="fn_dshb"></a>[(<sup>1</sup>)](#bfn_dshb) The user name at the top of the left column of the [github](https://github.com) [login page](#ref_lgnpg) (dashboard) is a drop down.  Select `WCRSyyc` from that. [↩](#bfn_dshb)</br></br>

* <a name="fn_repo"></a>[(<sup>2</sup>)](#bfn_repo) A few repositories are pinned at the top of the [Western Canadian Robotics Society](https://github.com/WCRSyyc) [organization](https://help.github.com/articles/github-glossary/#organizations) page.  Links to others are shown below that.  Click a link to go to [the root](#ref_rppg) (code tab) for the repository [↩](#bfn_repo)</br></br>

* <a name="fn_mod"></a>[(<sup>3</sup>)](#bfn_mod) Files in the repository _can_ be added and modified directly from the web browser, using the tools that github supplies.  That works for simple changes, like fixing a link or spelling error.  Each changed file will be a separate commit.  When several files are affected by a single (logical) change, it is usually better to clone to a local repository, make the changes, then commit them all as a group.  That will keep the change history cleaner[↩](#bfn_mod)</br></br>

* <a name="fn_lcrp"></a>[(<sup>4</sup>)](#bfn_lcrp) A `local repository` is one stored on your own computer.  This can be completely standalone with no external references.  It can also be a copy of one from [github](https://github.com) (or elsewhere), that can be modified locally, and synchronized with the external copy.  For wcrs repositories, the most convenient approach is to first create a new repository for the [WCRSyyc](https://github.com/WCRSyyc) organization, then clone that (nearly) empty repository to work with locally.  It is also possible to create any empty local repository, then associate it with an empty github repository later.  That is a bit more involved [↩](#bfn_lcrp)</br></br>

* <a name="fn_gtls"></a>[(<sup>5</sup>)](#bfn_gtls) Various applications can be used to work with local repositories, including creating them as clones of repositories on github.  Those programs can be unique to the particular user environment (operating system).  The basic git command line is available almost everywhere, so that is what will be described here.  To use it, open a terminal (shell) window, then browse (change directory) to the folder that contains the repository.  When creating a new local repository, either completely new, or as a copy from github, browse to the folder that is to contain the folder for the repository.  Creating the repository will automatically create the folder to hold it [↩](#bfn_gtls)</br></br>

* <a name="fn_clnrp"></a>[(<sup>6</sup>)](#bfn_clnrp) Cloning a git repository is done from the location the copy of the repository is to be stored.
</br></br>
`git clone «repository-source»`
</br></br>
When the repository to be cloned is on github, `repository-source` is a URL pointing the repository on github.  To get that, browse to the repository home page.  You do not need to be logged in to do that.  You can start from the [WCRSyyc](https://github.com/WCRSyyc) organization page, then follow the link to the desired repository.  Click the green `Clone of download` button on the `code` tab.  If the popout does not show `Clone with HTTPS`, click `Use HTTPS`.  Finally click the folder icon at the right of the single line text box.  That will copy the complete repository path into your [clipboard](https://en.wikipedia.org/wiki/Clipboard_(computing)).  In your terminal window, type `git clone `, including a trailing space character, then paste the repository URL and press the `enter` (or `return`) key.  Usually, `right click` (`ctrl click` on Mac) in the terminal window will show a context menu that can be used to paste [↩](#bfn_clnrp)</br></br>

* <a name="fn_frkrp"></a>[(<sup>7</sup>)](#bfn_frkrp) Using a fork of a repository to update WCRSyyc content needs more steps, but provides better control of how and when changes are actually merged into the main WCRSyyc repository.  Any github user can clone or fork a public repository.  Only authorized accounts can push changes back to organization repositories.  However, the user forking a repository can push updates to their own copy on github, then request to merge their changes back into the WCRSyyc repository.  Authorized WCRSyyc members can then apply or reject the pull request.  Or add comments to the request, to ask for additional changes before approving the merge [↩](#bfn_frkrp)


## Reference:
### <a name="ref_lgnpg"></a>[github login page](#fn_dshb) (Dashboard)

The following information is specific to the latest *beta* of the github dashboard, as of 2018/10/25.  Your view could be somewhat different, depending on your account configuration.

When first logging in to github, the initial page will show information about your personal activities and github account.  Your user name and selected avatar icon will be at the top-left of the page.  Below that will be links to repositories you have worked with (somewhat) recently. If you have been working with a repository recently, it will probably show up in that list.  At the bottom will be links to any teams you are a part of.

On the right side is activity information.  The top part, recent activity, shows a log of some things you have actively done recently.  The log below that shows changes involving repositories that you own or are watching.

Clicking the github hub icon (the cat in a circle) at the very top (left) of most github pages will bring you back to this page.

Click your user name at the top left (below the github icon) to change the dashboard context.  This is an easy way to tell github that you are currently intending to work as a member of a organization you belong to, instead of with your personal repositories.  Select `WCRSyyc`.  This will show the same types of information, but now specific to the WCRSyyc organization.  Click on `View organization` to get to the WCRSyyc repositories home page.  All existing WCRS repositories can be accessed from there.  New repositories can be created as well.

Alternatively, you can click on one of the repository names to go directly to the code tab for that repository [↩](#fn_dshb)

### <a name="ref_rppg"></a>[github repository home page](#fn_repo)

On a repository home page, the row below the [breadcrumb](https://en.wikipedia.org/wiki/Breadcrumb_(navigation)) path shows tabs to different views available in that specific repository.  The `Code` view shows actual files and folders that are part of the repository with the content of the `README.md` file at the bottom.  The other main views (tabs) for typical usage are `Issues` and `Wiki`.  Assuming those are enabled for the repository.

The `Issues` tab is the place to go to, see, add to, comment on, or manage any problems or questions related to the repository.  Anyone that has a github account, and has the path (URL) to the repository can add or comment on issues here.  Users with more privileges can act as moderators to the content.

The `Wiki` tab contains information that can be, with appropriate authorizations, changed interactively from a web browser.  Anyone with a github account can view wiki information for any public repository.  All WCRSyyc repositories are public.  Private repositories on github need a paid account.  To get access to make changes to the wiki content, ask us through [email](mailto:info@robotgames.com), in person at a Saturday morning gathering at the Museum, on [Facebook](https://www.facebook.com/WCRS.YYC/), or by posting an [issue](https://github.com/WCRSyyc/WCRSyyc.github.io/issues) [↩](#fn_repo)
