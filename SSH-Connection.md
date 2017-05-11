# 1: How to create user.
## Start Terminal
## Sudo Su
## adduser 'username'
## Enter Password
## Enter Name and Info if needed

![](https://github.com/jbcastro/itc-136/blob/master/Screenshot%20from%202017-05-09%2014-41-21.png)

# Installing SSH

## apt-get install vim

![](https://github.com/jbcastro/itc-136/blob/master/cessh.png)

## apt-get install openssh-server

![](https://github.com/jbcastro/itc-136/blob/master/installssh.png)

## cd etc/ssh

## ls -ltra

![](https://github.com/jbcastro/itc-136/blob/master/ls%20-ltra.png)

## cp sshd_config sshd_config.orig

![](https://raw.githubusercontent.com/jbcastro/itc-136/master/sshonfig.png)

## vim sshd_config

![](https://raw.githubusercontent.com/jbcastro/itc-136/master/vimsshco.png)

## Change "#PasswordAuthentication yes" to "PasswordAuthentication yes"

![](https://raw.githubusercontent.com/jbcastro/itc-136/master/passwordauth.png)

##    pwd
 ##   ls -l
 
##   diff sshd_config sshd_config.orig

## systemctl restart sshd

![](https://raw.githubusercontent.com/jbcastro/itc-136/master/pwdls-l.png)



# Screenshots of SSH Connections

## ssh user1@172.31.83.158

![](https://github.com/jbcastro/itc-136/blob/master/Screenshot%20from%202017-05-04%2014-57-38.png)

## ssh zizi@172.31.83.154

![](https://github.com/jbcastro/itc-136/blob/master/Screenshot%20from%202017-05-04%2014-50-35.png)

## ssh john@172.31.83.138

![](https://github.com/jbcastro/itc-136/blob/master/Screenshot%20from%202017-05-09%2014-36-11.png)

## From Putty

![](https://raw.githubusercontent.com/jbcastro/itc-136/master/putty.png)