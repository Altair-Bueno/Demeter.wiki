# Introduction

`dot files` are the most commonly used method to store user configuration for command line utilities. They are commonly found on the user's `$HOME` directory. You can check all config files on you user's directory by running:

```bash
ls -al | egrep "^[^d]"
```
```text
-rw-r--r--@   1 compux72  staff     266 13 may  2020 .489429.padl
-r--------    1 compux72  staff       7 17 jul  2019 .CFUserTextEncoding
-rw-r--r--@   1 compux72  staff   30724 20 ago 13:38 .DS_Store
-rw-------@   1 compux72  staff     318 24 jun 17:39 .Xauthority
-rw-------    1 compux72  staff       7 20 ago 18:12 .bash_history
lrwxr-xr-x    1 compux72  staff      44 20 ago 12:59 .bash_profile
lrwxr-xr-x    1 compux72  staff      41 20 ago 12:59 .gitconfig
-rw-r--r--@   1 compux72  staff      82 19 mar 12:18 .gitflow_export
-rw-r--r--@   1 compux72  staff      13 24 feb 01:00 .gitignore_global
-rw-r--r--@   1 compux72  staff      27 24 feb 01:00 .hgignore_global
lrwxr-xr-x    1 compux72  staff      60 20 ago 12:59 .iterm2_shell_integration.zsh
-rw-------    1 compux72  staff     544 17 ago 15:36 .lesshst
lrwxr-xr-x    1 compux72  staff      40 20 ago 12:59 .p10k.zsh
-rw-r--r--@   1 compux72  staff     173 31 jul 12:44 .profile
-rw-------    1 compux72  staff   16329 20 ago 13:39 .viminfo
lrwxr-xr-x    1 compux72  staff      37 20 ago 12:59 .vimrc
-rw-r--r--    1 compux72  staff   48026 15 ago 20:37 .zcompdump
-rw-r--r--    1 compux72  staff   48553 20 ago 13:40 .zcompdump-Core's MacBook Pro-5.8
lrwxr-xr-x    1 compux72  staff      40 20 ago 12:59 .zprofile
-rw-------    1 compux72  staff  261667 20 ago 19:07 .zsh_history
lrwxr-xr-x    1 compux72  staff      38 20 ago 12:59 .zshenv
lrwxr-xr-x    1 compux72  staff      37 20 ago 12:59 .zshrc
```

# Selecting your files

First of all, we need to choose what files we want to store on our backup. Not all files listed are important: for example, the `.zcompdump` is used as cache for zsh completion, while the `.vimrc` is used for storing `vim` configurations. Between those two, `.vimrc` looks more interesting. Take notes of what files are important for you. Check on [Google if X file is important](https://letmegooglethat.com/?q=.vimrc+what+is+it)

