# Introduction

`dot files` are the most commonly used method to store user configuration for 
command line utilities. They are commonly found on the user's `$HOME` 
directory. You can check all config files on you user's directory by running:

```bash
ls -al | egrep "^[^d]"
```
```text
-rw-r--r--@   1 altair-bueno  staff     266 13 may  2020 .489429.padl
-r--------    1 altair-bueno  staff       7 17 jul  2019 .CFUserTextEncoding
-rw-r--r--@   1 altair-bueno  staff   30724 20 ago 13:38 .DS_Store
-rw-------@   1 altair-bueno  staff     318 24 jun 17:39 .Xauthority
-rw-------    1 altair-bueno  staff       7 20 ago 18:12 .bash_history
lrwxr-xr-x    1 altair-bueno  staff      44 20 ago 12:59 .bash_profile
lrwxr-xr-x    1 altair-bueno  staff      41 20 ago 12:59 .gitconfig
-rw-r--r--@   1 altair-bueno  staff      82 19 mar 12:18 .gitflow_export
-rw-r--r--@   1 altair-bueno  staff      13 24 feb 01:00 .gitignore_global
-rw-r--r--@   1 altair-bueno  staff      27 24 feb 01:00 .hgignore_global
lrwxr-xr-x    1 altair-bueno  staff      60 20 ago 12:59 .iterm2_shell_integration.zsh
-rw-------    1 altair-bueno  staff     544 17 ago 15:36 .lesshst
lrwxr-xr-x    1 altair-bueno  staff      40 20 ago 12:59 .p10k.zsh
-rw-r--r--@   1 altair-bueno  staff     173 31 jul 12:44 .profile
-rw-------    1 altair-bueno  staff   16329 20 ago 13:39 .viminfo
lrwxr-xr-x    1 altair-bueno  staff      37 20 ago 12:59 .vimrc
-rw-r--r--    1 altair-bueno  staff   48026 15 ago 20:37 .zcompdump
-rw-r--r--    1 altair-bueno  staff   48553 20 ago 13:40 .zcompdump-Core's MacBook Pro-5.8
lrwxr-xr-x    1 altair-bueno  staff      40 20 ago 12:59 .zprofile
-rw-------    1 altair-bueno  staff  261667 20 ago 19:07 .zsh_history
lrwxr-xr-x    1 altair-bueno  staff      38 20 ago 12:59 .zshenv
lrwxr-xr-x    1 altair-bueno  staff      37 20 ago 12:59 .zshrc
```

# Selecting your files

First of all, we need to choose what files we want to store on our backup. Not 
all files listed are important: for example, the `.zcompdump` is used as cache 
for zsh completion, while the `.vimrc` is used for storing `vim` configurations. 
Between those two, `.vimrc` looks more interesting. Take notes of what files 
are important for you. Check on [Google if X file is important](https://letmegooglethat.com/?q=.vimrc+what+is+it)

# Checking the files

It is important to check every file for sensible data. Some files, such as
`.gitconfig` my contain user [e-mails, passwords or tokens](https://stackoverflow.com/questions/35942754/how-to-save-username-and-password-in-git)
Store the sensible data elsewere or do not upload that file!!

# Setting up `restore.sh` 

There is a file called `restore.sh` that needs to be updated with your backup 
configuration. Download it into the root of your backup folder. Open it with 
a text editor like Visual Studio Code, Vim or Nano and change this values:

```bash
# Remote VCS
export REMOTE_URL=""
# Where is the backup folder
export DEMETER=""
```

# Moving the dot files

Now we need to create a separate folder inside our backup repo called 'backup'
This name cannot be changed:

```bash
cd "$HOME/Demeter"
mkdir backup
```

Now coppy all files you want to backup into the destination folder

# Creating links

You may have noticed that moving your config files out of the `$HOME` folder
resets your system configuration. To fix this, we need to **link** our config 
files with our backup folder. Just run the `restore.sh` script

```bash
chmod +x restore.sh
./restore.sh
```

Check the script output for any errors. To check if it was successful, compare 
this command output with your backup folder

```bash
ls -la "$HOME"  | grep "Demeter/backup" 
```

It should look something like this. Notice the "->" (links)

```text
lrwxr-xr-x    1 altair-bueno  staff      44 20 ago 12:59 .bash_profile -> /Users/altair-bueno/Demeter/backup/.bash_profile
lrwxr-xr-x    1 altair-bueno  staff      41 20 ago 12:59 .gitconfig -> /Users/altair-bueno/Demeter/backup/.gitconfig
lrwxr-xr-x    1 altair-bueno  staff      60 20 ago 12:59 .iterm2_shell_integration.zsh -> /Users/altair-bueno/Demeter/backup/.iterm2_shell_integration.zsh
lrwxr-xr-x    1 altair-bueno  staff      40 20 ago 12:59 .p10k.zsh -> /Users/altair-bueno/Demeter/backup/.p10k.zsh
lrwxr-xr-x    1 altair-bueno  staff      37 20 ago 12:59 .vimrc -> /Users/altair-bueno/Demeter/backup/.vimrc
lrwxr-xr-x    1 altair-bueno  staff      40 20 ago 12:59 .zprofile -> /Users/altair-bueno/Demeter/backup/.zprofile
lrwxr-xr-x    1 altair-bueno  staff      38 20 ago 12:59 .zshenv -> /Users/altair-bueno/Demeter/backup/.zshenv
lrwxr-xr-x    1 altair-bueno  staff      37 20 ago 12:59 .zshrc -> /Users/altair-bueno/Demeter/backup/.zshrc
```
