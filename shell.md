### Essential command line tools

  * cp - copies files
  * mv - moves files
  * cd - changes
  * ls - list directory
  * grep - look for strings in files or streams
  * find - find files and possibly execute commands
  * man - look up help for commands or C APIs
  * kill - stop a process
  * killall - stop all processes of a given name
  * ps - list running processes
  * shutdown
  * reboot
  
### Essential concepts

  * file permissions - read / write / execute / switch user
  * file ownership - user / group / other
  * foreground / background shell tasks
  * stream redirection
  * stdout, stderr, stdin
  * symlinks vs hardlinks vs regular files
  * device files
  * command line history
  * runlevels
  * startup scripts
  * kernel / kernel modules

### Advanced commands

  * sed, awk

### System Startup

  * [Where does systemd put its logs?](https://wiki.archlinux.org/index.php/systemd#Journal)

### Run a command periodically

  * watch - will run a command after a given number of seconds
  * when-changed - python script to run a command when a file or directory has changed (pip install when-changed)
  * [Post](http://superuser.com/questions/181517/how-to-execute-a-command-whenever-a-file-changes) with other options.

### Package management

  * [SO](http://superuser.com/questions/10997/find-what-package-a-file-belongs-to-in-ubuntu-debian) post on how to find which package installed a given file.
  * dpkg -x .: Install files from a package to current directory.
  * apt-cache showpkg <package name>: Show info about a package.
  * less /var/log/apt/history.log: History of all apt commands run on the system. Useful for troubleshooting what package upgrade broke the system.