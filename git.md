## Regular Usage

    git add files_or_glob
    git commit -m "Commit message"
    git push origin master

## System Setup

Need to run this on new systems.

    git config --global user.email "you@example.com"
    git config --user.name "Your Name"

## Repo Setup

### git submodules

[[Page on submodules]](http://git-scm.com/book/en/v2/Git-Tools-Submodules) - Looks to be taken from an online book on git.

    git submodule add URL
    git submodule init
    git submodule update
    git clone --recursive URL

### git svn submodules
The recommendation is to create a git project based on the original SVN source.

Initial creation

    git svn clone -s http://subversion.example.com/ myclone
    cd myclone
    git remote add origin git@example.com:project.git
    git push origin master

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
