You've decided that it is time to make a backup. Great!!

Let's get started with the easy part: **Choosing where to store your backup**.
If you want you can copy my setup (i promise it's free :P)

- Local Git repository on `$HOME/Demeter`. It'll sync with my remote repo and 
provide version control. It is important that you choose a version control 
system to avoid malicious backups (eg: some utility trashed your system and 
it's configuration is backed up on the remote server)
- Remote Git server on GitHub. You can choose any different provider, or even 
create your own. It can be private or public, but make sure you don't store 
any sensible data. If you make your repo public, it's faster to restore your 
data (no need for login, just run the script)

Once you decided what fits you, it's time to create our repo. This are the 
steps for my configuration:

# Creating the backup folder

```bash
cd $HOME
mkdir "GitHubBackup" # Make sure you choose a cool name
cd "Demeter"
touch "README.md"
git init
git add -am "First commit"
git remote add origin remote repository URL
git push -u origin master
```

Great!! We have our backup folder created. If you didn't understand what we 
did, we created a "Demeter" folder on `$HOME` and initialised a git 
repository. Then we added a readme file and published our changes.



