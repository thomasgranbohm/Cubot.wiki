There are some ports that need to be forwarded:
 - Postgres: `5432`
 - Redis: `6379`
 - Lavalink: `2333`

If your using **Linux**, or more specifically **UFW**, you can create a file in `/etc/ufw/applications.d/cubot` and paste the entries below.
```.properties
# /etc/ufw/applications.d/cubot
[Cubot]
title=Cubot
description=Opens all the necessary ports for the bot to run.
ports=2333|5432|6379
```
Then, run `ufw allow Cubot`.