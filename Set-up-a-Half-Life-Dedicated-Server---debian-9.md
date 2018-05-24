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

***

### General steps - starting the dedicated server