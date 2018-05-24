# First step - system preparation
![](https://i.imgur.com/V916wvK.png)

***

**This is the first step that you need to do if you are running debian x64 on your virtual server:**

***

`root@debian:~# apt-get update & apt-get upgrade -y`

`root@debian:~# apt-get install lib32gcc1 libstdc++6 libstdc++6:i386 lib32gcc1`

***

**This is the first step that you need to do if you are running debian x86 on your virtual server:**

***

`root@debian:~# apt-get update & apt-get upgrade -y`

`root@debian:~# apt-get install libstdc++6 lib32gcc1`

***

## General steps - files settings
`root@debian:~# adduser server1` (enter a password for the new user)

`root@debian:~# cd /home/server1`

`root@debian:~# mkdir serverfiles`

`root@debian:~# cd serverfiles`

`root@debian:~# wget https://github.com/muppet922/Half-Life-Dedicated-Server/archive/master.zip`

`root@debian:~# apt-get install unzip`

`root@debian:~# unzip master.zip` (wait)

`root@debian:~# rm -rf /home/server1/serverfiles/master.zip`

`root@debian:~# cd Half-Life-Dedicated-Server-master`

`root@debian:~# chmod 777 hlds_run`

`root@debian:~# chmod 755 hlds_linux`

`root@debian:~# chown -R server1 /home/Half-Life-Dedicated-Server-master/.*`

***

### General steps - starting the dedicated server
800-900 FPS START-UP PARAMETER. (2,2-2,5GHZ RECOMMENDED)

`root@debian:~# su server1`

`root@debian:~# cd /home/Half-Life-Dedicated-Server-master`

Recommended to set-up this again:

`root@debian:~# chmod 777 hlds_run`

`root@debian:~# chmod 755 hlds_linux`

`taskset -c 1 ./hlds_run -game cstrike +ip change.this.with.your.ip +port 27015 -pingboost 2 +sys_ticrate 1000 +maxplayers 32 +map de_dust2`

1000-1100 FPS START-UP PARAMETER. (3,0-3,5GHZ RECOMMENDED)

`taskset -c 1 ./hlds_run -game cstrike +ip ip-ul tău +port 27015 -pingboost 3 +sys_ticrate 1100 +maxplayers 32 +map de_dust2`

* If your virtual server have just one core then change taskset -c 1 with taskset -c 0 
* First start-up parameter is recommended.
* Bind just one server per core!

***
