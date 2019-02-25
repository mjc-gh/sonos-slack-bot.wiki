Create a script named `boot.sh` in the home directory. Set the contents of the script to the following:

```bash
#!/bin/bash

cd /home/sonos-bot/sonos-slack-bot

tmux new-session -d -s sonos-bot 'bash'
tmux send-keys 'bundle exec exe/sonos_slack_bot' 'C-m'
tmux rename-window 'sonos-bot'
```

Next, set this script to boot at start-up by editing `/etc/rc.local` to include the following:

```bash
su -c /home/sonos-bot/boot.sh -l sonos-bot
```