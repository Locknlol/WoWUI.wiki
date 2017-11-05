# Welcome to WoWUI!

## Brief Overview:

I am a combination of a few things; first and foremost, I am lazy. Secondly; I am a programmer, and lastly I am a World of Warcraft Addict! When you combine these things you get a very interesting result. WoWUI is a simple setup that I have to help ensure my WoW Installation never disappears on me. I have setup my computer to autorun "UploadUI.sh" shell script every 3 hours. This ensures that I no matter where in the world I am, I can always visit my github account and download the latest installation of my WoW UI for easy installation.

There are no further instructions or information for this, since it's all basic git. If you don't know git, then this is above you anyway, and you should learn that first. Once you understand that, come back and read the following section.


## Extremely Simplistic Instructions:

1) Setup your repo
2) Create .gitignore in World of Warcraft/ folder.
3) Add everything except Interface/ and WTF/
4) Add, commit, push to master.
5) Setup Windows Task Manager (or crontab) to automatically run:

`cmd /c "?:\Location\To\World of Warcraft\UploadUI.sh"`