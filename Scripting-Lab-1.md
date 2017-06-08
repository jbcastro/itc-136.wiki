![](https://github.com/jbcastro/itc-136/blob/master/open-source-logo.png)

# Stats

#!/bin/bash

diskused=$( df -h | grep "/dev/sda1" | awk '{print $5}' ) # Uses the df command to look at space used in /dev/sdal

memfree=$( free -mh | grep Mem: | awk '{print $7}' ) # Uses the free command to tell us how much RAM we have unused on the system


connections=$( netstat | grep tcp ) #  Lists all active TCP connections from our machine

users=$( who | awk '{print $1}' ) # Lists all users currently logged in


echo -en "This is a snapshot of your current system:
		\e[36m	Disk Used: $diskused
		\e[33m	Free Memory: $memfree
		\e[91m	Logged in Users : $users
		\e[35m	Open Internet Connections: 
$connections
"


# stats.desktop

[Desktop Entry]
Version=0.1
Name=Stats
Comment=genertated program
Exec=/usr/bin/gnome-terminal -e/usr/local/bin/stats
Icon=/home/itc-136/Pictures/open-source-logo.png
Terminal=true
Type=Application
Categories=Utility;Application;

# Exectuable

To make the script executable as a command put in the path: (as root copy to /usr/local/bin) then chmod + x

To make your .desktop file show up as an icon in your application menu in Unity, copy it (as root) to /usr/share/applications