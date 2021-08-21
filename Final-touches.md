# Hello, my old friend

Remember that README.md file we created earlier? Now it is time to document
our backup!! You may need some special instructions for downloading and
setting up plugins, git,... Better help your future you by providing some
instructions

# Uploading your finished backup

```bash
git add -a 
git commit -am "First backup completed"
```

# Scheduled backups
Every time you make any changes to your config files, you'll need to upload 
your remote repository by running those commands. You can use the [demeter](https://github.com/Altair-Bueno/Demeter/blob/master/scripts/demeter)
script to automate the upload process for your system. 

## macOS (Automator)

1. Create a new Automator document using Calendar alarm
2. Copy this workflow
![Automator](.github/resources/automator.png)
3. Save it and set up the workflow to run every month, for example

## Linux

[Check this](https://stackoverflow.com/a/5398044)