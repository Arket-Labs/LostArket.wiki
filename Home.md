# Welcome to the LostArket wiki!

## Getting Started (with WSL)
1. Enable Hyper-V in Windows Features
2. Install WSL following this [guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10#simplified-installation-for-windows-insiders)
3. Download and install Ubuntu (latest) from Microsoft Store

## Next Steps
4. Generate SSH key for git following this [guide](https://ubuntu.com/tutorials/ssh-keygen-on-windows#3-key-generation-with-ubuntu-on-wsl)
5. Start `ssh-agent` and add SSH key
```
    # start the ssh-agent in the background
    $ eval "$(ssh-agent -s)"
    
    > Agent pid 59566
    $ ssh-add ~/.ssh/id_rsa
```
5. Add SSH key to GitHub account security settings
6. Download [atom.io](https://atom.io) or editor of your choice
7. Fork git [repo](https://github.com/Arket-Labs/LostArket)
8. Install python3 in WSL
```
$ sudo apt update 
$ sudo apt install python3 python3-pip ipython3
```

# How to run LostArket
1. Set up test discord server 
1. Get discord bot token and invite bot to Discord server (see [guide](https://www.writebots.com/discord-bot-token/))
1. Add discord bot token to Ubuntu development environment variables (do not include curly braces)
    ```
    $ export DISCORD_BOT_TOKEN={Here goes your bot token}
    ```
1. Install `discord.py` module
    ```
    $ pip install discord.py
    ```
2. Run `main.py`
   ```
   $ python3 bot/main.py
   ```




