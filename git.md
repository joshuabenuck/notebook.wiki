## Regular Usage

    git add files_or_glob
    git commit -m "Commit message"
    git push origin master (where master is the remote branch)

## Cleanup

    git clean -df
    git checkout -- .
    git revert --abort
    git stash save; git stash drop

## Renames

    git mv oldfile newfile

[Reference](https://help.github.com/articles/renaming-a-file-using-the-command-line/)

## Branches

    git checkout -b new_branch_name
    git branch -D branch_name
    git push origin --delete i3v-orig

## Revision checkouts

    git revert -n brach_name~revisions_back
    git checkout branch_name~revisions back (puts you into detached head mode)

## System Setup

Need to run this on new systems.

    git config --global user.email "you@example.com"
    git config --user.name "Your Name"

## Repo Setup

### init from existing source

Create a new repository on the command line

    echo "# vusb-analyzer" >> README.md
    git init
    git add README.md
    git commit -m "first commit"
    git remote add origin https://github.com/joshuabenuck/vusb-analyzer.git
    git push -u origin master

Push an existing repository from the command line

    git remote add origin https://github.com/joshuabenuck/vusb-analyzer.git
    git push -u origin master

Import code from another repository

    https://import.github.com/joshuabenuck/vusb-analyzer/import

You can initialize this repository with code from a Subversion, Mercurial, or TFS project.

### git submodules

[Page on submodules](http://git-scm.com/book/en/v2/Git-Tools-Submodules) - Looks to be taken from an online book on git.

    git submodule add URL
    git submodule init
    git submodule update
    git clone --recursive URL

### git svn submodules

The recommendation is to create a git project based on the original SVN source.

Initial creation

    git svn clone http://subversion.example.com/ myclone
    cd myclone
    git remote add origin https://github.com/user/repo.git
    git push origin master

Notes:

  * Repo must exist first, modified from orig to use github url. See this [github](https://help.github.com/articles/adding-a-remote/) help page.
  * May need to use the --no-minimize-url option. See this [SO](http://stackoverflow.com/questions/1453416/git-svn-clone-checkouts-wrong-repo) post.
  * Don't use the -s option, it breaks if you don't have access to the root of the repo. See this [SO](http://stackoverflow.com/questions/1493052/git-svn-anonymous-checkout-fails-with-s) post.

Add as a sub project to the git project

    cd /path/to/gitproject
    git submodule add git://example.com/project.git -- svn-project
    git add svn-project
    git commit -m"Add submodule"

To update the sub project source

    cd /path/to/gitproject/svn-project
    git checkout master
    git pull
    cd ..
    git add svn-project
    git commit -m"Update submodule"

### References
[SVN as submodule](http://stackoverflow.com/questions/465042/is-it-possible-to-have-a-subversion-repository-as-a-git-submodule) - Stack overflow post
