# Users

<details><summary open>

## I did not receive an expected DM
</summary>

Enable `Settings > Content & Social > Social permissions > SSG > Direct Messages`
</details>


# Developers

<details><summary open>

## How to update FriendlySnek
</summary>

1. SSH into the VPS
    - `ssh username@X.X.X.X`

2. Attach to the tmux session
    - `tmux -S /tmp/friendly_snek_session attach`
    - **TIP** Use an alias: `alias snek='tmux -S /tmp/friendly_snek_session attach'`

3. Attach to secondary window to pull updates
    - `CTRL + B` `1`

4. Pull the latest updates
    - `git pull`

5. Return to primary window
    - `CTRL + B` `0`

6. Restart the bot
    - `CTRL + C`
    - `python3 main.py`

6. **IMPORTANT** Detach from tmux session
    - Use `CTRL + B` `D`
    - Do NOT exit or kill the tmux session, as it will stop the bot

7. Exit SSH connection
    - `exit`

</details>
