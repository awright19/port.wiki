# Setup: First steps

## Add User Account
Create a new user, then assign it administrative privileges:<br>
`adduser **alex**`<br>
`usermod -aG sudo **alex**`

## Install updates
Update the packages and install UFW: <br>
`apt update` <br>
`apt install ufw`

## Install Gnome
`sudo apt-get install task-gnome-desktop` <br>
Guide [here.](https://wiki.debian.org/Gnome)

## Install Git
`sudp apt install git`
To clone files, use the command `git clone git://github.com/example